# Features Overview

DNZip provides comprehensive archive handling capabilities with support for multiple formats and advanced features.

## Core Features

### ZIP/ZIP64 Support

- ✅ **Full ZIP format support** - Standard ZIP archives
- ✅ **ZIP64 support** - Archives >4GB and >65535 entries
- ✅ **Local file headers** - Complete parsing and writing
- ✅ **Central directory** - Full support for central directory records
- ✅ **ZIP64 EOCD** - End of Central Directory with ZIP64 extensions
- ✅ **Data descriptors** - Support for streaming writes
- ✅ **Archive comments** - Archive-level comments (up to 65535 bytes)
- ✅ **Entry comments** - Per-entry comments (up to 65535 bytes)

### Compression Methods

DNZip supports multiple compression methods for ZIP archives:

- ✅ **STORED (0)** - No compression
- ✅ **DEFLATE (8)** - Standard ZIP compression (zlib-based)
- ✅ **BZIP2 (12)** - BZIP2 compression (bz2-based)
- ✅ **LZMA (14)** - LZMA compression (lzma-based)
- 🚧 **PPMd (98)** - Framework in place, not yet implemented

### Compression Levels

- **DEFLATE**: Levels 0-9 (default: 6)
- **BZIP2**: Levels 1-9 (default: 9)
- **LZMA**: Levels 0-9 (default: 6)

## Format Support

### ZIP Format

- ✅ Read and write support
- ✅ ZIP64 extensions
- ✅ Multiple compression methods
- ✅ Extra fields support
- ✅ Comments (archive and entry-level)

### GZIP Format (RFC 1952)

- ✅ Read and write support
- ✅ Single-file compression
- ✅ Filename and comment support
- ✅ Modification time support
- ✅ CRC32 verification

### BZIP2 Format

- ✅ Read and write support
- ✅ Single-file compression
- ✅ Configurable compression levels
- ✅ Streaming support

### XZ Format (LZMA2)

- ✅ Read and write support
- ✅ Single-file compression
- ✅ Excellent compression ratios
- ✅ Configurable compression levels

### TAR Format (USTAR)

- ✅ Read and write support
- ✅ Multi-file archives
- ✅ Directory support
- ✅ File permissions and timestamps
- ✅ Long filename support (via prefix extension)

### 7Z Format

- 🚧 Framework in place
- 🚧 Signature recognition
- 🚧 Version parsing
- ❌ Full parsing/writing (pending)

### RAR Format

- ✅ Read-only support (RAR v4 and v5)
- ✅ Archive listing
- ✅ Metadata extraction
- ❌ Write support (proprietary format)
- ❌ Compressed entries (STORED only)
- ❌ Encrypted archives
- ❌ Split archives

## Advanced Features

### Extra Fields

DNZip supports reading and writing ZIP extra fields:

- ✅ **Unix Extra Field** - UID, GID, permissions
- ✅ **NTFS Extra Field** - NTFS timestamps (mtime, atime, ctime)
- ✅ **Extended Timestamp** - Unix-style timestamps
- ✅ **Unicode Path** - UTF-8 encoded filenames
- ✅ **Auto-generation** - Automatic Unix extra fields from file system

### Streaming Support

- ✅ **StreamingZipWriter** - Write archives without knowing sizes upfront
- ✅ **Data descriptors** - ZIP64-compatible data descriptors
- ✅ **Stream-based reading** - Efficient reading of large files

### Security Features

- ✅ **Path traversal protection** - Prevents `../` attacks during extraction
- ✅ **Bounds checking** - Validates all offsets and sizes
- ✅ **CRC32 verification** - Data integrity checking
- ✅ **Safe extraction** - Validates paths before extraction
- ✅ **Security audit logging** - Optional security event logging

### Error Handling

Comprehensive error hierarchy:

- ✅ **ZipError** - Base exception class
- ✅ **ZipFormatError** - Format/structure errors
- ✅ **ZipUnsupportedFeature** - Unsupported features
- ✅ **ZipCrcError** - CRC32 mismatch
- ✅ **ZipCompressionError** - Compression/decompression errors
- ✅ **RarError** - RAR-specific errors
- ✅ **RarFormatError** - RAR format errors
- ✅ **RarUnsupportedFeature** - Unsupported RAR features

