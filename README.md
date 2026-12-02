# Minimal C++ Project Template

A minimal template for C++ projects built with CMake.

## Requirements

- [CMake](https://cmake.org/) 3.28 or newer.

## Building

### Debug Build

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build --config Debug
```

### Release Build

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
```
