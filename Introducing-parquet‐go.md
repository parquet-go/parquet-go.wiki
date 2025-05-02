## Introducing parquet-go, a new high performance Go library for compressing and storing data

By Kevin Burke, Twilio Segment

Segment makes heavy use of an in-house tracing storage system called TraceDB. We built our own tracing solution because we process a lot of data, and existing solutions were too expensive in terms of cost (third parties) or time (implementing, maintaining, and suggesting improvements for existing tooling). We also place a high priority on storing every trace instead of sampling, to be able to determine whether an event was rare or did not occur at all.

Currently we use [a log structured merge tree](https://en.wikipedia.org/wiki/Log-structured_merge-tree) to store data on disk. An LSM tree is a useful storage system for allowing good levels of performance with high volumes of writes. Individual tracing spans are marshaled to Protobuf before being stored in the tree.

Even though we currently store about 120 terabytes of data on disk, this only lets us store a few days worth of traces. Storing so much data is expensive, and we’d like to be able to store more of it so we can provide our team with data on a longer time frame without breaking the bank or increasing the system concurrency.

Our primary method for extending our storage window is to switch the data file format from Protobuf to [Apache Parquet](https://parquet.apache.org/documentation/latest/). Parquet is a columnar storage format that allows us to encode the same data much more efficiently, as well as speeding up certain types of queries. We expect it will help us store many more traces in the same amount of space, as well as retrieve data and perform aggregate queries much more quickly.

The usual suspects for data storage - Protobuf, JSON, CSV, and traditional relational databases (sqlite, MySQL) - all encode all of the data for a single row in a contiguous place in memory. That is, if your schema looks something like

```
user_id int64
email varchar
name varchar
```
  

The data for some rows will be stored on disk more or less like this.

```
1|kevin@example.com|Kevin Burke|2|dominic@example.com|Dominic West|3|wendell@example.com|Wendell Pierce
```

I'm simplifying a bit, and each storage format will have different delimiters and storage tricks, but that's the basic idea. The advantage to doing it this way is, when you write a row, you can write all of the data to a single place in memory, and if you need to retrieve an entire row, you only need to read in one place.

With columnar storage, you store all of the data in each column separately. So the data would look something like this:

```
1|2|3|kevin@example.com|dominic@example.com|wendell@example.com|Kevin Burke|Dominic West|Wendell Pierce
```
  
It's the same length. What's the point of that? Well, when you put similarly typed data together, you can enable several useful optimizations.

#### 1. Run length encoding

If you have the same value repeated multiple times in a row, you can use one byte to specify how many times the value repeats, and then another byte or bytes to encode the value, saving you from repeating the value over and over.

#### 2. Variable length integer encoding

Since numbers closer to zero are more likely to show up in your dataset than numbers closer to the maximum int64 value, there are an awful lot of unused high bits. Using a variable length encoding means smaller numbers can be represented in fewer than eight bytes. Parquet uses [the LEB128 algorithm](https://en.wikipedia.org/wiki/LEB128#Unsigned_LEB128) to represent numbers.

This has the biggest benefit if all of the numbers are close to zero, which leads to the next trick...

#### 3. Delta encoding

Instead of storing each number, store the difference between the last number and the current number. So if your dataset is distributed around a mean, the stored numbers will be distributed around zero instead, which allows them to be stored more efficiently with variable length encoding above. Even our trivial example - an incrementing sequence of integers - gets transformed into 1, 1, 1, which means that each value is shorter to store with variable length encoding.

#### 4. Dictionary encoding

If you have a field with a lot of repeated values, for example a status or a country code field, you can use dictionary encoding. This maintains a dictionary of short keys ("1", "2", "3") to values ("trial", "paid", "canceled"), and then replaces the values with the keys in the actual data.

This means that the shorter key is the value that is being repeated, which allows for a much smaller representation on disk.

#### 5. Data compression

A parquet file has a header containing indexes - information about which data is stored where in the "data" section of the file - that is uncompressed. This allows the actual "data" section of the file to be compressed using a method like zstd. Compressing the actual data means you can store more of it on disk.

### A caveat

Note that each of these encoding tricks makes decoding slower - you have to read all of the values in a column to find the Nth value. This tends to make Parquet a better fit for aggregate queries, or queries that don't need to read every single column.

Parquet files also ship with metadata - information about “definitions” (which columns are stored where), “repetitions” (repeated data that has been compressed), as well as indexes, which allow efficient retrieval of some data from some columns. While the data compresses so well that you still achieve significant savings after the metadata overhead, we thought this was worth mentioning.

### Fewer reads

Say you want to SUM all of the int64 values in a column. In a relational database, you would be reading eight bytes out of every row, which may be 100 bytes or more each. This disk access pattern is inefficient - you have to discard a lot of data.

Instead, with columnar storage you can read all of the values into memory, because they are all stored together, which minimizes the waste.

## Introducing the parquet-go library

We write a lot of Go code at Segment, and to achieve the compression benefits without rewriting our entire storage layer, Achille Roussel wrote the parquet-go library, which implements the full Parquet specification in Go. This library is designed to be fast, and give you all of the tools you need to get exact control of every piece of a Parquet file.

We wrote it because we believed the existing Go libraries did not offer complete support for the features we wanted, and also because we believed we could offer significant performance improvements.

### Performance improvements

For the past few weeks we've been benchmarking the library against simple files read and written in the test suite, and against existing Parquet files that we have at Segment. These have helped us identify the areas that are most in need of performance improvements.

In many cases, the fact that the data repeats allows us to use SIMD (single instruction, multiple data) assembler instructions. For example, [here's some assembler logic](https://github.com/parquet-go/parquet-go/blob/main/internal/bits/min_amd64.s#L248-L307) to retrieve the lowest unsigned integer from an array of unsigned integers. These are the key instructions:

```
// Move 64 8-byte unsigned integers into the given register
VMOVDQU64 (AX)(SI*8), Z1
VMOVDQU64 64(AX)(SI*8), Z2
VMOVDQU64 128(AX)(SI*8), Z3
VMOVDQU64 192(AX)(SI*8), Z4

// Find the minimum uint value in the first two arguments and store it in
// the third argument
VPMINUQ Z1, Z2, Z5
VPMINUQ Z3, Z4, Z6
VPMINUQ Z5, Z6, Z1
VPMINUQ Z1, Z0, Z0
```

Roughly, we are taking the first 64 integers and putting them into Z1, the next 64 into Z2, etc. Then the VPMINUQ instructions do a knockout bracket of minimums - finding the minimum of Z1, Z2, Z3, and Z4, and then comparing the minimum value there to the previous smallest value (stored in Z0).

SIMD instructions let us operate on large amounts of data very quickly.

## Bloom filters

Given the size of data and amount of compression going on, it's crucial to be able to quickly identify whether a page has a given piece of data or not. For that, we added [bloom filter support](https://pkg.go.dev/github.com/segmentio/parquet-go/bloom) to our library.

A [bloom filter](https://en.wikipedia.org/wiki/Bloom_filter#Algorithm_description) can be used to test whether an element is a member of a set. To store the element in the filter, you take a hash of the element contents, and then add the hashed value to the filter. To test for membership, you do the same thing - take a hash of the element you want to test, and then check whether all of the bits for that hash are set to 1. If they are, the element you want to test likely exists. A bloom filter uses a lot less space than if you needed to store each element, but there's a chance of a false positive, that you can adjust by using more bits for each element in the bloom filter.

Bloom filters are supported natively in Parquet at the beginning of a stream of column values, which allow us to quickly determine whether a given value exists in a column, which help us avoid unnecessary reads.

## Example Usage

Here's how you'd write structured data to a file, using the same struct tags
style as Go uses for JSON and XML data.

```go
type Contact struct {
    Name string `parquet:"name"`
    PhoneNumber string `parquet:"phoneNumber,optional,zstd"`
}
  

type AddressBook struct {
    Owner string `parquet:"owner,zstd"`
    OwnerPhoneNumbers []string `parquet:"ownerPhoneNumbers,gzip"`
    Contacts []Contact `parquet:"contacts"`
}

f, _ := os.Create("data.parquet")

writer := parquet.NewWriter(f)
rows := []AddressBook{
    {Owner: "UserA", Contacts: []Contact{
    {Name: "Alice", PhoneNumber: "+15505551234"},
    {Name: "Bob"},
}},

// Add more rows here.

}

for _, row := range rows {

if err := writer.Write(row); err != nil { log.Fatal(err) }

}

if err := writer.Close(); err != nil { log.Fatal(err) }
```  

And here’s how you would read that data back out of the file:

rf, _ := os.Open("data.parquet")

pf := parquet.NewReader(rf)

addrs := make([]AddressBook, 0)

for {

var addr AddressBook

err := pf.Read(&addr)

if err == io.EOF {

break

}

if err != nil {

log.Fatal(err)

}

addrs = append(addrs, addr)

}

fmt.Println(addrs[0].Owner)

### Performance Improvements in Production

We expect this will save us a lot of space and a lot of time in production. However, we haven't yet deployed it. Stay tuned for our next post!

### Conclusion

Parquet is a very versatile file format that can solve a lot of your use cases. If you have only used JSON, Protobuf or row-based relational databases in the past, you should consider whether Parquet is a good fit for your next project.

Of course, you may already be using columnar storage! A number of commercial and open source applications use columnar storage as their backing file format, including BigQuery, Amazon Redshift, Hbase, and Clickhouse.

If you need more custom data processing, please [take a look at our Go parquet library](https://github.com/segmentio/parquet-go), and [tell us about any issues](https://github.com/segmentio/parquet-go/issues) you run into!