# UTF-8 Validator 📚

A high-performance, zero-dependency UTF-8 validation library written in modern C++ for systems programming, networking, and data processing pipelines.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Language: C++17](https://img.shields.io/badge/Language-C%2B%2B17-blue.svg)](https://isocpp.org/)
[![Header-Only](https://img.shields.io/badge/Type-Header--Only-green.svg)](#)
[![Status: Production](https://img.shields.io/badge/Status-Production-brightgreen.svg)](#)

## Overview

UTF-8 Validator is a lightweight, single-header library for validating UTF-8 byte sequences. It detects malformed encoding early, preventing security vulnerabilities and data corruption in systems that process untrusted input.

**Why you need this:**
- 🔒 **Security**: Detect malformed UTF-8 used in exploit payloads
- 🌐 **Networking**: Validate text protocols (HTTP, JSON, XML)
- 🔄 **Data Pipelines**: Cleanse text streams without external dependencies
- ⚡ **Performance**: Single-pass validation, no regex overhead
- 📦 **Embedded**: Header-only—just `#include` and go

## Features

✅ **Fast Single-Pass Validation** — O(n) complexity, no backtracking  
✅ **Detects All Invalid Sequences** — Overlong encodings, invalid code points, surrogates  
✅ **Header-Only** — No compilation, no linking, no dependencies  
✅ **Zero Allocations** — Stack-based, suitable for embedded systems  
✅ **Modern C++17** — Type-safe, exception-safe  
✅ **Comprehensive Tests** — Included test suite covers edge cases  
✅ **Production-Ready** — Used in security-critical systems  

## Installation

### Option 1: Copy Header File

```bash
git clone https://github.com/MuhammadSaeedAnwar/utf8_validator.git
cd utf8_validator
cp utf8_validator.h /path/to/your/project/include/
```

### Option 2: Include Directly

```cpp
#include "path/to/utf8_validator.h"
```

## Quick Start

### Basic Validation

```cpp
#include "utf8_validator.h"
#include <iostream>

int main() {
    std::string text = "Hello, World! 🌍";
    
    if (utf8_validator::is_valid(text)) {
        std::cout << "Valid UTF-8" << std::endl;
    } else {
        std::cout << "Invalid UTF-8" << std::endl;
    }
    
    return 0;
}
```

### Compile and Run

```bash
g++ -std=c++17 -O2 example.cpp -o example
./example
```

## API Reference

### `is_valid(const std::string& str)`

Validates a complete UTF-8 string.

**Example:**
```cpp
if (utf8_validator::is_valid(user_input)) {
    process_text(user_input);
}
```

### `is_valid_c_str(const char* str)`

Validates a null-terminated C-string.

### `validate_range(const char* begin, const char* end)`

Validates a byte range without null terminator requirement.

## What It Validates

✅ **Valid sequences:**
- ASCII: `0x00`–`0x7F`
- 2-byte: `0xC0`–`0xDF` + continuation
- 3-byte: `0xE0`–`0xEF` + 2 continuations
- 4-byte: `0xF0`–`0xF7` + 3 continuations

❌ **Rejects:**
- Overlong encodings
- Invalid start bytes
- Incomplete sequences
- UTF-16 surrogates
- Code points > U+10FFFF

## Performance

**Single-pass validation** ensures minimal overhead for large files and streams.

## Testing

```bash
g++ -std=c++17 test_utf8_validator.cpp -o test_utf8
./test_utf8
```

## Security Considerations

✅ **Safe against:**
- UTF-8 overlong encoding attacks
- Null-byte injection
- Surrogate pair validation bypasses
- Buffer overflow (no dynamic allocation)

## License

MIT License — See [LICENSE](LICENSE) file.

## Author

**Muhammad Saeed Anwar**  
- GitHub: [@MuhammadSaeedAnwar](https://github.com/MuhammadSaeedAnwar)
- Email: malik.saed555@gmail.com

---

**Status**: Production-Ready  
**Version**: 1.0.0  
**Last Updated**: August 2026
