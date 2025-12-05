# Architecture

Overview of DNZip's system architecture and design principles.

## Design Principles

### Pure Python Implementation

DNZip is implemented entirely in Python, using only the standard library:
- No external dependencies
- Cross-platform compatibility
- Easy deployment
- No compilation required

### Defensive Programming

DNZip follows defensive programming practices:
- **Bounds checking**: All offsets and sizes are validated
- **CRC32 verification**: Data integrity checks
- **Safe error handling**: Graceful handling of malformed archives
- **Input validation**: Comprehensive input validation
- **Path sanitization**: Secure path handling

### Modular Design

The codebase is organized into focused modules:

```
dnzip/
├── __init__.py          # Public API exports
├── __main__.py          # CLI entrypoint
├── reader.py            # ZipReader implementation
├── writer.py            # ZipWriter implementation
├── stream.py            # StreamingZipWriter implementation
├── structures.py        # ZIP structure definitions and parsers
├── constants.py         # ZIP and ZIP64 format constants
├── utils.py             # Utility functions (CRC32, timestamps, I/O)
├── errors.py            # Exception classes
├── debug.py             # Debugging utilities
├── gzip_reader.py       # GZIP reader
├── gzip_writer.py       # GZIP writer
├── bzip2_reader.py      # BZIP2 reader
├── bzip2_writer.py      # BZIP2 writer
├── xz_reader.py          # XZ reader
├── xz_writer.py         # XZ writer
├── tar_reader.py        # TAR reader
├── tar_writer.py        # TAR writer
├── sevenz_reader.py     # 7Z reader (framework)
├── sevenz_writer.py     # 7Z writer (framework)
├── rar_reader.py        # RAR reader (read-only)
├── encryption.py        # Encryption framework (future)
├── progress.py          # Progress tracking
├── security_audit.py    # Security audit logging
├── gui.py               # GUI support
└── benchmark.py        # Benchmarking utilities
```

## Core Components

### Reader Architecture

The `ZipReader` class follows a layered architecture:

1. **File I/O Layer**: Handles file opening, memory-mapped I/O
2. **Structure Parser Layer**: Parses ZIP structures (headers, central directory)
3. **Entry Management Layer**: Manages entry metadata and indexing
4. **Decompression Layer**: Handles decompression (DEFLATE, BZIP2, LZMA)
5. **Public API Layer**: Provides high-level interface

**Key Design Decisions:**
- Lazy loading: Central directory parsed on first access
- Memory efficiency: Memory-mapped I/O for large files
- Streaming: Supports streaming decompression
- Error recovery: Graceful handling of malformed data

### Writer Architecture

The `ZipWriter` class uses a two-pass approach:

1. **First Pass**: Write local file headers and compressed data
2. **Second Pass**: Write central directory and ZIP64 records

**Key Design Decisions:**
- Data descriptors: Support for streaming writes
- ZIP64 auto-detection: Automatically uses ZIP64 when needed
- Compression pipeline: Efficient compression with configurable levels
- Error handling: Rollback on failure

### Streaming Architecture

`StreamingZipWriter` uses data descriptors:

1. **Local Header**: Written with unknown size (0xFFFFFFFF)
2. **Compressed Data**: Written as stream
3. **Data Descriptor**: Written after data with actual sizes
4. **Central Directory**: Written at end with correct sizes

**Benefits:**
- Unknown size support
- Memory efficient
- ZIP64 compatible

## Format Support Architecture

### Format Detection

DNZip uses signature-based format detection:

```python
def detect_archive_format(path):
    with open(path, 'rb') as f:
        signature = f.read(4)
        if signature == b'PK\x03\x04':
            return 'zip'
        elif signature == b'\x1f\x8b':
            return 'gzip'
        # ... etc
```

### Format-Specific Readers/Writers

Each format has dedicated reader/writer classes:
- **GzipReader/GzipWriter**: RFC 1952 implementation
- **Bzip2Reader/Bzip2Writer**: BZIP2 format
- **XzReader/XzWriter**: XZ/LZMA2 format
- **TarReader/TarWriter**: USTAR format
- **RarReader**: RAR v4/v5 (read-only)
- **SevenZipReader/SevenZipWriter**: 7Z framework

### Compression Pipeline

Compression follows a standard pipeline:

1. **Input**: Raw data or file stream
2. **Compression**: Standard library compression (zlib, bz2, lzma)
3. **CRC32 Calculation**: Parallel CRC32 calculation
4. **Output**: Compressed data + metadata

## Data Structures

### ZipEntry

Represents a ZIP entry with metadata:

