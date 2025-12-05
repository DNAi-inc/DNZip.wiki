# Command-Line Interface (CLI) Usage

DNZip provides a comprehensive command-line interface for archive operations.

## Invocation

```bash
python -m dnzip <command> [options]
```

## Commands

### List Archive Contents

List all entries in an archive:

```bash
python -m dnzip list archive.zip
```

**Output:** One entry name per line

### Show Detailed Information

Display detailed information about an archive:

```bash
python -m dnzip info archive.zip
```

**Output:** Table showing:
- Entry names
- Uncompressed sizes
- Compressed sizes
- Compression methods

### Extract Archive

Extract an archive to a directory:

```bash
# Extract to current directory
python -m dnzip extract archive.zip

# Extract to specific directory
python -m dnzip extract archive.zip -d output_dir

# Extract without progress output
python -m dnzip extract archive.zip -d output_dir --quiet
```

**Options:**
- `-d, --directory DIR`: Output directory (default: current directory)
- `--quiet`: Suppress progress output

**Features:**
- Preserves directory structure
- Safe extraction (prevents path traversal)
- Progress indicators (unless `--quiet`)

### Create Archive

Create a new archive:

```bash
# Create from directory
python -m dnzip create archive.zip data_folder

# Create from multiple paths
python -m dnzip create archive.zip file1.txt dir2 another/file3.bin

# Use STORED (no compression)
python -m dnzip create archive.zip data_folder -c stored

# Use BZIP2 compression
python -m dnzip create archive.zip data_folder -c bzip2

# Use BZIP2 with compression level
python -m dnzip create archive.zip data_folder -c bzip2 --compression-level 9

# Use LZMA compression
python -m dnzip create archive.zip data_folder -c lzma

# Use LZMA with compression level
python -m dnzip create archive.zip data_folder -c lzma --compression-level 9

# Suppress progress output
python -m dnzip create archive.zip data_folder --quiet
```

**Options:**
- `-c, --compression METHOD`: Compression method (`stored`, `deflate`, `bzip2`, `lzma`)
- `--compression-level LEVEL`: Compression level (0-9 for DEFLATE/LZMA, 1-9 for BZIP2)
- `--quiet`: Suppress progress output

**Default:** DEFLATE compression, level 6

### Test Archive Integrity

Test archive integrity without extracting:

```bash
# Test with CRC32 verification
python -m dnzip test archive.zip

# Skip CRC32 verification (faster)
python -m dnzip test archive.zip --skip-crc

# Verify command (alias for test)
python -m dnzip verify archive.zip
```

**Options:**
- `--skip-crc`: Skip CRC32 verification

### GZIP Operations

#### Compress to GZIP

```bash
# Compress file
python -m dnzip gzip-compress file.txt

# Custom output filename
python -m dnzip gzip-compress file.txt -o custom.gz

# With original filename and comment
python -m dnzip gzip-compress file.txt --filename original.txt --comment "Test file"

# With compression level
python -m dnzip gzip-compress file.txt --compression-level 9
```

**Options:**
- `-o, --output FILE`: Output filename
- `--filename NAME`: Original filename in header
- `--comment TEXT`: File comment
- `--compression-level LEVEL`: Compression level (0-9, default: 6)

#### Decompress GZIP

```bash
# Decompress file
python -m dnzip gzip-decompress file.txt.gz

# Custom output filename
python -m dnzip gzip-decompress file.txt.gz -o output.txt

# Skip CRC32 verification
python -m dnzip gzip-decompress file.txt.gz --skip-crc
```

**Options:**
- `-o, --output FILE`: Output filename
- `--skip-crc`: Skip CRC32 verification

### BZIP2 Operations

#### Compress to BZIP2

```bash
# Compress file
python -m dnzip bzip2-compress file.txt

# Custom output filename
python -m dnzip bzip2-compress file.txt -o custom.bz2

# With compression level
python -m dnzip bzip2-compress file.txt --compression-level 5
```

**Options:**
- `-o, --output FILE`: Output filename
- `--compression-level LEVEL`: Compression level (1-9, default: 9)

#### Decompress BZIP2

