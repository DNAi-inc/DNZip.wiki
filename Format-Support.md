# Format Support

Detailed information about archive formats supported by DNZip.

## ZIP / ZIP64

### Status: ✅ Full Support

**Read**: ✅ Yes  
**Write**: ✅ Yes  
**ZIP64**: ✅ Yes

### Features

- ✅ Standard ZIP format
- ✅ ZIP64 extensions (files >4GB, >65535 entries)
- ✅ Local file headers
- ✅ Central directory
- ✅ Data descriptors
- ✅ Archive comments
- ✅ Entry comments
- ✅ Extra fields (Unix, NTFS, Extended Timestamp, Unicode Path)
- ✅ Compression methods: STORED, DEFLATE, BZIP2, LZMA
- ✅ Compression levels: 0-9 (DEFLATE/LZMA), 1-9 (BZIP2)

### Compression Methods

| Method | Code | Status | Notes |
|--------|------|--------|-------|
| STORED | 0 | ✅ | No compression |
| DEFLATE | 8 | ✅ | Standard ZIP compression |
| BZIP2 | 12 | ✅ | BZIP2 compression |
| LZMA | 14 | ✅ | LZMA compression |
| PPMd | 98 | 🚧 | Framework only |

### Limitations

- ❌ Encryption not supported
- ❌ Split archives not supported
- ❌ PPMd compression not implemented

---

## GZIP (RFC 1952)

### Status: ✅ Full Support

**Read**: ✅ Yes  
**Write**: ✅ Yes

### Features

- ✅ Single-file compression
- ✅ Filename in header
- ✅ Comment in header
- ✅ Modification time
- ✅ CRC32 verification
- ✅ Compression levels: 0-9

### Use Cases

- Log file compression
- HTTP content encoding
- Unix/Linux file compression

### Example

```python
from dnzip import GzipReader, GzipWriter

# Compress
with GzipWriter("file.gz", filename="original.txt") as gz:
    gz.write(b"Hello, World!")

# Decompress
with GzipReader("file.gz") as gz:
    data = gz.read()
```

---

## BZIP2

### Status: ✅ Full Support

**Read**: ✅ Yes  
**Write**: ✅ Yes

### Features

- ✅ Single-file compression
- ✅ Compression levels: 1-9
- ✅ Better compression than GZIP for text files
- ✅ Slower compression/decompression than GZIP

### Use Cases

- Text file compression
- Log file compression
- Source code compression

### Example

```python
from dnzip import Bzip2Reader, Bzip2Writer

# Compress
with Bzip2Writer("file.bz2", compression_level=9) as bz2:
    bz2.write(b"Hello, World!")

# Decompress
with Bzip2Reader("file.bz2") as bz2:
    data = bz2.read()
```

---

## XZ (LZMA2)

### Status: ✅ Full Support

**Read**: ✅ Yes  
**Write**: ✅ Yes

### Features

- ✅ Single-file compression
- ✅ LZMA2 compression algorithm
- ✅ Excellent compression ratios
- ✅ Compression levels: 0-9
- ✅ Slower than DEFLATE/BZIP2

### Use Cases

- Maximum compression needed
- Archival storage
- Linux package distribution

### Example

```python
from dnzip import XzReader, XzWriter

# Compress
with XzWriter("file.xz", compression_level=6) as xz:
    xz.write(b"Hello, World!")

# Decompress
with XzReader("file.xz") as xz:
    data = xz.read()
```

---

## TAR (USTAR)

### Status: ✅ Full Support

**Read**: ✅ Yes  
**Write**: ✅ Yes

### Features

- ✅ Multi-file archives
- ✅ Directory support
- ✅ File permissions
- ✅ Timestamps
- ✅ Long filenames (via prefix extension)
- ✅ USTAR format (POSIX.1-1988)

### Limitations

- ❌ Symbolic links (framework only)
- ❌ Hard links (framework only)
- ❌ Extended attributes

### Use Cases

- Unix/Linux backups
- Package distribution
- Multi-file archives

### Example

```python
from dnzip import TarReader, TarWriter

# Create TAR
with TarWriter("archive.tar") as tar:
    tar.add_bytes("file.txt", b"Hello, World!")
    tar.add_directory("mydir/")

# Read TAR
with TarReader("archive.tar") as tar:
    for entry in tar.iter_entries():
        print(f"{entry.name}: {entry.size} bytes")
```

---

## 7Z

### Status: 🚧 Framework Only

**Read**: 🚧 Framework  
**Write**: 🚧 Framework

### Features

- ✅ Signature recognition
- ✅ Version parsing
- 🚧 Header parsing (pending)
- 🚧 File extraction (pending)
- 🚧 Archive creation (pending)

### Compression Methods (Planned)

- Copy (no compression)
- LZMA
- LZMA2
- BZIP2
- PPMd
- DEFLATE

### Limitations

- ❌ Full parsing not implemented
- ❌ File extraction not implemented
- ❌ Archive creation not implemented

### Example (Framework)