### Debugging and Verification

- ✅ **Debug utilities** - `dump_zip_structure()` and `verify_zip_structure()`
- ✅ **Archive inspection** - Detailed archive analysis
- ✅ **Structure validation** - Comprehensive format validation

### Command-Line Interface

Full-featured CLI with commands for:

- ✅ **List** - List archive contents
- ✅ **Info** - Detailed archive information
- ✅ **Extract** - Extract archives
- ✅ **Create** - Create archives
- ✅ **Test** - Test archive integrity
- ✅ **Verify** - Verify archive structure
- ✅ **GZIP operations** - Compress/decompress GZIP files
- ✅ **BZIP2 operations** - Compress/decompress BZIP2 files
- ✅ **XZ operations** - Compress/decompress XZ files
- ✅ **TAR operations** - Create/list/extract TAR archives
- ✅ **RAR operations** - List/extract RAR archives (read-only)
- ✅ **Progress indicators** - Visual progress for long operations

### GUI Support

- ✅ **Archive inspection GUI** - Visual archive browser
- ✅ **Format detection** - Automatic format detection
- ✅ **Statistics display** - Detailed archive statistics
- ✅ **Progress logging** - GUI progress indicators
- ✅ **Drag-and-drop** - Archive file handling

### Utility Functions

Extensive utility functions for:

- ✅ **Archive comparison** - Compare two archives
- ✅ **Archive merging** - Merge multiple archives
- ✅ **Format detection** - Detect archive format
- ✅ **Archive statistics** - Get detailed statistics
- ✅ **Archive conversion** - Convert between formats
- ✅ **Archive search** - Search archive contents
- ✅ **Archive optimization** - Optimize archives
- ✅ **Archive validation** - Validate and repair archives
- ✅ **Batch processing** - Process multiple archives

## Performance Features

### Memory Optimization

- ✅ **Memory-mapped I/O** - For large archives (>100MB)
- ✅ **Streaming decompression** - Process files in chunks
- ✅ **Configurable buffer sizes** - Customize I/O buffers

### Multi-threading

- ✅ **Parallel compression** - Multi-threaded compression for many files
- ✅ **Configurable thread count** - Control parallelism

## Defensive Implementation

DNZip includes extensive defensive programming:

- ✅ **Bounds checking** - All offsets and sizes validated
- ✅ **CRC32 verification** - Data integrity checks
- ✅ **Safe error handling** - Graceful handling of malformed archives
- ✅ **Input validation** - Comprehensive input validation
- ✅ **Path sanitization** - Secure path handling

## Pure Python Implementation

- ✅ **No external dependencies** - Uses only Python standard library
- ✅ **Cross-platform** - Works on all Python-supported platforms
- ✅ **Easy deployment** - No native dependencies to compile

## Testing

- ✅ **Comprehensive test suite** - 195 tests covering all features
- ✅ **Property-based testing** - Hypothesis-based tests
- ✅ **Edge case coverage** - Extensive edge case testing
- ✅ **Format compatibility** - Tests against real-world archives

## Documentation

- ✅ **API documentation** - Complete API reference
- ✅ **Sphinx documentation** - Generated documentation
- ✅ **Code examples** - Extensive examples
- ✅ **CLI documentation** - Complete CLI reference
- ✅ **Wiki** - Comprehensive wiki documentation

## Limitations

### Not Yet Implemented

- ❌ **PPMd compression** - Framework in place, implementation pending
- ❌ **7Z full support** - Framework only, full parsing/writing pending
- ❌ **RAR write support** - Proprietary format, read-only
- ❌ **RAR compression** - Only STORED entries supported
- ❌ **Encryption** - ZIP encryption not yet supported
- ❌ **Split archives** - Multi-part archives not yet supported

### Known Limitations

- **RAR format**: Read-only, STORED compression only
- **7Z format**: Framework only, not fully functional
- **PPMd compression**: Framework in place, not implemented

## Future Enhancements

Planned features (see [TODO.md](../TODO.md) and [GENERAL_TODO.md](../GENERAL_TODO.md)):

- 🔄 Full 7Z format support
- 🔄 PPMd compression implementation
- 🔄 ZIP encryption support
- 🔄 Split archive support
- 🔄 Additional format support
