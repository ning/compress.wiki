# LZF format description

## High-level structure

At file or stream level, LZF compressed content consists of a simple sequence of chunks. Chunks consists of simple header and payload. There are no chunk separators, nor sequence numbers or other kind of metadata. This means that one can simply keep on appending chunks at the end of stream or file.

## Chunk structure

Each chunk consists of two parts: header and payload.

## Header

Header block is either 5 or 7 bytes long: uncompressed blocks 5, compressed blocks 7.

## Payload

