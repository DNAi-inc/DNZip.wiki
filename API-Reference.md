# API Reference

Complete API reference for DNZip Python library.

## Core Classes

### ZipReader

Read ZIP and ZIP64 archives.

#### Constructor

```python
ZipReader(path_or_file, crc_verification: str = "strict")
```

**Parameters:**
- `path_or_file` (str | pathlib.Path | BinaryIO): Path to archive or file-like object
- `crc_verification` (str): CRC32 verification mode:
  - `"strict"` (default): Raise `ZipCrcError` on mismatch
  - `"warn"`: Warn but continue on mismatch
  - `"skip"`: Skip CRC verification

**Returns:** `ZipReader` instance

#### Methods

##### `list() -> list[str]`

List all entry names in the archive.

**Returns:** List of entry names (strings)

##### `get_info(name: str) -> ZipEntry | None`

Get metadata for a specific entry.

**Parameters:**
- `name` (str): Entry name

**Returns:** `ZipEntry` object or `None` if not found

##### `open(name: str) -> BinaryIO`

Open an entry for reading decompressed data.

**Parameters:**
- `name` (str): Entry name

**Returns:** File-like object (supports context manager)

**Raises:** `KeyError` if entry doesn't exist

##### `__iter__() -> Iterator[str]`

Iterate over entry names. Enables `for name in zip_reader:` pattern.

**Returns:** Iterator of entry names

##### `iter_entries() -> Iterator[ZipEntry]`

Iterate over ZipEntry objects with full metadata.

**Returns:** Iterator of `ZipEntry` objects

##### `iter_files() -> Iterator[ZipEntry]`

Iterate over file entries only (excluding directories).

**Returns:** Iterator of `ZipEntry` objects for files

##### `get_entry_count() -> int`

Get total number of entries (files and directories).

**Returns:** Entry count

##### `get_total_size() -> int`

Get total uncompressed size of all file entries.

**Returns:** Total size in bytes

##### `get_total_compressed_size() -> int`

Get total compressed size of all file entries.

**Returns:** Total compressed size in bytes

##### `get_compression_ratio() -> float`

Get overall compression ratio (compressed_size / uncompressed_size).

**Returns:** Compression ratio (0.0 for empty archives)

##### `get_oldest_entry() -> ZipEntry | None`

Get entry with oldest modification time.

**Returns:** `ZipEntry` or `None` for empty archives

##### `get_newest_entry() -> ZipEntry | None`

Get entry with newest modification time.

**Returns:** `ZipEntry` or `None` for empty archives

##### `get_archive_comment() -> bytes`

Get the archive comment from EOCD record.

**Returns:** Archive comment bytes (empty if none)

##### `close() -> None`

Close the underlying file handle.

#### Context Manager

```python
with ZipReader("archive.zip") as z:
    # Use reader
    pass
```

---

### ZipWriter

Write ZIP and ZIP64 archives.

#### Constructor

```python
ZipWriter(path_or_file, mode: str = "w", archive_comment: bytes | str = b"")
```

**Parameters:**
- `path_or_file` (str | pathlib.Path | BinaryIO): Output path or file-like object
- `mode` (str): Currently only `"w"` (write new archive)
- `archive_comment` (bytes | str): Optional archive comment (max 65535 bytes)

**Returns:** `ZipWriter` instance

#### Methods

##### `add_bytes(name: str, data: bytes, compression: str = "deflate", comment: bytes | str = b"", compression_level: int = 6, extra_fields: ExtraFields | None = None) -> None`

Add an entry from in-memory data.

**Parameters:**
- `name` (str): Entry name in archive
- `data` (bytes): Entry data
- `compression` (str): Compression method (`"stored"`, `"deflate"`, `"bzip2"`, `"lzma"`)
- `comment` (bytes | str): Optional entry comment (max 65535 bytes)
- `compression_level` (int): Compression level (0-9 for DEFLATE/LZMA, 1-9 for BZIP2)
- `extra_fields` (ExtraFields | None): Optional extra fields

