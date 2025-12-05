# Code Examples

Practical examples demonstrating DNZip usage.

## Basic Operations

### Reading an Archive

```python
from dnzip import ZipReader

with ZipReader("archive.zip") as z:
    # List all entries
    for name in z.list():
        print(name)
    
    # Get entry metadata
    info = z.get_info("file.txt")
    if info:
        print(f"Size: {info.uncompressed_size} bytes")
        print(f"Compressed: {info.compressed_size} bytes")
    
    # Read entry contents
    with z.open("file.txt") as f:
        data = f.read()
        print(data.decode("utf-8"))
```

### Writing an Archive

```python
from dnzip import ZipWriter

with ZipWriter("archive.zip", archive_comment="Created with DNZip") as z:
    # Add data from bytes
    z.add_bytes("hello.txt", b"Hello, World!", comment="Greeting file")
    
    # Add file from disk
    z.add_file("readme.txt", "/path/to/readme.txt", comment="Documentation")
    
    # Add with specific compression
    z.add_bytes("data.bin", b"\x00\x01\x02", compression="stored")
```

### Compression Methods

```python
from dnzip import ZipWriter

with ZipWriter("mixed.zip") as z:
    # No compression
    z.add_bytes("raw.bin", b"\x00\x01\x02", compression="stored")
    
    # DEFLATE (default)
    z.add_bytes("text.txt", b"Compressible text" * 100, compression="deflate")
    
    # DEFLATE with maximum compression
    z.add_bytes("best.txt", b"Text" * 1000, compression="deflate", compression_level=9)
    
    # BZIP2 compression
    z.add_bytes("bzip2.txt", b"Text" * 1000, compression="bzip2", compression_level=9)
    
    # LZMA compression
    z.add_bytes("lzma.txt", b"Text" * 1000, compression="lzma", compression_level=9)
```

## Advanced Examples

### Archive with Metadata

```python
from dnzip import ZipWriter
from dnzip.structures import ExtraFields, UnixExtraField, ExtendedTimestampExtraField
from datetime import datetime
import os

def create_backup_archive(source_dir, archive_path):
    """Create backup archive preserving file metadata."""
    with ZipWriter(archive_path, archive_comment=f"Backup: {datetime.now()}") as z:
        for root, dirs, files in os.walk(source_dir):
            for file in files:
                source_path = os.path.join(root, file)
                archive_name = os.path.relpath(source_path, source_dir)
                
                # Get file metadata
                stat = os.stat(source_path)
                
                # Create extra fields
                extra_fields = ExtraFields()
                extra_fields.unix = UnixExtraField(
                    version=1,
                    uid=stat.st_uid,
                    gid=stat.st_gid
                )
                extra_fields.extended_timestamp = ExtendedTimestampExtraField(
                    mtime=datetime.fromtimestamp(stat.st_mtime)
                )
                
                # Add file with metadata
                z.add_file(
                    archive_name,
                    source_path,
                    compression="deflate",
                    compression_level=6,
                    extra_fields=extra_fields,
                    comment=f"Backed up: {datetime.fromtimestamp(stat.st_mtime)}"
                )

create_backup_archive("/path/to/source", "backup.zip")
```

### Streaming Large Files

```python
from dnzip import StreamingZipWriter

def archive_large_file(source_path, archive_path):
    """Archive a large file using streaming."""
    with open(source_path, "rb") as src, StreamingZipWriter(archive_path) as z:
        z.add_stream("large.bin", src)
```

### Selective Extraction

```python
from dnzip import ZipReader
import os

def extract_filtered(archive_path, output_dir, filter_func):
    """Extract only entries matching filter function."""
    os.makedirs(output_dir, exist_ok=True)
    
    with ZipReader(archive_path) as z:
        for entry in z.iter_files():
            if filter_func(entry):
                output_path = os.path.join(output_dir, entry.name)
                os.makedirs(os.path.dirname(output_path), exist_ok=True)
                
                with z.open(entry.name) as src:
                    with open(output_path, "wb") as dst:
                        dst.write(src.read())
                
                print(f"Extracted: {entry.name}")

# Extract only Python files
extract_filtered(
    "archive.zip",
    "output",
    lambda entry: entry.name.endswith(".py")
)

# Extract only large files
extract_filtered(
    "archive.zip",
    "output",
    lambda entry: entry.uncompressed_size > 1024 * 1024  # >1MB
)
```

