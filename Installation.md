# Installation Guide

This guide covers all methods for installing DNZip.

## Requirements

- **Python**: 3.8 or higher
- **Dependencies**: None (pure Python, uses only standard library)

## Installation Methods

### From PyPI (Recommended)

The easiest way to install DNZip is using pip:

```bash
pip install dnzip
```

### From Source

To install from the source repository:

```bash
# Clone the repository
git clone https://github.com/DNAi-inc/DNZip.git
cd DNZip

# Install in development mode
pip install -e .
```

### Development Installation

For development work, install with test dependencies:

```bash
git clone https://github.com/DNAi-inc/DNZip.git
cd DNZip
pip install -e ".[test]"
```

## Verification

After installation, verify that DNZip is correctly installed:

```bash
# Check version
python -m dnzip --version

# Or in Python
python -c "import dnzip; print(dnzip.__version__)"
```

## Import Name

**Important**: The import name is always `dnzip`, regardless of how you install it:

```python
from dnzip import ZipReader, ZipWriter
```

## Optional Dependencies

### Testing

For running tests:

```bash
pip install -e ".[test]"
```

This installs:
- `hypothesis>=6.0.0` - For property-based testing

### Documentation

For building documentation:

```bash
pip install -e ".[docs]"
```

This installs:
- `sphinx>=5.0.0` - Documentation generator
- `sphinx-rtd-theme>=1.0.0` - Read the Docs theme

## Platform Support

DNZip is pure Python and works on all platforms that support Python 3.8+:

- ✅ **Linux** - All distributions
- ✅ **macOS** - All versions
- ✅ **Windows** - Windows 7 and later
- ✅ **Other Unix-like systems** - FreeBSD, OpenBSD, etc.

## Troubleshooting

### Import Errors

If you encounter import errors:

1. Verify Python version:
   ```bash
   python --version  # Should be 3.8 or higher
   ```

2. Check installation:
   ```bash
   pip show dnzip
   ```

3. Reinstall if needed:
   ```bash
   pip uninstall dnzip
   pip install dnzip
   ```

### Permission Errors

If you get permission errors during installation:

**Option 1**: Use user installation (recommended)
```bash
pip install --user dnzip
```

**Option 2**: Use virtual environment (best practice)
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install dnzip
```

### Virtual Environment Setup

For isolated installations, use a virtual environment:

```bash
# Create virtual environment
python -m venv dnzip-env

# Activate (Linux/macOS)
source dnzip-env/bin/activate

# Activate (Windows)
dnzip-env\Scripts\activate

# Install DNZip
pip install dnzip
```

## Building from Source

To build distribution packages from source:

```bash
# Install build tools
pip install build wheel

# Build source and wheel distributions
python -m build
```

This creates:
- `dist/dnzip-*.tar.gz` - Source distribution
- `dist/dnzip-*.whl` - Wheel distribution

## Next Steps

After installation:

1. Read the [Quick Start Guide](../README.md#quick-start-python-api)
2. Check out [Examples](Examples.md)
3. Review the [API Reference](API-Reference.md)
4. Explore [CLI Usage](CLI-Usage.md)
