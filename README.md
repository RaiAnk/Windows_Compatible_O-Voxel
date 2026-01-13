# Windows-Compatible CUDA Libraries CuMesh & O-Voxel

These are modified versions of **CuMesh** and **o-voxel** libraries with Windows/MSVC compatibility fixes. The original libraries only compile on Linux with GCC.

## Requirements

- Windows 10/11
- Python 3.11
- CUDA Toolkit 12.x
- PyTorch 2.6.0+ with CUDA support
- Visual Studio 2019/2022 with C++ build tools
- ninja (`pip install ninja`)

## Installation

### CuMesh
```bash
pip install ./CuMesh --no-build-isolation
```

### o-voxel
```bash
pip install ./o-voxel --no-build-isolation
```

---

## Changes Made for Windows Compatibility

### CuMesh

**File Modified:** `src/atlas.cu`

**Problem:** MSVC doesn't allow preprocessor directives (`#if`, `#else`, `#endif`) inside macro expansions. The original code had:
```cpp
CUDA_CHECK(cub::DeviceScan::ExclusiveSum(
    ...
    #if CUDART_VERSION >= 12090
        ::cuda::std::plus<int>()
    #else
        cub::Sum()
    #endif
));
```

**Fix:** Moved the conditional outside the macro call:
```cpp
// Added at top of file after includes:
#if CUDART_VERSION >= 12090
    #define CUMESH_SUM_OP ::cuda::std::plus<int>()
#else
    #define CUMESH_SUM_OP cub::Sum()
#endif

// Then use CUMESH_SUM_OP inside macro calls:
CUDA_CHECK(cub::DeviceScan::ExclusiveSum(..., CUMESH_SUM_OP));
```

---

### o-voxel

#### Fix 1: Invalid Literal Suffix 'd'

**File Modified:** `src/convert/flexible_dual_grid.cpp` (lines 307, 337)

**Problem:** The C++ `d` suffix for double literals is a GCC extension, not standard C++. MSVC rejects it.

**Original:**
```cpp
if (segment_length < 1e-6d) continue;
if (dir[axis] == 0.0d) {
```

**Fixed:**
```cpp
if (segment_length < 1e-6) continue;
if (dir[axis] == 0.0) {
```

---

#### Fix 2: Narrowing Conversion Errors

**Files Modified:**
- `src/io/filter_neighbor.cpp` (lines 80, 166)
- `src/io/filter_parent.cpp` (lines 83, 86, 154, 157)
- `src/io/svo.cpp` (lines 74, 136)

**Problem:** MSVC is strict about implicit narrowing conversions from `size_t` to `int64_t` when initializing `torch::Tensor` with brace-enclosed lists.

**Original:**
```cpp
torch::Tensor delta = torch::zeros({N, C}, torch::dtype(torch::kUInt8));
```

**Fixed:**
```cpp
torch::Tensor delta = torch::zeros({static_cast<int64_t>(N), static_cast<int64_t>(C)}, torch::dtype(torch::kUInt8));
```

---

## Tested Configuration

- Windows 11
- Python 3.11.0
- PyTorch 2.6.0+cu124
- CUDA Driver 12.8 / PyTorch CUDA 12.4
- NVIDIA GeForce RTX 4080 SUPER (12GB VRAM)
- Visual Studio 2022 Build Tools

## License

These libraries retain their original licenses. See individual LICENSE files in each directory.
