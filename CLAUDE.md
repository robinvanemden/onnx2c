# CLAUDE.md - onnx2c Development Guide

## Project Overview

onnx2c is an ONNX-to-C compiler that converts ONNX neural network models into standalone C source code. The generated code targets microcontrollers and embedded systems — no dynamic memory allocation, no printf, no external dependencies at runtime. Currently supports 81 of 166 ONNX operators.

## Build Instructions

```bash
# Prerequisites: libprotobuf-dev, cmake >= 3.13, C++11 compiler
# Initialize submodules first (onnx, aixlog, args)
git submodule update --init --recursive

# Build
mkdir build && cd build
cmake ..
make
```

The build produces the `onnx2c` executable which reads an ONNX file and writes C code to stdout:
```bash
./onnx2c [options] input.onnx > output.c
```

Options: `-q`/`--quantize` (int8 quantization), `-a`/`--avr` (AVR flash target), `-l`/`--logging <0-4>` (verbosity).

## Running Tests

```bash
cd build
make test          # CTest functional correctness suite (all tests must pass)
make perftest_run  # Performance benchmarks (compare between revisions only)
```

Tests compare generated C code output against ONNX reference values with epsilon tolerance (default 0.00002).

## Repository Structure

```
src/
  main.cc              # Entry point
  graph.cc/h           # Core: ONNX graph processing, node factory (findNode())
  graph_print.cc       # C code generation output
  tensor.cc/h          # Tensor data structures, ONNX parsing, C printing
  node.cc/h            # Base Node class, type constraints, broadcasting
  util.cc/h            # Attribute parsing helpers, C name sanitization
  options.cc/h         # CLI argument parsing
  error.h              # ERROR() macro (log + assert + exit)
  nodes/               # Operator implementations (35+ files)
    TEMPLATE           # Starting point for new operators
    elementwise.h      # Unary ops (Abs, Acos, Ceil, etc.)
    elementwise_2.h    # Binary ops (Add, Mul, Sub, etc.)
    elementwise_variadic.h  # Multi-input ops (Max, Min, Sum, Mean)
    conv.h, lstm.h, ...     # Complex operators
test/
  CMakeLists.txt       # Test definitions (~660 lines)
  onnx_backend_tests_generator.cc  # Test harness generator
  local_ops/           # Custom test cases
  mnist/, tfl_helloworld/, onnx_model_zoo/  # End-to-end model tests
examples/
  atmega_mnist/        # Arduino UNO MNIST classifier
  tfl_hello/           # TensorFlow Lite sine model
```

## Architecture

- **Namespace**: All compiler code lives in `namespace toC`
- **Static library**: `onnx2c_lib` (all src/ files except main.cc), linked into both the `onnx2c` executable and the `testgen` test utility
- **Pipeline**: Parse ONNX protobuf → build graph of Nodes → resolve tensor shapes → print C code
- **Node factory**: `Graph::findNode()` in `src/graph.cc` maps ONNX op names to C++ Node subclasses

## Adding a New ONNX Operator

1. Create `src/nodes/myop.h` using `src/nodes/TEMPLATE` as starting point
2. Add a case to the switch in `Graph::findNode()` in `src/graph.cc`
3. Add ONNX backend tests in `test/CMakeLists.txt`

Each operator implements these virtual methods from `Node`:
- `parseAttributes()` — parse ONNX attributes
- `resolveOutput()` — assign inputs, compute output shapes, allocate output tensors
- `print_parameters()` — emit C function parameters
- `print()` — emit the C function body

## Coding Conventions

- **Indentation**: tabs for indentation, spaces for alignment
- **Standard**: C++11
- **Compiler flags**: `-Wall -Werror` (all warnings are errors)
- **Class names**: PascalCase (`Relu`, `Conv`, `BatchNormalization`)
- **C output names**: snake_case, prefixed with `node_` (e.g., `node_relu`)
- **Files**: lowercase `.cc` (implementation), `.h` (headers); node files are header-only
- **Inputs**: `const Tensor*`; outputs: `Tensor*` allocated with `new` in `resolveOutput()`
- **Error handling**: `ERROR("message")` macro (logs via AixLog, asserts, exits)
- **Logging**: AixLog with `LOG(TRACE)`, `LOG(INFO)`, `LOG(WARNING)`, `LOG(ERROR)`, `LOG(FATAL)`
- **Virtual overrides**: mark with `override` keyword

## Key Patterns

- Node operator files in `src/nodes/` are **header-only** — they define classes inline
- The `elementwise.h` / `elementwise_2.h` / `elementwise_variadic.h` files use lambda-based templates to share logic across similar operators
- Generated C code uses `INDT_1`, `INDT_2`, etc. macros for indentation levels in output
- Tensor data types come from ONNX protobuf enums (`onnx::TensorProto_DataType_FLOAT`, etc.)
- Optional inputs/outputs are set to `NULL` in the constructor and checked before use

## Dependencies

- **Protocol Buffers** (libprotobuf) — ONNX model parsing
- **onnx/** — git submodule, provides `onnx.proto` definitions
- **aixlog/** — git submodule, header-only logging library
- **args/** — git submodule, header-only CLI argument parser
