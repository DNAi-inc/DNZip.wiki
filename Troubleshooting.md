# Troubleshooting Guide

Common issues and solutions when using DNZip.

## Common Issues

### CRC32 Mismatch Error

**Symptoms:**
- `ZipCrcError` raised when reading entries
- Data appears corrupted or incomplete

**Possible Causes:**
1. Archive file is corrupted or incomplete
2. Archive was modified after creation
3. File transfer issues (network, disk errors)

**Solutions:**

```python
# Option 1: Use warn mode to continue despite CRC errors
from dnzip import ZipReader

with ZipReader("archive.zip", crc_verification="warn") as z:
    data = z.open("file.txt").read()

# Option 2: Skip CRC verification (faster, but less safe)
with ZipReader("archive.zip", crc_verification="skip") as z:
    data = z.open("file.txt").read()

# Option 3: Verify archive integrity first
# python -m dnzip test archive.zip
```

### Path Traversal Detected

**Symptoms:**
- `ZipError` or security error when extracting
- Entry names contain `../` or absolute paths

**Cause:**
- Archive contains malicious or incorrectly formatted entry names

**Solutions:**

```python
# Option 1: Allow absolute paths (use with caution)
from dnzip import ZipReader
from dnzip.utils import safe_extract_path

with ZipReader("archive.zip") as z:
    for entry in z.iter_entries():
        safe_path = safe_extract_path(
            entry.name,
            base_dir="/output",
            allow_absolute_paths=True  # Use carefully!
        )
        # Extract manually

# Option 2: Use CLI with security options
# python -m dnzip extract archive.zip --allow-absolute-paths
```

### Large Archives Consume Too Much Memory

**Symptoms:**
- High memory usage when reading large ZIP files
- Out of memory errors

**Solutions:**

```python
# Enable memory-mapped I/O (default, but can be configured)
from dnzip import ZipReader

# For very large files, use streaming decompression
with ZipReader("large.zip", use_mmap=True, mmap_threshold=100*1024*1024) as z:
    # Memory-mapped I/O reduces memory usage
    for entry in z.iter_files():
        with z.open(entry.name) as f:
            # Process in chunks
            while True:
                chunk = f.read(1024*1024)  # 1MB chunks
                if not chunk:
                    break
                # Process chunk
```

### Slow Compression for Many Files

**Symptoms:**
- Creating archives with many files is slow
- CPU usage is low (single-threaded)

**Solutions:**

```python
# Use multi-threaded compression
from dnzip import ZipWriter

with ZipWriter("archive.zip", threads=4) as z:  # Use 4 threads
    z.add_file("file1.txt", "/path/to/file1.txt")
    z.add_file("file2.txt", "/path/to/file2.txt")
    # ... many files

# Or via CLI
# python -m dnzip create archive.zip folder --threads 4
```

**Note:** Multi-threading is automatically disabled in update mode and with split archives.

### ZIP64 Required Error

**Symptoms:**
- Error when creating archives >4GB or with >65535 entries
- Archive creation fails

**Cause:**
- Archive exceeds ZIP32 limits (4GB file size, 65535 entries)

**Solution:**
- DNZip automatically uses ZIP64 when needed - no action required
- Ensure you're using a recent version of DNZip

### Cannot Read Archives Created by Other Tools

**Symptoms:**
- `ZipFormatError` when reading archives from WinZip, 7-Zip, etc.
- Archive appears valid but DNZIP can't read it

**Possible Causes:**
1. Archive uses unsupported compression method
2. Archive uses encryption (not yet supported)
3. Archive uses unsupported extra fields

**Solutions:**

```python
# Test archive compatibility
# python -m dnzip test archive.zip

# Check archive structure
from dnzip.debug import dump_zip_structure
dump_zip_structure("archive.zip")

# Try reading with different CRC verification mode
with ZipReader("archive.zip", crc_verification="skip") as z:
    # May work if only CRC verification is the issue
    pass
```

### Unicode Filename Issues

**Symptoms:**
- Filenames appear garbled or incorrect
- Encoding errors when reading entry names

**Solutions:**

```python
# DNZip handles UTF-8 filenames automatically
# If issues persist, check extra fields for Unicode Path extra field

from dnzip import ZipReader

with ZipReader("archive.zip") as z:
    for entry in z.iter_entries():
        # Entry.name is already decoded
        print(entry.name)
        
        # Check for Unicode Path extra field
        if entry.extra_fields and entry.extra_fields.unicode_path:
            print(f"Unicode path: {entry.extra_fields.unicode_path.path}")
```

### Performance Issues with Large Files

**Symptoms:**
- Slow decompression of large compressed files
- High memory usage

**Solutions:**

```python
# Use streaming decompression with custom buffer size
from dnzip import ZipReader

with ZipReader("archive.zip", buffer_size=1024*1024) as z:  # 1MB buffer
    with z.open("large_file.txt") as f:
        # Process in chunks
        while True:
            chunk = f.read(1024*1024)
            if not chunk:
                break
            # Process chunk
```

## RAR-Specific Issues

### RAR Compression Not Supported

**Symptoms:**
- `RarUnsupportedFeature` when reading compressed RAR entries
- Only STORED entries can be read

**Cause:**
- RAR uses proprietary compression algorithms not available in Python standard library

**Solutions:**

```python
# Check which entries are extractable
from dnzip import RarReader
from dnzip.utils import get_rar_extractable_entries

with RarReader("archive.rar") as rar:
    extractable = get_rar_extractable_entries(rar)
    for entry in extractable:
        data = rar.read_entry(entry.name)

# Use external tool for compressed entries
from dnzip.utils import extract_rar_with_external_tool

# Requires unrar or 7-Zip installed
extract_rar_with_external_tool("archive.rar", "output_dir")
```

### RAR v5 Format Issues

**Symptoms:**
- Errors reading RAR v5 archives
- Format not recognized

**Solution:**
- DNZip supports RAR v5 format (dev build 0.1.3-dev.48+)
- Update to latest version if experiencing issues

## 7Z-Specific Issues

### 7Z Format Not Fully Implemented

**Symptoms:**
- `ZipUnsupportedFeature` when using 7Z operations
- Framework-only error messages

**Cause:**
- 7Z format support is currently framework-only

**Solution:**
- Use alternative format (ZIP, TAR) for now
- Full 7Z support is planned for future release

## Installation Issues

### Import Errors

**Symptoms:**
- `ModuleNotFoundError: No module named 'dnzip'`
- Import fails

**Solutions:**

```bash
# Verify installation
pip show dnzip

# Reinstall if needed
pip uninstall dnzip
pip install dnzip

# Check Python version (requires 3.8+)
python --version
```

### Permission Errors

**Symptoms:**
- Permission denied during installation
- Cannot write to installation directory

**Solutions:**

```bash
# Use user installation
pip install --user dnzip

# Or use virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install dnzip
```

## CLI Issues

### Command Not Found

**Symptoms:**
- `python -m dnzip` command not found
- Module not found

**Solutions:**

```bash
# Verify installation
python -c "import dnzip; print(dnzip.__version__)"

# Use full path if needed
python3 -m dnzip --help

# Check Python path
python -c "import sys; print(sys.path)"
```

### Progress Indicators Not Showing

**Symptoms:**
- No progress output during long operations
- Operations appear to hang

**Solutions:**

```bash
# Progress is automatically suppressed in non-interactive environments
# Force progress output (if supported)
python -m dnzip extract archive.zip -d output  # Progress shown by default

# Check if running in non-interactive mode
echo $TERM  # Should not be empty
```

## Debugging

### Enable Debug Output

```python
from dnzip.debug import dump_zip_structure, verify_zip_structure

# Print ZIP structure
dump_zip_structure("archive.zip")

# Verify structure
verify_zip_structure("archive.zip")
```

### Check Archive Integrity

```bash
# Test archive
python -m dnzip test archive.zip

# Verify structure
python -m dnzip verify archive.zip

# Get detailed info
python -m dnzip info archive.zip
```

### Inspect Archive Contents

```python
from dnzip import ZipReader

with ZipReader("archive.zip") as z:
    # List all entries
    print("Entries:")
    for name in z.list():
        print(f"  {name}")
    
    # Get statistics
    print(f"Total entries: {z.get_entry_count()}")
    print(f"Total size: {z.get_total_size():,} bytes")
    print(f"Compression ratio: {z.get_compression_ratio():.2%}")
```

## Getting Help

### Check Documentation

1. [API Reference](API-Reference.md)
2. [Examples](Examples.md)
3. [CLI Usage](CLI-Usage.md)
4. [Format Support](Format-Support.md)

### Report Issues

If you encounter an issue not covered here:

1. Check [GitHub Issues](https://github.com/DNAi-inc/DNZip/issues)
2. Create a new issue with:
   - DNZip version
   - Python version
   - Error message and traceback
   - Steps to reproduce
   - Sample archive (if possible)

### Provide Debug Information

When reporting issues, include:

```python
import dnzip
import sys

print(f"DNZip version: {dnzip.__version__}")
print(f"Python version: {sys.version}")
print(f"Platform: {sys.platform}")
```

## See Also

- [Performance Guide](Performance.md) - Performance troubleshooting
- [Examples](Examples.md) - Working code examples
- [API Reference](API-Reference.md) - API documentation