### Archive Comparison

```python
from dnzip import ZipReader

def compare_archives(archive1_path, archive2_path):
    """Compare two archives and report differences."""
    with ZipReader(archive1_path) as z1, ZipReader(archive2_path) as z2:
        entries1 = {entry.name: entry for entry in z1.iter_entries()}
        entries2 = {entry.name: entry for entry in z2.iter_entries()}
        
        # Find differences
        only_in_1 = set(entries1.keys()) - set(entries2.keys())
        only_in_2 = set(entries2.keys()) - set(entries1.keys())
        common = set(entries1.keys()) & set(entries2.keys())
        
        print(f"Only in {archive1_path}: {len(only_in_1)} entries")
        print(f"Only in {archive2_path}: {len(only_in_2)} entries")
        print(f"Common: {len(common)} entries")
        
        # Compare common entries
        different = []
        for name in common:
            e1, e2 = entries1[name], entries2[name]
            if (e1.uncompressed_size != e2.uncompressed_size or
                e1.date_time != e2.date_time):
                different.append(name)
        
        print(f"Different: {len(different)} entries")
        return {
            "only_in_1": only_in_1,
            "only_in_2": only_in_2,
            "different": different
        }

compare_archives("archive1.zip", "archive2.zip")
```

### Archive Validation

```python
from dnzip import ZipReader
from dnzip.errors import ZipCrcError, ZipFormatError

def validate_archive(archive_path):
    """Validate archive and report issues."""
    try:
        with ZipReader(archive_path, crc_verification="strict") as z:
            issues = []
            for entry in z.iter_files():
                try:
                    data = z.open(entry.name).read()
                    print(f"✓ {entry.name}: OK")
                except ZipCrcError:
                    issues.append(f"CRC error: {entry.name}")
                    print(f"✗ {entry.name}: CRC32 mismatch")
            
            if not issues:
                print("Archive is valid")
                return True
            else:
                print(f"Found {len(issues)} issues")
                return False
    except ZipFormatError as e:
        print(f"Archive format error: {e}")
        return False

validate_archive("archive.zip")
```

### Format Conversion

```python
from dnzip import ZipReader, TarWriter, GzipWriter, Bzip2Writer, XzWriter

def convert_zip_to_tar(zip_path, tar_path):
    """Convert ZIP archive to TAR archive."""
    with ZipReader(zip_path) as z, TarWriter(tar_path) as tar:
        for entry in z.iter_entries():
            if entry.is_dir:
                tar.add_directory(entry.name)
            else:
                data = z.open(entry.name).read()
                tar.add_bytes(entry.name, data)

def compress_with_multiple_formats(file_path):
    """Compress a file using multiple formats."""
    with open(file_path, "rb") as src:
        data = src.read()
    
    # GZIP
    with GzipWriter(f"{file_path}.gz") as gz:
        gz.write(data)
    
    # BZIP2
    with Bzip2Writer(f"{file_path}.bz2") as bz2:
        bz2.write(data)
    
    # XZ
    with XzWriter(f"{file_path}.xz") as xz:
        xz.write(data)
    
    print(f"Compressed {file_path} with GZIP, BZIP2, and XZ")

convert_zip_to_tar("archive.zip", "archive.tar")
compress_with_multiple_formats("large_file.txt")
```

### Archive Statistics

