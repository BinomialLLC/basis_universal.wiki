This documentation is up to date as of Basis Universal v2.0.

See **Header:** [`basisu_wasm_api.h`](https://github.com/BinomialLLC/basis_universal/blob/master/encoder/basisu_wasm_api.h)

This header provides the C-style encoder/compressor API for Basis Universal. It supports
compressing RGBA32 or float RGBA images into `.basis` or `.ktx2` files using ETC1S, UASTC LDR/HDR,
XUASTC LDR, or ASTC LDR/HDR formats.

All common constants, types, and flags referenced below are defined in
[Pure C API - Common Definitions](https://github.com/BinomialLLC/basis_universal/wiki/Pure-C-API-%E2%80%94-Common-Definitions) page (or see [`basisu_wasm_api_common.h`](https://github.com/BinomialLLC/basis_universal/blob/master/encoder/basisu_wasm_api_common.h)).

---

## Initialization

### `bu_get_version`

```c
uint32_t bu_get_version();
```

Returns the Basis Universal library version number (decimal 200 for library version v2.00).

### `bu_enable_debug_printf`

```c
void bu_enable_debug_printf(uint32_t flag);
```

Enables or disables internal debug `printf` output globally.

| Parameter | Type       | Description                              |
|-----------|------------|------------------------------------------|
| `flag`    | `uint32_t` | Non-zero to enable, `0` to disable.      |

### `bu_init`

```c
void bu_init();
```

Initializes the Basis Universal encoder. **Must be called once before any other `bu_*` functions.**

---

## Memory Management

The encoder operates on linear memory. All image data and compression parameter
structures live in this address space. Use `bu_alloc` and `bu_free` to manage
buffers that you pass to the API.

### `bu_alloc`

```c
uint64_t bu_alloc(uint64_t size);
```

Allocates a block of memory.

| Parameter | Type       | Description                          |
|-----------|------------|--------------------------------------|
| `size`    | `uint64_t` | Number of bytes to allocate.         |

**Returns:** Offset (address) of the allocated block, or `0` on failure.

### `bu_free`

```c
void bu_free(uint64_t ofs);
```

Frees a block of memory previously allocated by `bu_alloc`.

| Parameter | Type       | Description                                  |
|-----------|------------|----------------------------------------------|
| `ofs`     | `uint64_t` | Offset returned by a prior `bu_alloc` call.  |

---

## Compression Parameters

Compression parameters are managed through an opaque handle (a `uint64_t` offset).
Create a parameter block, configure it with source images, then pass it to
`bu_compress_texture()`.

### `bu_new_comp_params`

```c
uint64_t bu_new_comp_params();
```

Allocates and returns a new compression parameter block with default settings.

**Returns:** Offset of the new parameter block, or `0` on failure.

### `bu_delete_comp_params`

```c
wasm_bool_t bu_delete_comp_params(uint64_t params_ofs);
```

Frees a compression parameter block.

| Parameter    | Type       | Description                                     |
|--------------|------------|-------------------------------------------------|
| `params_ofs` | `uint64_t` | Offset of the parameter block to free.          |

**Returns:** Non-zero on success, `0` on failure.

### `bu_comp_params_clear`

```c
wasm_bool_t bu_comp_params_clear(uint64_t params_ofs);
```

Resets a compression parameter block to its default state, allowing it to be reused
for a new compression without reallocating.

| Parameter    | Type       | Description                                     |
|--------------|------------|-------------------------------------------------|
| `params_ofs` | `uint64_t` | Offset of the parameter block to clear.         |

**Returns:** Non-zero on success, `0` on failure.

---

## Retrieving Compressed Output

After a successful call to `bu_compress_texture()`, the compressed data is stored
inside the parameter block. Use these functions to retrieve it.

### `bu_comp_params_get_comp_data_ofs`

```c
uint64_t bu_comp_params_get_comp_data_ofs(uint64_t params_ofs);
```

Returns the memory offset of the compressed output data.

| Parameter    | Type       | Description                                     |
|--------------|------------|-------------------------------------------------|
| `params_ofs` | `uint64_t` | Offset of the parameter block.                  |

**Returns:** Offset of the compressed `.basis` or `.ktx2` file data in memory.

### `bu_comp_params_get_comp_data_size`

```c
uint64_t bu_comp_params_get_comp_data_size(uint64_t params_ofs);
```

Returns the size in bytes of the compressed output data.

| Parameter    | Type       | Description                                     |
|--------------|------------|-------------------------------------------------|
| `params_ofs` | `uint64_t` | Offset of the parameter block.                  |

**Returns:** Size of the compressed data in bytes.

---

## Setting Source Images

Source images are set on the parameter block before compression. Each image is
identified by an `image_index` (starting at `0`). The pixel data must already be
allocated in linear memory via `bu_alloc`.

### `bu_comp_params_set_image_rgba32`

```c
wasm_bool_t bu_comp_params_set_image_rgba32(
    uint64_t params_ofs,
    uint32_t image_index,
    uint64_t img_data_ofs,
    uint32_t width, uint32_t height,
    uint32_t pitch_in_bytes);
```

Sets an 8-bit-per-channel RGBA source image (4 bytes per pixel).

| Parameter        | Type       | Description                                                      |
|------------------|------------|------------------------------------------------------------------|
| `params_ofs`     | `uint64_t` | Offset of the parameter block.                                   |
| `image_index`    | `uint32_t` | Zero-based index of the image to set.                            |
| `img_data_ofs`   | `uint64_t` | Offset of the pixel data in memory (allocated via `bu_alloc`).   |
| `width`          | `uint32_t` | Image width in pixels.                                           |
| `height`         | `uint32_t` | Image height in pixels.                                          |
| `pitch_in_bytes` | `uint32_t` | Row stride in bytes. Use `width * 4` for tightly packed rows.    |

**Returns:** Non-zero on success, `0` on failure.

### `bu_comp_params_set_image_float_rgba`

```c
wasm_bool_t bu_comp_params_set_image_float_rgba(
    uint64_t params_ofs,
    uint32_t image_index,
    uint64_t img_data_ofs,
    uint32_t width, uint32_t height,
    uint32_t pitch_in_bytes);
```

Sets a 32-bit-float-per-channel RGBA source image (16 bytes per pixel).
Use this for HDR content or when your pipeline works in floating point.

| Parameter        | Type       | Description                                                      |
|------------------|------------|------------------------------------------------------------------|
| `params_ofs`     | `uint64_t` | Offset of the parameter block.                                   |
| `image_index`    | `uint32_t` | Zero-based index of the image to set.                            |
| `img_data_ofs`   | `uint64_t` | Offset of the pixel data in memory (allocated via `bu_alloc`).   |
| `width`          | `uint32_t` | Image width in pixels.                                           |
| `height`         | `uint32_t` | Image height in pixels.                                          |
| `pitch_in_bytes` | `uint32_t` | Row stride in bytes. Use `width * 16` for tightly packed rows.   |

**Returns:** Non-zero on success, `0` on failure.

---

## Compression

### `bu_compress_texture`

```c
wasm_bool_t bu_compress_texture(
    uint64_t params_ofs,
    uint32_t desired_basis_tex_format,
    int      quality_level,
    int      effort_level,
    uint64_t flags_and_quality,
    float    low_level_uastc_rdo_or_dct_quality);
```

Compresses the source image(s) previously set on the parameter block.

| Parameter                             | Type       | Description                                                                                           |
|---------------------------------------|------------|-------------------------------------------------------------------------------------------------------|
| `params_ofs`                          | `uint64_t` | Offset of the parameter block (with source images already set).                                       |
| `desired_basis_tex_format`            | `uint32_t` | Target file format — one of the `BTF_*` constants (e.g. `BTF_ETC1S`, `BTF_UASTC_LDR_4X4`).           |
| `quality_level`                       | `int`      | Quality level, `BU_QUALITY_MIN` (0) to `BU_QUALITY_MAX` (100).                                       |
| `effort_level`                        | `int`      | Encoder effort, `BU_EFFORT_MIN` (0) to `BU_EFFORT_MAX` (10). See `BU_EFFORT_*` presets.              |
| `flags_and_quality`                   | `uint64_t` | Bitwise OR of `BU_COMP_FLAGS_*` constants. Controls output format, mipmaps, color space, etc.         |
| `low_level_uastc_rdo_or_dct_quality`  | `float`    | Low-level quality parameter for UASTC RDO or DCT-based encoding. Typically `0.0` for defaults.        |

**Returns:** Non-zero on success, `0` on failure.

After a successful return, retrieve the compressed data using
`bu_comp_params_get_comp_data_ofs()` and `bu_comp_params_get_comp_data_size()`.

---

## Typical Usage

```c
#include "basisu_wasm_api.h"

/* 1. Initialize */
bu_init();

/* 2. Allocate source image buffer and fill with RGBA32 pixel data */
uint32_t w = 512, h = 512;
uint64_t img_size = (uint64_t)w * h * 4;
uint64_t img_ofs = bu_alloc(img_size);
/* ... copy RGBA pixel data into memory at img_ofs ... */

/* 3. Create and configure compression parameters */
uint64_t params = bu_new_comp_params();
bu_comp_params_set_image_rgba32(params, 0, img_ofs, w, h, w * 4);

/* 4. Compress to UASTC LDR 4×4 as KTX2 with sRGB and auto-mipmaps */
uint64_t flags = BU_COMP_FLAGS_KTX2_OUTPUT
               | BU_COMP_FLAGS_SRGB
               | BU_COMP_FLAGS_GEN_MIPS_CLAMP
               | BU_COMP_FLAGS_THREADED;

wasm_bool_t ok = bu_compress_texture(
    params,
    BTF_UASTC_LDR_4X4,     /* desired_basis_tex_format */
    80,                     /* quality_level */
    BU_EFFORT_DEFAULT,      /* effort_level */
    flags,                  /* flags_and_quality */
    0.0f);                  /* low_level_uastc_rdo_or_dct_quality (default) */

if (ok) {
    uint64_t data_ofs  = bu_comp_params_get_comp_data_ofs(params);
    uint64_t data_size = bu_comp_params_get_comp_data_size(params);
    /* ... read compressed .ktx2 data from data_ofs, data_size bytes ... */
}

/* 5. Clean up */
bu_delete_comp_params(params);
bu_free(img_ofs);
```

---

## See Also

- [`basisu_wasm_api_common.h`](basisu_wasm_api_common.md) — Shared types, constants, and flags
- [`basisu_wasm_transcoder_api.h`](basisu_wasm_transcoder_api.md) — Transcoder API