```bash
# Decompress file
python -m dnzip bzip2-decompress file.txt.bz2

# Custom output filename
python -m dnzip bzip2-decompress file.txt.bz2 -o output.txt
```

**Options:**
- `-o, --output FILE`: Output filename

### XZ Operations

#### Compress to XZ

```bash
# Compress file
python -m dnzip xz-compress file.txt

# Custom output filename
python -m dnzip xz-compress file.txt -o custom.xz

# With compression level
python -m dnzip xz-compress file.txt --compression-level 9
```

**Options:**
- `-o, --output FILE`: Output filename
- `--compression-level LEVEL`: Compression level (0-9, default: 6)

#### Decompress XZ

```bash
# Decompress file
python -m dnzip xz-decompress file.txt.xz

# Custom output filename
python -m dnzip xz-decompress file.txt.xz -o output.txt
```

**Options:**
- `-o, --output FILE`: Output filename

### TAR Operations

#### Create TAR Archive

```bash
python -m dnzip tar-create archive.tar file1.txt file2.txt directory/
```

#### List TAR Archive

```bash
python -m dnzip tar-list archive.tar
```

#### Extract TAR Archive

```bash
python -m dnzip tar-extract archive.tar -d output_dir
```

**Options:**
- `-d, --directory DIR`: Output directory

### RAR Operations (Read-Only)

#### List RAR Archive

```bash
python -m dnzip rar-list archive.rar
```

#### Extract RAR Archive

```bash
# Extract STORED entries only
python -m dnzip rar-extract archive.rar -d output_dir
```

**Options:**
- `-d, --directory DIR`: Output directory

**Note:** Only STORED (uncompressed) entries can be extracted. Compressed entries will raise errors.

### 7Z Operations (Framework Only)

```bash
# List 7Z archive (framework only)
python -m dnzip 7z-list archive.7z

# Extract 7Z archive (framework only)
python -m dnzip 7z-extract archive.7z -d output_dir

# Create 7Z archive (framework only)
python -m dnzip 7z-create archive.7z file1.txt file2.txt
```

**Note:** 7Z format support is currently framework-only. Full implementation pending.

## Progress Indicators

DNZip displays progress indicators for long-running operations (create, extract):

```
Processing: file.txt [████████████████████] 100% (1024/1024 bytes)
Overall: 5/10 files [████████░░░░░░░░░░░░] 50%
```

**Suppress progress:**
- Use `--quiet` flag
- Progress is automatically suppressed in non-interactive environments

## Exit Codes

- `0`: Success
- `1`: Error (invalid command, file not found, etc.)
- `2`: Archive format error
- `3`: Unsupported feature
- `4`: CRC32 error

## Examples

### Backup Directory

```bash
# Create compressed backup
python -m dnzip create backup-$(date +%Y%m%d).zip /path/to/important/data -c lzma --compression-level 9
```

### Extract Specific Files

```bash
# Extract and filter manually
python -m dnzip extract archive.zip -d temp
find temp -name "*.py" -exec cp {} ./extracted/ \;
```

### Batch Processing

```bash
# Process multiple archives
for archive in *.zip; do
    python -m dnzip test "$archive" || echo "Failed: $archive"
done
```

### Compress Log Files

```bash
# Compress log files with maximum compression
for log in *.log; do
    python -m dnzip gzip-compress "$log" --compression-level 9
done
```

## Error Messages

DNZip provides clear error messages:

- **File not found**: `Error: Archive not found: archive.zip`
- **Format error**: `Error: Invalid ZIP format: ...`
- **Unsupported feature**: `Error: Unsupported feature: encryption`
- **CRC error**: `Error: CRC32 mismatch in entry: file.txt`

## Tips

1. **Use `--quiet` for scripts**: Suppress progress in automated scripts
2. **Test before extract**: Use `test` command to verify archive integrity
3. **Choose compression wisely**: 
   - DEFLATE: Fast, good for general use
   - BZIP2: Better compression for text files
   - LZMA: Best compression, slower
4. **Progress indicators**: Helpful for large archives, can be disabled with `--quiet`

## See Also

- [API Reference](API-Reference.md) - Python API documentation
- [Examples](Examples.md) - Code examples
- [Troubleshooting](Troubleshooting.md) - Common issues
