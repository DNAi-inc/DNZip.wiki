# Performance Guide

Performance tuning and optimization guide for DNZip.

## Compression Performance

### Choosing Compression Methods

#### DEFLATE (Default)

**Best for**: General-purpose compression, balanced speed/size

**Performance:**
- Compression: Fast
- Decompression: Fast
- Compression ratio: Good
- CPU usage: Moderate

**Use when:**
- You need a good balance of speed and compression
- Processing many files
- Real-time applications

```python
with ZipWriter("archive.zip") as z:
    z.add_bytes("file.txt", data, compression="deflate", compression_level=6)
```

#### BZIP2

**Best for**: Text files, log files, source code

**Performance:**
- Compression: Slow
- Decompression: Moderate
- Compression ratio: Better than DEFLATE for text
- CPU usage: High

**Use when:**
- File size is more important than speed
- Compressing text files
- Batch processing (not real-time)

```python
with ZipWriter("archive.zip") as z:
    z.add_bytes("file.txt", data, compression="bzip2", compression_level=9)
```

#### LZMA

**Best for**: Maximum compression, archival storage

**Performance:**
- Compression: Very slow
- Decompression: Moderate
- Compression ratio: Best
- CPU usage: Very high

**Use when:**
- Storage space is critical
- Compression time is acceptable
- Archival storage

```python
with ZipWriter("archive.zip") as z:
    z.add_bytes("file.txt", data, compression="lzma", compression_level=6)
```

### Compression Level Guidelines

#### DEFLATE / LZMA (0-9)

| Level | Speed | Size | Use Case |
|-------|-------|------|----------|
| 0-1 | Fastest | Largest | Real-time, interactive |
| 6 | Balanced | Good | **Default, recommended** |
| 9 | Slowest | Smallest | Archival, maximum compression |

#### BZIP2 (1-9)

| Level | Speed | Size | Use Case |
|-------|-------|------|----------|
| 1 | Fastest | Largest | Quick compression |
| 5 | Balanced | Good | Balanced use |
| 9 | Slowest | Smallest | **Default, maximum compression** |

### Performance vs. Size Trade-offs

```python
# Fast compression (for interactive applications)
with ZipWriter("fast.zip") as z:
    z.add_bytes("file.txt", data, compression_level=1)

# Balanced (default, recommended)
with ZipWriter("balanced.zip") as z:
    z.add_bytes("file.txt", data, compression_level=6)

# Maximum compression (for archival)
with ZipWriter("archive.zip") as z:
    z.add_bytes("file.txt", data, compression_level=9)
```

## Multi-threaded Compression

### Using Multiple Threads

For archives with many files, use multi-threaded compression:

```python
import os
from dnzip import ZipWriter

# Use number of CPU cores
num_threads = os.cpu_count() or 4

with ZipWriter("archive.zip", threads=num_threads) as z:
    for file_path in many_files:
        z.add_file(file_path, file_path)
```

### Guidelines

- **2-4 threads**: Good for most cases
- **More threads**: Helpful with many small files
- **Single large file**: Won't benefit from multi-threading
- **Update mode**: Multi-threading automatically disabled

## Memory Optimization

### Memory-Mapped I/O

For large archives (>100MB), enable memory-mapped I/O:

```python
from dnzip import ZipReader

# Default: memory-mapped I/O enabled for files >100MB
with ZipReader("large.zip", use_mmap=True, mmap_threshold=100*1024*1024) as z:
    for entry in z.iter_files():
        data = z.open(entry.name).read()
```

**Benefits:**
- Maps file contents to virtual memory
- Reduces memory usage for large archives
- Automatic fallback if mmap unavailable

### Streaming Decompression

For large compressed files, use streaming:

```python
from dnzip import ZipReader

# Custom buffer size for large files
with ZipReader("archive.zip", buffer_size=1024*1024) as z:  # 1MB buffer
    with z.open("large_file.txt") as f:
        # Process in chunks to reduce memory usage
        while True:
            chunk = f.read(1024*1024)  # 1MB chunks
            if not chunk:
                break
            process_chunk(chunk)
```

### Buffer Size Recommendations

| File Size | Buffer Size | Notes |
|-----------|-------------|-------|
| <1MB | 64KB (default) | Fine for small files |
| 1-100MB | 256KB | Good balance |
| >100MB | 1MB | Better for large files |

## Reading Performance

### Use Iterators Instead of Lists

**Efficient (lazy evaluation):**
```python
with ZipReader("archive.zip") as z:
    for entry in z.iter_entries():
        process(entry)
```

**Less efficient (loads all into memory):**
```python
with ZipReader("archive.zip") as z:
    entries = z.list()  # Creates list of all names
    for name in entries:
        process(name)
```

### Batch Processing

Process multiple entries efficiently:

```python
from dnzip import ZipReader

with ZipReader("archive.zip") as z:
    # Process files in batches
    batch = []
    for entry in z.iter_files():
        batch.append(entry)
        if len(batch) >= 100:
            process_batch(batch)
            batch = []
    if batch:
        process_batch(batch)
```

## Writing Performance

### Pre-allocate Archive Size (if known)

For very large archives, consider split archives:

```python
from dnzip import ZipWriter

# Create split archive (64MB parts)
with ZipWriter("archive.zip", split_size=64*1024*1024) as z:
    for file_path in many_files:
        z.add_file(file_path, file_path)
```

### Avoid Repeated Small Writes

**Efficient: Batch small files**
```python
with ZipWriter("archive.zip") as z:
    for small_file in small_files:
        with open(small_file, "rb") as f:
            z.add_stream(small_file, f)
```

**Less efficient: Reading all into memory first**
```python
with ZipWriter("archive.zip") as z:
    for small_file in small_files:
        data = open(small_file, "rb").read()
        z.add_bytes(small_file, data)
```

## Benchmarking

### Test Performance

```python
import time
from dnzip import ZipWriter, ZipReader

# Benchmark compression
data = b"test data" * 1000000  # 1MB of test data

start = time.time()
with ZipWriter("test.zip") as z:
    z.add_bytes("test.txt", data, compression="deflate", compression_level=6)
compress_time = time.time() - start

# Benchmark decompression
start = time.time()
with ZipReader("test.zip") as z:
    decompressed = z.open("test.txt").read()
decompress_time = time.time() - start

print(f"Compression: {compress_time:.2f}s")
print(f"Decompression: {decompress_time:.2f}s")
```

### Compare Compression Methods

```python
from dnzip import ZipWriter
import time

data = b"Highly compressible text data" * 100000

methods = ["stored", "deflate", "bzip2", "lzma"]
results = {}

for method in methods:
    start = time.time()
    with ZipWriter(f"test_{method}.zip") as z:
        z.add_bytes("test.txt", data, compression=method)
    elapsed = time.time() - start
    
    import os
    size = os.path.getsize(f"test_{method}.zip")
    results[method] = {"time": elapsed, "size": size}

for method, result in results.items():
    print(f"{method}: {result['time']:.2f}s, {result['size']:,} bytes")
```

## Performance Tips

### 1. Choose Appropriate Compression

- **DEFLATE**: Best for general use
- **BZIP2**: Better for text files
- **LZMA**: Best compression, slowest

### 2. Use Appropriate Compression Levels

- **Level 1**: Fast compression
- **Level 6**: Balanced (default)
- **Level 9**: Maximum compression

### 3. Use Multi-threading for Many Files

```python
with ZipWriter("archive.zip", threads=4) as z:
    # Files compressed in parallel
    pass
```

### 4. Use Memory-Mapped I/O for Large Archives

```python
with ZipReader("large.zip", use_mmap=True) as z:
    # Reduced memory usage
    pass
```

### 5. Stream Large Files

```python
with StreamingZipWriter("archive.zip") as z:
    with open("large.bin", "rb") as src:
        z.add_stream("large.bin", src)
```

### 6. Process in Chunks

```python
# Process large files in chunks
chunk_size = 1024 * 1024  # 1MB
while True:
    chunk = file.read(chunk_size)
    if not chunk:
        break
    process(chunk)
```

### 7. Use Iterators

```python
# Efficient: iterator
for entry in zip_reader.iter_entries():
    process(entry)

# Less efficient: list
entries = zip_reader.list()
for name in entries:
    process(name)
```

## Performance Monitoring

### Track Operation Times

```python
import time
from dnzip import ZipWriter

start = time.time()
with ZipWriter("archive.zip") as z:
    # Archive operations
    pass
elapsed = time.time() - start
print(f"Operation took {elapsed:.2f} seconds")
```

### Monitor Memory Usage

```python
import psutil
import os

process = psutil.Process(os.getpid())
memory_before = process.memory_info().rss / 1024 / 1024  # MB

# Archive operations
with ZipReader("large.zip") as z:
    # Process archive
    pass

memory_after = process.memory_info().rss / 1024 / 1024  # MB
print(f"Memory used: {memory_after - memory_before:.2f} MB")
```

## Common Performance Issues

### Issue: Slow Compression

**Solutions:**
- Use lower compression level (1-3)
- Use DEFLATE instead of LZMA
- Use multi-threading for many files

### Issue: High Memory Usage

**Solutions:**
- Enable memory-mapped I/O
- Use streaming for large files
- Process in chunks
- Use iterators instead of lists

### Issue: Slow Decompression

**Solutions:**
- Use DEFLATE instead of BZIP2/LZMA
- Use streaming decompression
- Process in chunks
- Use appropriate buffer sizes

## See Also

- [Examples](Examples.md) - Performance-related examples
- [Troubleshooting](Troubleshooting.md) - Performance troubleshooting
- [API Reference](API-Reference.md) - Performance-related API options
