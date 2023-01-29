# Lego Dimensions DAT

## Header

| Offset | Type | Description |
|:------:|:----:|:------------|
| 0x00 | UInt32 | Checksum and/or Table Offset (requires [calculation](#Calculate-Table-Offset)) |
| 0x04 | UInt32 | Blob Count? |
| 0x08 | - | Data |

## Table

| Offset | Type | Description |
|:------:|:----:|:------------|
| 0x00 | Int32 | Archive ID |
| 0x04 | Int32 | File Count (Unknown on newer formats) |
| 0x08 | Byte[n*16] | Table Entries |
| ---- | Int32 | String Info Entries Count |
| ---- | Byte[n*12] | String Info Entries (n*8 on some formats) |

### Table Entry

| Offset | Type | Description |
|:------:|:----:|:------------|
| 0x00 | UInt32 | Data Offset |
| 0x04 | UInt32 | Actual Size |
| 0x08 | UInt32 | Uncompressed Size |
| 0x0A | UInt32 | Compress Flag |

### String Entry

| Offset | Type | Description |
|:------:|:----:|:------------|
| 0x00 | UInt16 | Blob Index |
| 0x04 | UInt16 | Node Index |
| 0x08 | UInt32 | Node Name Offset (relative to the start of the string table) |

### Calculate Table Offset

_Copied from [DATExtract](https://github.com/connorh315/DATExtract/blob/master/DATExtract/DAT/DATFileStatic.cs#L29-L43) by [Connor](https://github.com/connorh315/)_

```cs
if ((tableOffset & 0x80000000) != 0) {
    tableOffset ^= 0xFFFFFFFF;
    tableOffset <<= 0x8;
    tableOffset += 0x100;
}

if (stream.Length > uint.MaxValue) {
    tableOffset = 0x0100000000 ^ tableOffset;
}
```