```python
from dnzip import SevenZipReader
from dnzip.errors import ZipUnsupportedFeature

try:
    with SevenZipReader("archive.7z") as sz:
        # Will raise ZipUnsupportedFeature
        entries = list(sz.iter_entries())
except ZipUnsupportedFeature as e:
    print(f"7Z format not yet fully implemented: {e}")
```

---

## RAR

### Status: ✅ Read-Only (Limited)

**Read**: ✅ Yes (STORED only)  
**Write**: ❌ No

### Features

- ✅ RAR v4 format support
- ✅ RAR v5 format support
- ✅ Archive listing
- ✅ Metadata extraction
- ✅ STORED entry extraction
- ❌ Compressed entry extraction
- ❌ Write support
- ❌ Encrypted archives
- ❌ Split archives

### Compression Methods

| Method | Code | Status | Notes |
|--------|------|--------|-------|
| STORED | 0x30 | ✅ | Supported |
| FASTEST | 0x31 | ❌ | Not supported |
| FAST | 0x32 | ❌ | Not supported |
| NORMAL | 0x33 | ❌ | Not supported |
| GOOD | 0x34 | ❌ | Not supported |
| BEST | 0x35 | ❌ | Not supported |

### Limitations

- ❌ Only STORED (uncompressed) entries can be extracted
- ❌ Compressed entries raise `RarUnsupportedFeature`
- ❌ Encrypted archives not supported
- ❌ Split archives (.part1.rar, .part2.rar) not supported
- ❌ Write support not available (proprietary format)

### Use Cases

- Reading uncompressed RAR archives
- Extracting metadata from RAR archives
- Archive inspection

### Example

```python
from dnzip import RarReader
from dnzip.errors import RarUnsupportedFeature

try:
    with RarReader("archive.rar") as rar:
        # List entries
        for name in rar.list():
            print(name)
        
        # Extract STORED entries only
        try:
            data = rar.read_entry("stored_file.txt")
        except RarUnsupportedFeature:
            print("Entry is compressed, not supported")
except RarUnsupportedFeature as e:
    print(f"Unsupported RAR feature: {e}")
```

---

## Combined Formats

### TAR.GZ (TGZ)

**Status**: ✅ Supported via combination

```python
from dnzip import TarReader, GzipReader

# Read TAR.GZ
with GzipReader("archive.tar.gz") as gz:
    tar_data = gz.read()
    # Write to temp file and read with TarReader
    with TarReader(temp_tar_file) as tar:
        # Use TarReader
        pass
```

### TAR.BZ2

**Status**: ✅ Supported via combination

```python
from dnzip import TarReader, Bzip2Reader

# Read TAR.BZ2
with Bzip2Reader("archive.tar.bz2") as bz2:
    tar_data = bz2.read()
    # Process with TarReader
    pass
```

### TAR.XZ

**Status**: ✅ Supported via combination

```python
from dnzip import TarReader, XzReader

# Read TAR.XZ
with XzReader("archive.tar.xz") as xz:
    tar_data = xz.read()
    # Process with TarReader
    pass
```

---

## Format Detection

DNZip automatically detects archive formats:

```python
from dnzip.utils import detect_archive_format

format = detect_archive_format("archive.zip")
# Returns: "zip", "gzip", "bzip2", "xz", "tar", "rar", "7z", etc.
```

### Detection Methods

- **Signature-based**: Reads file signatures
- **Extension-based**: Uses file extensions as hint
- **Content-based**: Analyzes file structure

---

## Format Comparison

| Format | Read | Write | Compression | Multi-file | Notes |
|--------|------|-------|-------------|------------|-------|
| ZIP | ✅ | ✅ | ✅ | ✅ | Full support |
| ZIP64 | ✅ | ✅ | ✅ | ✅ | Full support |
| GZIP | ✅ | ✅ | ✅ | ❌ | Single file |
| BZIP2 | ✅ | ✅ | ✅ | ❌ | Single file |
| XZ | ✅ | ✅ | ✅ | ❌ | Single file |
| TAR | ✅ | ✅ | ❌ | ✅ | No compression |
| 7Z | 🚧 | 🚧 | 🚧 | ✅ | Framework only |
| RAR | ✅* | ❌ | ❌* | ✅ | STORED only |

*RAR: Read-only, STORED compression only

---

## Format Recommendations

### When to Use ZIP

- Cross-platform compatibility needed
- Standard archive format
- Good compression with reasonable speed
- Need for random access

### When to Use GZIP

- Single file compression
- HTTP content encoding
- Log file compression
- Fast compression needed

### When to Use BZIP2

- Text file compression
- Better compression than GZIP acceptable
- Slower compression acceptable

### When to Use XZ

- Maximum compression needed
- Archival storage
- Slower compression acceptable

### When to Use TAR

- Unix/Linux backups
- Preserving file permissions
- Multi-file archives without compression
- Combine with GZIP/BZIP2/XZ for compression

---

## See Also

- [Specifications](Specifications.md) - Technical format specifications
- [API Reference](API-Reference.md) - Format-specific API documentation
- [Examples](Examples.md) - Format usage examples
