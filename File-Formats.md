# ec-ftp File Formats

# Table of Contents

* [Encryption](#encryption-enc-file)
* [Compression](#compression-comp-file)


## Encryption (.enc file)

```
.enc file structure:

+------------------------+     +------------------------+
| encrypted data chunk 1 | ... | encrypted data chunk n |
|               16 bytes |     |               16 bytes |
+------------------------+     +------------------------+
```

where...

```
encrypted data chunks 1 - (n-1) structure:

+----------+
| data     |
| 16 bytes |
+----------+

data: data from the file, encrypted in a 16 byte chunk.
```

and ...

```
final encrypted data chunk n structure:

+--------------------------+----------------------------------+
| data                     |  padding bytes                   |
| (file length % 16) bytes |  (16 - (file length % 16)) bytes |
+--------------------------+----------------------------------+

data: data from the file. This data will be encrypted as a 16 byte chunk that
      includes both this data and the padding bytes.
padding bytes: a series of redundant bytes used to pad the encrypted output to
               a size that is a multiple of 16 bytes. Each padding byte
               indiviually stores a value representing the number of padding
               bytes in this chunk. If the file length is already a multiple of
               16 then a new 16 byte chunk made exclusively of padding bytes is
               added.
```

This gives us 2 important guarantees. First, we know that all encrypted data
will have a size that is a multiple of 16. Second, we know that the last
byte of the last chunk will contain the number of padding bytes that need
to be stripped off.


## Compression (.comp file)

```
.comp file structure:

+-------------+------------------+     +-------------+------------------+
| EC header 1 | processed data 1 | ... | EC header n | processed data n |
+-------------+------------------+     +-------------+------------------+
```

where...

```
EC header structure:

+------------+-----------------------+----------------------+
| compressed |  orig_size            | proc_size            |
|     1 byte |  sizeof(size_t) bytes | sizeof(size_t) bytes |
+------------+-----------------------+----------------------+

compressed: a (signed) char representing whether the data in the data chunk is
            raw and unchanged (=0) or LZMA compressed (=1).
orig_size: a size_t representing the length (in bytes) of the data when it is
           uncompressed. This field is not set if the compressed field == 0.
proc_size: a size_t representing the length (in bytes) of the data in the data
           chunk of this block.
```

and...

```
processed data structure:

+--------+     +--------+
| data 1 | ... | data n |
| 1 byte |     | 1 byte |
+--------+     +--------+

where n = proc_size as specified in the preceding EC header. The processed data
may or may not require uncompressing. This can be checked by looking at the
compressed field of the preceding EC header.
```

The EC header and its particular contents are necessary for 3 reasons. First,
any compression algorithm will not always return a data stream that is smaller
than the stream of original data. In those cases, it's better to send the
original data than data that not only takes more space but must also be
uncompressed upon receiving it. Second, it's more efficient to send the size of
the original data chunk (a number we know from when we compressed the data
chunk) and allocate precisely enough space for decompressing the data than it
is to allocate generously and waste memory, or to allocate conservatively and
resize as needed. Lastly, we need to know the size of the processed data if we
are to locate the next EC header in the file, and so EC headers store
`proc_size`.
