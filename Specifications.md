# Technical Specifications

Technical specifications and format details for DNZip.

## ZIP Format Specifications

### ZIP Structure

ZIP archives follow this structure:

```
[Local File Header 1]
[File Data 1]
[Data Descriptor 1] (optional)
[Local File Header 2]
[File Data 2]
[Data Descriptor 2] (optional)
...
[Central Directory Record 1]
[Central Directory Record 2]
...
[End of Central Directory Record]
[ZIP64 End of Central Directory Record] (if ZIP64)
[ZIP64 End of Central Directory Locator] (if ZIP64)
```

### Local File Header

**Offset**: 0  
**Size**: 30 bytes + filename length + extra field length

```
Signature: 0x04034b50 (4 bytes)
Version: 2 bytes
General Purpose Bit Flag: 2 bytes
Compression Method: 2 bytes
Last Mod File Time: 2 bytes
Last Mod File Date: 2 bytes
CRC-32: 4 bytes
Compressed Size: 4 bytes
Uncompressed Size: 4 bytes
Filename Length: 2 bytes
Extra Field Length: 2 bytes
Filename: variable
Extra Field: variable
```

### Central Directory Record

**Size**: 46 bytes + filename length + extra field length + comment length

```
Signature: 0x02014b50 (4 bytes)
Version Made By: 2 bytes
Version Needed To Extract: 2 bytes
General Purpose Bit Flag: 2 bytes
Compression Method: 2 bytes
Last Mod File Time: 2 bytes
Last Mod File Date: 2 bytes
CRC-32: 4 bytes
Compressed Size: 4 bytes
Uncompressed Size: 4 bytes
Filename Length: 2 bytes
Extra Field Length: 2 bytes
File Comment Length: 2 bytes
Disk Number Start: 2 bytes
Internal File Attributes: 2 bytes
External File Attributes: 4 bytes
Relative Offset of Local Header: 4 bytes
Filename: variable
Extra Field: variable
Comment: variable
```

### End of Central Directory Record

**Size**: 22 bytes + comment length

```
Signature: 0x06054b50 (4 bytes)
Number of This Disk: 2 bytes
Number of Disk with Start of Central Directory: 2 bytes
Total Entries in Central Directory on This Disk: 2 bytes
Total Entries in Central Directory: 2 bytes
Size of Central Directory: 4 bytes
Offset of Start of Central Directory: 4 bytes
ZIP File Comment Length: 2 bytes
ZIP File Comment: variable
```

### ZIP64 Extensions

When archive exceeds ZIP32 limits:
- File size > 4GB
- Archive size > 4GB
- Entry count > 65535
- Central directory offset > 4GB

**ZIP64 End of Central Directory Record:**
- Signature: 0x06064b50
- Extended fields for large values

**ZIP64 End of Central Directory Locator:**
- Signature: 0x07064b50
- Points to ZIP64 EOCD

## Compression Methods

### STORED (Method 0)

- **No compression**
- Data stored as-is
- CRC32 required

### DEFLATE (Method 8)

- **Standard ZIP compression**
- Uses zlib (RFC 1950)
- Compression levels: 0-9
- Default level: 6

### BZIP2 (Method 12)

- **BZIP2 compression**
- Uses bz2 library
- Compression levels: 1-9
- Default level: 9

### LZMA (Method 14)

- **LZMA compression**
- Uses lzma library
- Compression levels: 0-9
- Default level: 6

### PPMd (Method 98)

- **Framework in place**
- **Not yet implemented**

## Extra Fields

### Unix Extra Field (0x000d)

```
Header ID: 0x000d (2 bytes)
Data Size: 2 bytes
Version: 1 byte
UID Size: 1 byte
UID: variable
GID Size: 1 byte
GID: variable
```

### NTFS Extra Field (0x000a)

```
Header ID: 0x000a (2 bytes)
Data Size: 2 bytes
Tag 1: 0x0001 (2 bytes)
Tag 1 Size: 2 bytes
Reserved: 4 bytes
Mtime: 8 bytes
Atime: 8 bytes
Ctime: 8 bytes
```

### Extended Timestamp (0x5455)

```
Header ID: 0x5455 (2 bytes)
Data Size: 2 bytes
Flags: 1 byte
Mtime: 4 bytes (if flag bit 0 set)
Atime: 4 bytes (if flag bit 1 set)
Ctime: 4 bytes (if flag bit 2 set)
```

### Unicode Path (0x7075)

```
Header ID: 0x7075 (2 bytes)
Data Size: 2 bytes
Version: 1 byte
CRC32: 4 bytes
Unicode Name: variable (UTF-8)
```

## GZIP Format (RFC 1952)

### Header Structure

```
Magic Number: 0x1f 0x8b (2 bytes)
Compression Method: 1 byte (8 = DEFLATE)
Flags: 1 byte
Modification Time: 4 bytes (Unix timestamp)
Extra Flags: 1 byte
Operating System: 1 byte
Optional Extra Field: variable
Optional Original Filename: variable (null-terminated)
Optional Comment: variable (null-terminated)
CRC16: 2 bytes (if FLG.FEXTRA set)
```