```python
from dnzip import ZipReader
from collections import defaultdict
import os

def generate_archive_report(archive_path):
    """Generate detailed archive report."""
    with ZipReader(archive_path) as z:
        # Basic statistics
        total_entries = z.get_entry_count()
        total_size = z.get_total_size()
        compressed_size = z.get_total_compressed_size()
        compression_ratio = z.get_compression_ratio()
        
        # Compression method breakdown
        methods = defaultdict(int)
        extensions = defaultdict(int)
        
        for entry in z.iter_files():
            method_name = {
                0: "STORED",
                8: "DEFLATE",
                12: "BZIP2",
                14: "LZMA"
            }.get(entry.compression_method, "UNKNOWN")
            methods[method_name] += 1
            
            ext = os.path.splitext(entry.name)[1].lower()
            extensions[ext] += 1
        
        # Print report
        print(f"Archive: {archive_path}")
        print(f"Total entries: {total_entries}")
        print(f"Total size: {total_size:,} bytes ({total_size / 1024 / 1024:.2f} MB)")
        print(f"Compressed size: {compressed_size:,} bytes ({compressed_size / 1024 / 1024:.2f} MB)")
        print(f"Compression ratio: {compression_ratio:.2%}")
        print(f"\nCompression methods:")
        for method, count in methods.items():
            print(f"  {method}: {count} files")
        print(f"\nFile extensions:")
        for ext, count in sorted(extensions.items(), key=lambda x: -x[1])[:10]:
            print(f"  {ext or '(no extension)'}: {count} files")

generate_archive_report("archive.zip")
```

### Batch Processing

```python
from dnzip import ZipReader, ZipWriter
import os
import glob

def batch_extract(archive_pattern, output_base):
    """Extract multiple archives."""
    for archive_path in glob.glob(archive_pattern):
        output_dir = os.path.join(output_base, os.path.basename(archive_path).replace(".zip", ""))
        os.makedirs(output_dir, exist_ok=True)
        
        try:
            with ZipReader(archive_path) as z:
                for entry in z.iter_files():
                    output_path = os.path.join(output_dir, entry.name)
                    os.makedirs(os.path.dirname(output_path), exist_ok=True)
                    
                    with z.open(entry.name) as src:
                        with open(output_path, "wb") as dst:
                            dst.write(src.read())
            
            print(f"✓ Extracted: {archive_path}")
        except Exception as e:
            print(f"✗ Failed: {archive_path} - {e}")

def batch_create(source_dirs, output_pattern):
    """Create archives from multiple directories."""
    for i, source_dir in enumerate(source_dirs):
        archive_path = output_pattern.format(i=i)
        
        try:
            with ZipWriter(archive_path) as z:
                for root, dirs, files in os.walk(source_dir):
                    for file in files:
                        source_path = os.path.join(root, file)
                        archive_name = os.path.relpath(source_path, source_dir)
                        z.add_file(archive_name, source_path)
            
            print(f"✓ Created: {archive_path}")
        except Exception as e:
            print(f"✗ Failed: {archive_path} - {e}")

# Extract all ZIP files in current directory
batch_extract("*.zip", "extracted")

# Create archives from multiple directories
batch_create(["dir1", "dir2", "dir3"], "backup_{i}.zip")
```

### Error Handling

```python
from dnzip import ZipReader, ZipWriter
from dnzip.errors import ZipError, ZipFormatError, ZipCrcError, ZipUnsupportedFeature

def safe_read_archive(archive_path):
    """Safely read archive with comprehensive error handling."""
    try:
        with ZipReader(archive_path, crc_verification="warn") as z:
            for entry in z.iter_files():
                try:
                    data = z.open(entry.name).read()
                    print(f"✓ {entry.name}: {len(data)} bytes")
                except ZipCrcError:
                    print(f"⚠ {entry.name}: CRC32 mismatch (skipped)")
                except ZipUnsupportedFeature as e:
                    print(f"⚠ {entry.name}: {e}")
    except ZipFormatError as e:
        print(f"✗ Format error: {e}")
        return False
    except ZipError as e:
        print(f"✗ Error: {e}")
        return False
    return True

def safe_write_archive(archive_path, files):
    """Safely write archive with error handling."""
    try:
        with ZipWriter(archive_path) as z:
            for name, data in files:
                try:
                    z.add_bytes(name, data)
                    print(f"✓ Added: {name}")
                except ZipError as e:
                    print(f"✗ Failed to add {name}: {e}")
    except ZipError as e:
        print(f"✗ Failed to create archive: {e}")
        return False
    return True

safe_read_archive("archive.zip")
safe_write_archive("output.zip", [("file1.txt", b"data1"), ("file2.txt", b"data2")])
```

## See Also

- [API Reference](API-Reference.md) - Complete API documentation
- [CLI Usage](CLI-Usage.md) - Command-line examples
- [Performance Guide](Performance.md) - Performance optimization examples
