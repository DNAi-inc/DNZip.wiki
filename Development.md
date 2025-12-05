# Development Guide

Guide for contributing to and developing DNZip.

## Development Setup

### Prerequisites

- Python 3.8 or higher
- Git
- (Optional) pytest for running tests
- (Optional) Sphinx for building documentation

### Clone Repository

```bash
git clone https://github.com/DNAi-inc/DNZip.git
cd DNZip
```

### Install in Development Mode

```bash
# Install with test dependencies
pip install -e ".[test]"

# Or install with all dependencies
pip install -e ".[test,docs]"
```

### Verify Setup

```bash
# Run tests
python -m pytest tests/ -v

# Or use the test runner
python run_tests.py
```

## Project Structure

```
DNZip/
├── dnzip/                 # Main package
│   ├── __init__.py       # Public API exports
│   ├── __main__.py       # CLI entrypoint
│   ├── reader.py         # ZipReader implementation
│   ├── writer.py         # ZipWriter implementation
│   ├── stream.py         # StreamingZipWriter
│   ├── structures.py     # ZIP structure definitions
│   ├── constants.py      # Format constants
│   ├── utils.py          # Utility functions
│   ├── errors.py         # Exception classes
│   ├── debug.py          # Debug utilities
│   └── ...               # Format-specific modules
├── tests/                # Test suite
│   ├── test_reader.py
│   ├── test_writer.py
│   └── ...
├── docs/                 # Sphinx documentation
│   ├── api/
│   └── ...
├── wiki/                 # Wiki documentation
├── README.md             # Main README
├── CHANGES.md            # Changelog
├── pyproject.toml        # Project configuration
└── LICENSE               # Apache 2.0 license
```

## Development Workflow

### 1. Create Feature Branch

```bash
git checkout -b feature/your-feature-name
```

### 2. Make Changes

- Write code following project style
- Add tests for new features
- Update documentation
- Update CHANGES.md

### 3. Run Tests

```bash
# Run all tests
python -m pytest tests/ -v

# Run specific test file
python -m pytest tests/test_reader.py -v

# Run with coverage
python -m pytest tests/ --cov=dnzip --cov-report=html
```

### 4. Check Code Quality

```bash
# Format code (if using black)
black dnzip/ tests/

# Type checking (if using mypy)
mypy dnzip/

# Linting (if using flake8/pylint)
flake8 dnzip/ tests/
```

### 5. Commit Changes

```bash
git add .
git commit -m "Add feature: description"
```

Follow commit message conventions:
- Use present tense ("Add feature" not "Added feature")
- Be descriptive
- Reference issues if applicable

### 6. Update CHANGES.md

Add entry to CHANGES.md:

```markdown
## Development Build 0.1.3-dev.XXX

**Date**: YYYY-MM-DD

### Added
- Feature description

### Fixed
- Bug fix description

### Changed
- Change description
```

### 7. Push and Create Pull Request

```bash
git push origin feature/your-feature-name
```

Create pull request on GitHub.

## Coding Standards

### Python Style

- Follow PEP 8
- Use type hints where appropriate
- Maximum line length: 100 characters (as configured)
- Use descriptive variable names
- Add docstrings to all public functions/classes

### Code Organization

- One class per file (when possible)
- Group related functions
- Use modules for format-specific code
- Keep functions focused and small

### Documentation

- Add docstrings to all public APIs
- Use Google-style docstrings
- Update README.md for user-facing changes
- Update wiki for significant features

### Testing

- Write tests for all new features
- Aim for high test coverage
- Use property-based testing (Hypothesis) where appropriate
- Test edge cases and error conditions

## Test Suite

### Running Tests

```bash
# Run all tests
python -m pytest tests/ -v

# Run specific test
python -m pytest tests/test_reader.py::test_read_zip -v

# Run with coverage
python -m pytest tests/ --cov=dnzip --cov-report=html

# Run with timeout (for long-running tests)
python -m pytest tests/ -v --timeout=300
```

### Test Organization

Tests are organized by module:
- `test_reader.py` - ZipReader tests
- `test_writer.py` - ZipWriter tests
- `test_stream.py` - StreamingZipWriter tests
- `test_structures.py` - Structure parsing tests
- `test_gzip.py` - GZIP format tests
- `test_bzip2.py` - BZIP2 format tests
- `test_xz.py` - XZ format tests
- `test_tar.py` - TAR format tests
- `test_rar.py` - RAR format tests
- `test_utils.py` - Utility function tests
- `test_errors.py` - Error handling tests
- `test_integration.py` - Integration tests

### Writing Tests