##### `add_file(name_in_zip: str, source_path: str | Path, compression: str = "deflate", comment: bytes | str = b"", compression_level: int = 6, extra_fields: ExtraFields | None = None, auto_unix_extra: bool = True) -> None`

Add an entry from a file on disk.

**Parameters:**
- `name_in_zip` (str): Entry name in archive
- `source_path` (str | Path): Path to source file
- `compression` (str): Compression method
- `comment` (bytes | str): Optional entry comment
- `compression_level` (int): Compression level
- `extra_fields` (ExtraFields | None): Optional extra fields
- `auto_unix_extra` (bool): Auto-generate Unix extra fields from file system

##### `add_stream(name: str, stream: BinaryIO, compression: str = "deflate", compression_level: int = 6, extra_fields: ExtraFields | None = None) -> None`

Add an entry from a stream (unknown size).

**Parameters:**
- `name` (str): Entry name in archive
- `stream` (BinaryIO): File-like object with `read()` method
- `compression` (str): Compression method
- `compression_level` (int): Compression level
- `extra_fields` (ExtraFields | None): Optional extra fields

##### `close() -> None`

Finalize the central directory/ZIP64 records and close the archive.

#### Context Manager

```python
with ZipWriter("archive.zip") as z:
    z.add_bytes("file.txt", b"data")
```

---

### StreamingZipWriter

Write ZIP archives using data descriptors (for unknown sizes).

#### Constructor

```python
StreamingZipWriter(path_or_file, archive_comment: bytes | str = b"")
```

**Parameters:**
- `path_or_file` (str | pathlib.Path | BinaryIO): Output path or file-like object
- `archive_comment` (bytes | str): Optional archive comment

**Returns:** `StreamingZipWriter` instance

#### Methods

Same as `ZipWriter`, but uses data descriptors for streaming writes.

---

## Format-Specific Readers/Writers

### GzipReader

Read GZIP compressed files.

```python
GzipReader(path_or_file, crc_verification: str = "strict")
```

**Properties:**
- `filename` (str | None): Original filename
- `comment` (str | None): File comment
- `mtime` (int | None): Modification time (Unix timestamp)

**Methods:**
- `read(size: int = -1) -> bytes`: Read and decompress data
- `close() -> None`: Close the file

### GzipWriter

Write GZIP compressed files.

```python
GzipWriter(path_or_file, filename: str | None = None, comment: str | None = None, mtime: int | None = None, compression_level: int = 6)
```

**Methods:**
- `write(data: bytes) -> int`: Compress and write data
- `close() -> None`: Finalize and close the file

### Bzip2Reader

Read BZIP2 compressed files.

```python
Bzip2Reader(path_or_file)
```

**Methods:**
- `read(size: int = -1) -> bytes`: Read and decompress data
- `close() -> None`: Close the file

### Bzip2Writer

Write BZIP2 compressed files.

```python
Bzip2Writer(path_or_file, compression_level: int = 9)
```

**Methods:**
- `write(data: bytes) -> int`: Compress and write data
- `close() -> None`: Finalize and close the file

### XzReader

Read XZ compressed files.

```python
XzReader(path_or_file)
```

**Methods:**
- `read(size: int = -1) -> bytes`: Read and decompress data
- `close() -> None`: Close the file

### XzWriter

Write XZ compressed files.

```python
XzWriter(path_or_file, compression_level: int = 6)
```

**Methods:**
- `write(data: bytes) -> int`: Compress and write data
- `close() -> None`: Finalize and close the file

### TarReader

Read TAR archives.

```python
TarReader(path_or_file)
```

**Methods:**
- `list() -> list[str]`: List all entry names
- `get_entry(name: str) -> TarEntry | None`: Get entry metadata
- `read_entry(name: str) -> bytes`: Read entry data
- `iter_entries() -> Iterator[TarEntry]`: Iterate over entries
- `close() -> None`: Close the archive

### TarWriter

Write TAR archives.

```python
TarWriter(path_or_file)
```

**Methods:**
- `add_bytes(name: str, data: bytes, mode: int = 0o644, mtime: datetime | None = None) -> None`: Add entry from bytes
- `add_file(name_in_tar: str, source_path: str | Path) -> None`: Add entry from file
- `add_directory(name: str) -> None`: Add directory entry
- `close() -> None`: Finalize and close the archive

### RarReader

Read RAR archives (read-only, STORED compression only).

```python
RarReader(path_or_file)
```

**Methods:**
- `list() -> list[str]`: List all entry names
- `get_entry(name: str) -> RarEntry | None`: Get entry metadata
- `read_entry(name: str) -> bytes`: Read entry data (STORED only)
- `iter_entries() -> Iterator[RarEntry]`: Iterate over entries
- `iter_files() -> Iterator[RarEntry]`: Iterate over files only
- `get_entry_count() -> int`: Get total entry count
- `get_total_size() -> int`: Get total uncompressed size
- `get_total_compressed_size() -> int`: Get total compressed size
- `close() -> None`: Close the archive

### SevenZipReader / SevenZipWriter

7Z format framework (not fully implemented).

```python
SevenZipReader(path_or_file)
SevenZipWriter(path_or_file, compression_method: str = "lzma2", compression_level: int = 6)
```

**Note:** Currently framework only. Full implementation pending.

---

## Data Structures

### ZipEntry

ZIP entry metadata.

**Attributes:**
- `name` (str): Entry name
- `uncompressed_size` (int): Uncompressed size in bytes
- `compressed_size` (int): Compressed size in bytes
- `compression_method` (int): Compression method code
- `is_dir` (bool): True if directory entry
- `date_time` (datetime): Modification date/time
- `crc32` (int): CRC32 checksum
- `comment` (bytes | None): Entry comment
- `extra_fields` (ExtraFields | None): Extra fields data

### TarEntry

TAR entry metadata.

**Attributes:**
- `name` (str): Entry name
- `size` (int): Entry size in bytes
- `mode` (int): File permissions
- `mtime` (datetime): Modification time
- `type` (str): Entry type (file, directory, etc.)

### RarEntry

RAR entry metadata.

**Attributes:**
- `name` (str): Entry name
- `size` (int): Uncompressed size
- `compressed_size` (int): Compressed size
- `is_directory` (bool): True if directory
- `is_encrypted` (bool): True if encrypted (not supported)
- `compression_method` (int): Compression method code
- `crc32` (int): CRC32 checksum
- `mtime` (datetime | None): Modification time
- `attributes` (int): File attributes
- `version` (int): RAR version needed to extract
- `host_os` (int): Host operating system code

### ExtraFields

ZIP extra fields container.

**Attributes:**
- `unix` (UnixExtraField | None): Unix extra field
- `ntfs` (NtfsExtraField | None): NTFS extra field
- `extended_timestamp` (ExtendedTimestampExtraField | None): Extended timestamp
- `unicode_path` (UnicodePathExtraField | None): Unicode path

---

## Exception Classes

### ZipError

Base exception for all DNZIP errors.

### ZipFormatError

Raised for format/structure errors.

### ZipUnsupportedFeature

Raised when encountering unsupported features.

### ZipCrcError

Raised on CRC32 checksum mismatch.

### ZipCompressionError

Raised on compression/decompression errors.

### RarError

Base exception for RAR errors.

### RarFormatError

Raised for RAR format errors.

### RarUnsupportedFeature

Raised for unsupported RAR features.

---

## Utility Functions

See [utils.py](../dnzip/utils.py) for extensive utility functions including:

- `compare_archives()` - Compare two archives
- `merge_archives()` - Merge multiple archives
- `detect_archive_format()` - Detect archive format
- `get_archive_statistics()` - Get archive statistics
- `convert_archive()` - Convert between formats
- `search_archive()` - Search archive contents
- And many more...

---

## Debug Utilities

### dump_zip_structure(path: str) -> None

Print human-readable ZIP structure breakdown.

### verify_zip_structure(path: str) -> None

Perform structural validation checks.

---

For more detailed information, see the [Sphinx documentation](../docs/) or source code.