```python
@dataclass
class ZipEntry:
    name: str
    uncompressed_size: int
    compressed_size: int
    compression_method: int
    is_dir: bool
    date_time: datetime
    crc32: int
    comment: bytes | None
    extra_fields: ExtraFields | None
```

### ExtraFields

Container for ZIP extra fields:

```python
@dataclass
class ExtraFields:
    unix: UnixExtraField | None
    ntfs: NtfsExtraField | None
    extended_timestamp: ExtendedTimestampExtraField | None
    unicode_path: UnicodePathExtraField | None
```

### Structure Parsers

ZIP structures are parsed using struct-based parsers:

- **LocalFileHeader**: Parsed from file data
- **CentralDirectoryRecord**: Parsed from central directory
- **EndOfCentralDirectory**: Parsed from EOCD
- **ZIP64EndOfCentralDirectory**: Parsed from ZIP64 EOCD
- **ZIP64EndOfCentralDirectoryLocator**: ZIP64 locator

## Error Handling Architecture

### Exception Hierarchy

```
ZipError (base)
├── ZipFormatError (format/structure errors)
├── ZipUnsupportedFeature (unsupported features)
├── ZipCrcError (CRC32 mismatch)
└── ZipCompressionError (compression errors)

RarError (base)
├── RarFormatError (RAR format errors)
├── RarUnsupportedFeature (unsupported RAR features)
└── RarCompressionError (RAR compression errors)
```

### Error Recovery

DNZip implements graceful error recovery:
- **Format errors**: Clear error messages with context
- **CRC errors**: Configurable handling (strict/warn/skip)
- **Unsupported features**: Helpful error messages with alternatives

## Security Architecture

### Path Traversal Protection

Extraction paths are validated:

```python
def safe_extract_path(name, base_dir):
    # Normalize path
    path = os.path.normpath(name)
    # Check for traversal
    if path.startswith('..') or os.path.isabs(path):
        raise SecurityError("Path traversal detected")
    # Join with base directory
    return os.path.join(base_dir, path)
```

### Security Audit Logging

Optional security event logging:

```python
class SecurityAuditLogger:
    def log_extraction(self, entry_name, path):
        # Log extraction events
        pass
    
    def log_path_traversal(self, attempted_path):
        # Log security violations
        pass
```

## Performance Architecture

### Memory Management

- **Memory-mapped I/O**: For large archives (>100MB)
- **Streaming**: Process files in chunks
- **Lazy loading**: Load data on demand
- **Buffer management**: Configurable buffer sizes

### Multi-threading

- **Parallel compression**: Multi-threaded compression for many files
- **Thread pool**: Configurable thread count
- **Thread safety**: Safe concurrent access patterns

### I/O Optimization

- **Buffered I/O**: Efficient file I/O
- **Memory mapping**: Reduced memory usage for large files
- **Streaming**: Avoid loading entire files into memory

## Testing Architecture

### Test Organization

```
tests/
├── test_reader.py       # ZipReader tests
├── test_writer.py       # ZipWriter tests
├── test_stream.py       # StreamingZipWriter tests
├── test_structures.py   # Structure parsing tests
├── test_gzip.py        # GZIP format tests
├── test_bzip2.py       # BZIP2 format tests
├── test_xz.py          # XZ format tests
├── test_tar.py         # TAR format tests
├── test_rar.py         # RAR format tests
├── test_utils.py       # Utility function tests
├── test_errors.py      # Error handling tests
└── test_integration.py # Integration tests
```

### Test Strategy

- **Unit tests**: Individual component testing
- **Integration tests**: End-to-end testing
- **Property-based tests**: Hypothesis-based testing
- **Format compatibility**: Tests against real-world archives

## Extension Points

### Custom Compression Methods

Framework for adding custom compression:

```python
class CustomCompression:
    def compress(self, data, level):
        # Custom compression implementation
        pass
    
    def decompress(self, data):
        # Custom decompression implementation
        pass
```

### Format Plugins

Framework for format plugins:

```python
class FormatPlugin:
    def detect(self, signature):
        # Format detection
        pass
    
    def read(self, path):
        # Format reading
        pass
    
    def write(self, path, entries):
        # Format writing
        pass
```

## Future Architecture Considerations

### Planned Enhancements

1. **Encryption Support**: Framework in place, implementation pending
2. **Split Archives**: Multi-part archive support
3. **Full 7Z Support**: Complete 7Z format implementation
4. **PPMd Compression**: PPMd method implementation
5. **Plugin System**: Extensible format plugin system

## See Also

- [Specifications](Specifications.md) - Technical specifications
- [Format Support](Format-Support.md) - Format implementation details
- [Development Guide](Development.md) - Contributing guidelines
