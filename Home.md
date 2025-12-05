# DNZip Wiki

Welcome to the DNZip Wiki! This wiki contains comprehensive documentation, specifications, and information about the DNZip library.

## What is DNZip?

**DNZip** is a pure Python ZIP/ZIP64 engine with a strongly tested core, no external dependencies, and a small built-in CLI. It provides full support for reading and writing ZIP and ZIP64 archives, along with support for multiple other archive formats.

## Quick Links

- **[Installation Guide](Installation.md)** - How to install DNZip
- **[Features Overview](Features.md)** - Complete feature list
- **[API Reference](API-Reference.md)** - Python API documentation
- **[CLI Usage](CLI-Usage.md)** - Command-line interface guide
- **[Examples](Examples.md)** - Code examples and tutorials
- **[Architecture](Architecture.md)** - System architecture and design
- **[Specifications](Specifications.md)** - Technical specifications
- **[Format Support](Format-Support.md)** - Supported archive formats
- **[Performance Guide](Performance.md)** - Performance tuning
- **[Troubleshooting](Troubleshooting.md)** - Common issues and solutions
- **[Development Guide](Development.md)** - Contributing and development

## Key Features

- ✅ **Full ZIP/ZIP64 support** (local headers, central directory, ZIP64 EOCD, data descriptors)
- ✅ **Read and write** standard ZIP and ZIP64 archives
- ✅ **Multiple format support**: GZIP, BZIP2, XZ, TAR, 7Z (framework), RAR (read-only)
- ✅ **Compression methods**: STORED, DEFLATE, BZIP2, LZMA, PPMd (framework)
- ✅ **Pure Python, no external dependencies**
- ✅ **Defensive implementation** with bounds checking and CRC32 verification
- ✅ **Streaming support** via `StreamingZipWriter` and data descriptors
- ✅ **Command-line interface** via `python -m dnzip`
- ✅ **GUI support** for archive inspection and management

## Project Status

- **Version**: 0.1.2
- **Status**: Production-ready (195/195 tests passing)
- **License**: Apache License 2.0
- **Python**: 3.8+

## Getting Started

### Installation

```bash
pip install dnzip
```

Or from source:

```bash
git clone https://github.com/DNAi-inc/DNZip.git
cd DNZip
pip install -e .
```

### Quick Example

```python
from dnzip import ZipReader, ZipWriter

# Read an archive
with ZipReader("archive.zip") as z:
    for name in z.list():
        print(name)
    data = z.open("file.txt").read()

# Write an archive
with ZipWriter("output.zip") as z:
    z.add_bytes("hello.txt", b"Hello, World!")
    z.add_file("readme.txt", "/path/to/readme.txt")
```

## Documentation Structure

This wiki is organized into the following sections:

1. **Installation** - Setup and installation instructions
2. **Features** - Complete feature overview
3. **API Reference** - Detailed API documentation
4. **CLI Usage** - Command-line interface documentation
5. **Examples** - Code examples and use cases
6. **Architecture** - System design and architecture
7. **Specifications** - Technical specifications and format details
8. **Format Support** - Supported archive formats and their capabilities
9. **Performance** - Performance tuning and optimization
10. **Troubleshooting** - Common issues and solutions
11. **Development** - Development guide and contribution guidelines

## License

DNZip is licensed under the Apache License 2.0. See the [LICENSE](../LICENSE) file for details.

## Contributing

See the [Development Guide](Development.md) for information on contributing to DNZip.

## Support

For issues, questions, or contributions, please refer to:
- GitHub Issues: [https://github.com/DNAi-inc/DNZip/issues](https://github.com/DNAi-inc/DNZip/issues)
- Documentation: This wiki
- README: [README.md](../README.md)

---

**Last Updated**: 2025-01-XX  
**Wiki Version**: 1.0.0