```python
import pytest
from dnzip import ZipReader, ZipWriter
from dnzip.errors import ZipError

def test_read_zip():
    """Test reading a ZIP archive."""
    with ZipReader("test.zip") as z:
        assert "file.txt" in z.list()
        data = z.open("file.txt").read()
        assert data == b"Hello, World!"

def test_write_zip():
    """Test writing a ZIP archive."""
    with ZipWriter("output.zip") as z:
        z.add_bytes("test.txt", b"Test data")
    
    # Verify
    with ZipReader("output.zip") as z:
        assert "test.txt" in z.list()

def test_error_handling():
    """Test error handling."""
    with pytest.raises(ZipError):
        with ZipReader("nonexistent.zip") as z:
            pass
```

## Building Documentation

### Sphinx Documentation

```bash
# Install docs dependencies
pip install -e ".[docs]"

# Build documentation
cd docs
make html

# View documentation
open _build/html/index.html
```

### Wiki Documentation

Wiki files are in `wiki/` directory:
- Markdown format
- Update as needed for new features
- Keep structure consistent

## Version Management

### Version Numbering

- **Major.Minor.Patch** for releases (e.g., 0.1.2)
- **Major.Minor.Patch-dev.Build** for development (e.g., 0.1.3-dev.508)

### Updating Version

Update version in:
1. `pyproject.toml` - `version = "X.Y.Z"`
2. `dnzip/__init__.py` - `__version__ = "X.Y.Z"`
3. `CHANGES.md` - Add new entry

## Release Process

### Pre-Release Checklist

1. ✅ All tests passing
2. ✅ Documentation updated
3. ✅ CHANGES.md updated
4. ✅ Version numbers updated
5. ✅ No TODO/FIXME comments in critical code
6. ✅ Code reviewed

### Creating Release

1. Update version numbers
2. Update CHANGES.md with release notes
3. Create git tag: `git tag v0.1.2`
4. Push tag: `git push origin v0.1.2`
5. Create GitHub release
6. Build and upload to PyPI (if applicable)

## Contributing Guidelines

### What to Contribute

- Bug fixes
- New features
- Documentation improvements
- Test coverage improvements
- Performance optimizations
- Format support enhancements

### How to Contribute

1. Fork the repository
2. Create feature branch
3. Make changes
4. Add tests
5. Update documentation
6. Submit pull request

### Pull Request Requirements

- All tests must pass
- Code must follow style guidelines
- Documentation must be updated
- CHANGES.md must be updated
- PR description should explain changes

## Debugging

### Using Debug Utilities

```python
from dnzip.debug import dump_zip_structure, verify_zip_structure

# Print ZIP structure
dump_zip_structure("archive.zip")

# Verify structure
verify_zip_structure("archive.zip")
```

### Enabling Debug Logging

```python
import logging

logging.basicConfig(level=logging.DEBUG)
# DNZip will output debug information
```

## Performance Testing

### Benchmarking

```python
from dnzip.benchmark import BenchmarkRunner

runner = BenchmarkRunner()
results = runner.run_benchmark("archive.zip")
print(results)
```

### Profiling

```python
import cProfile

cProfile.run('''
from dnzip import ZipReader
with ZipReader("large.zip") as z:
    for entry in z.iter_entries():
        data = z.open(entry.name).read()
''')
```

## Future Development

### Planned Features

See [TODO.md](../TODO.md) and [GENERAL_TODO.md](../GENERAL_TODO.md) for planned features:

- Full 7Z format support
- PPMd compression implementation
- ZIP encryption support
- Split archive support
- Additional format support

### Contributing to Future Features

1. Check TODO files for planned features
2. Discuss implementation approach in issues
3. Create feature branch
4. Implement with tests
5. Submit pull request

## Resources

### Documentation

- [API Reference](API-Reference.md)
- [Architecture](Architecture.md)
- [Specifications](Specifications.md)
- [Format Support](Format-Support.md)

### External Resources

- [ZIP File Format Specification](https://pkware.cachefly.net/webdocs/casestudies/APPNOTE.TXT)
- [RFC 1952 - GZIP](https://tools.ietf.org/html/rfc1952)
- [Python Documentation](https://docs.python.org/3/)

## Contact

- GitHub Issues: [https://github.com/DNAi-inc/DNZip/issues](https://github.com/DNAi-inc/DNZip/issues)
- Repository: [https://github.com/DNAi-inc/DNZip](https://github.com/DNAi-inc/DNZip)

## License

DNZip is licensed under the Apache License 2.0. See [LICENSE](../LICENSE) for details.

---

**Happy Coding!** 🚀