### Footer Structure

```
CRC32: 4 bytes
Uncompressed Size: 4 bytes (modulo 2^32)
```

## BZIP2 Format

### Header Structure

```
Magic: "BZ" (2 bytes)
Version: "h" (1 byte, '1'-'9')
Block Size: 100k-900k (encoded in version)
```

### Block Structure

- Burrows-Wheeler transform
- Move-to-front transform
- Run-length encoding
- Huffman coding

## XZ Format (LZMA2)

### Stream Structure

```
Stream Header
[Block 1]
[Block 2]
...
[Block N]
Stream Footer
Index
Stream Footer (duplicate)
```

### Block Structure

- LZMA2 compressed data
- Uncompressed size
- Compressed size
- Filters (LZMA2, BCJ, Delta)

## TAR Format (USTAR)

### Header Structure (512 bytes)

```
Filename: 100 bytes
File Mode: 8 bytes (octal)
Owner UID: 8 bytes (octal)
Owner GID: 8 bytes (octal)
File Size: 12 bytes (octal)
Modification Time: 12 bytes (octal)
Checksum: 8 bytes
Type Flag: 1 byte
Link Name: 100 bytes
Magic: "ustar" (6 bytes)
Version: 2 bytes
Owner User Name: 32 bytes
Owner Group Name: 32 bytes
Device Major: 8 bytes
Device Minor: 8 bytes
Filename Prefix: 155 bytes
```

### Type Flags

- `'0'` or `'\0'`: Regular file
- `'1'`: Hard link
- `'2'`: Symbolic link
- `'3'`: Character device
- `'4'`: Block device
- `'5'`: Directory
- `'6'`: FIFO
- `'7'`: Reserved

## RAR Format

### RAR v4 Signature

```
Signature: "Rar!\x1a\x07\x00" (8 bytes)
```

### RAR v5 Signature

```
Signature: "Rar!\x1a\x07\x01\x00" (8 bytes)
```

### File Header Structure

```
Header CRC: 2 bytes
Header Type: 1 byte
Header Flags: 2 bytes
Header Size: 2 bytes
Additional Data: variable
```

**Note**: DNZip supports read-only for RAR v4 and v5, STORED compression only.

## 7Z Format

### Signature

```
Signature: "7z\xBC\xAF\x27\x1C" (6 bytes)
```

### Header Structure

- Encoded headers (compressed)
- Streams info
- Files info
- Compression method info

**Note**: DNZip framework only, full implementation pending.

## Limits and Constraints

### ZIP32 Limits

- Maximum file size: 4GB - 1 byte
- Maximum archive size: 4GB - 1 byte
- Maximum entries: 65535
- Maximum central directory offset: 4GB - 1 byte

### ZIP64 Limits

- Maximum file size: 2^64 - 1 bytes
- Maximum archive size: 2^64 - 1 bytes
- Maximum entries: 2^64 - 1
- Maximum central directory offset: 2^64 - 1 bytes

### Comment Limits

- Maximum archive comment: 65535 bytes
- Maximum entry comment: 65535 bytes

### Filename Limits

- Standard ZIP: 255 bytes (CP437 encoding)
- ZIP with Unicode Path extra field: Unlimited (UTF-8)
- TAR USTAR: 255 bytes (with prefix extension)

## CRC32 Specification

- **Polynomial**: 0xEDB88320 (reversed)
- **Initial value**: 0xFFFFFFFF
- **Final XOR**: 0xFFFFFFFF
- **Standard**: ISO 3309 / ITU-T V.42

## Date/Time Encoding

### DOS Date/Time Format

**Date (16 bits):**
- Bits 0-4: Day (1-31)
- Bits 5-8: Month (1-12)
- Bits 9-15: Year - 1980 (0-127, i.e., 1980-2107)

**Time (16 bits):**
- Bits 0-4: Second / 2 (0-29, i.e., 0-58 seconds)
- Bits 5-10: Minute (0-59)
- Bits 11-15: Hour (0-23)

## Security Considerations

### Path Traversal Protection

- Validates all extraction paths
- Prevents `../` traversal
- Normalizes paths before extraction
- Validates against base directory

### CRC32 Verification

- Validates data integrity
- Configurable modes: strict, warn, skip
- Prevents data corruption

### Bounds Checking

- Validates all offsets
- Validates all sizes
- Prevents buffer overflows
- Validates structure sizes

## Compatibility

### ZIP Compatibility

- Compatible with PKZIP 2.0+
- Compatible with WinZip
- Compatible with 7-Zip
- Compatible with Info-ZIP
- Compatible with Python zipfile module

### Format Compatibility

- **GZIP**: RFC 1952 compliant
- **BZIP2**: Compatible with bzip2 tool
- **XZ**: Compatible with xz tool
- **TAR**: USTAR format (POSIX.1-1988)
- **RAR**: RAR v4 and v5 (read-only)

## See Also

- [Format Support](Format-Support.md) - Format implementation details
- [Architecture](Architecture.md) - System architecture
- [ZIP File Format Specification](https://pkware.cachefly.net/webdocs/casestudies/APPNOTE.TXT)
