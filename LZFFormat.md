# LZF format description

## High-level structure

At file or stream level, LZF compressed content consists of a simple sequence of chunks. Chunks consists of simple header and payload. There are no chunk separators, nor sequence numbers or other kind of metadata. This means that one can simply keep on appending chunks at the end of stream or file.

## Chunk structure

Each chunk consists of two parts: header and payload.

## Header

Header block is either 5 or 7 bytes long: uncompressed blocks 5, compressed blocks 7.

Both start with same 5 bytes which contains a brief signature for content auto-detection (first 2 bytes); identifies chunk type (compressed or not), and indicates length of actual stored chunk:

    #0: Letter 'Z' (0x5A)
    #1: Letter 'V' (0x56)
    #2: Type
       0x00: Non-compressed chunk
       0x01: Compressed chunk

       Other values are reserved for future use -- it is possible that in future this byte may be
       considered a bit field, where least-significant bit determines compression status of the chunl
    #3, #4: `ChunkLength` (uint16): in Big Endian notation (#3 is MSB, #4 LSB). Indicates length of
       physical chunk content that follows header.

In addition, compressed chunks (type `0x01`) contain additional 2 header bytes:

    #5, #6: `OriginalLength` (uint16), Big-Endian -- length of original uncompressed chunk, which is
       typically bigger than the stored (compressed) chunk.

As can be seen from above, maximum length of both uncompressed input, and compressed payload is `0xFFFF` (65535 bytes).

## Payload

### Uncompressed

For uncompressed chunks, header is simply followed by `ChunkLength` source bytes; no additional processing is done.

### Compressed

For compressed chunks, payload consists of a sequence of two types of segments: literal runs, and back references. The first byte of a segment (`TypeByte`) determines the type as follows:

 * Values `0x00` - `0x1F` indicate a `literal run`
 * Value `0x20` - `0xFF` indicate a `back reference`

#### Compressed: literal run

Literal runs are simple: the first byte indicates length between 1 and 32 bytes (that is, length is `TypeByte + 1`); and `TypeByte` is followed by `length` number of content bytes as is.

#### Compressed: back-reference

There are two kinds of back-references: short and long references. Difference is that short reference consists of 2 bytes, and can have run-length of at most 7 bytes; long reference can have run-length of up to 264 bytes.

Short references are encoded as follows:
