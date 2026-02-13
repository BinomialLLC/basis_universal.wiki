> 🚧 **This page is under construction.**

## `enum basis_texture_type`

In [transcoder/basisu_file_headers.h](https://github.com/BinomialLLC/basis_universal/blob/master/transcoder/basisu_file_headers.h):

```
enum basis_texture_type
{
    // An arbitrary array of 2D RGB or RGBA images with optional mipmaps, array size = # images, each image may have a different resolution and # of mipmap levels
    cBASISTexType2D = 0,                

    // An array of 2D RGB or RGBA images with optional mipmaps, array size = # images, each image has the same resolution and mipmap levels
    cBASISTexType2DArray = 1,           
    
    // An array of cubemap levels, total # of images must be divisable by 6, in X+, X-, Y+, Y-, Z+, Z- order, with optional mipmaps
    cBASISTexTypeCubemapArray = 2,      
    
    // An array of 2D video frames, with optional mipmaps, # frames = # images, each image has the same resolution and # of mipmap levels
    cBASISTexTypeVideoFrames = 3,           
    
    // A 3D texture with optional mipmaps, Z dimension = # images, each image has the same resolution and # of mipmap levels
    cBASISTexTypeVolume = 4,            

    cBASISTexTypeTotal
};
```

## `enum class basis_tex_format` 

In [transcoder/basisu_file_headers.h](https://github.com/BinomialLLC/basis_universal/blob/master/transcoder/basisu_file_headers.h):

```
enum class basis_tex_format
{
    // Original LDR formats
    cETC1S = 0,
    cUASTC_LDR_4x4 = 1,

    // HDR formats
    cUASTC_HDR_4x4 = 2,
    cASTC_HDR_6x6 = 3,
    cUASTC_HDR_6x6_INTERMEDIATE = 4, // or UASTC_HDR_6x6/UASTC_HDR_6x6i

    // XUASTC (supercompressed) LDR variants (the standard ASTC block sizes)
    cXUASTC_LDR_4x4 = 5,
    cXUASTC_LDR_5x4 = 6,
    cXUASTC_LDR_5x5 = 7,
    cXUASTC_LDR_6x5 = 8,

    cXUASTC_LDR_6x6 = 9,
    cXUASTC_LDR_8x5 = 10,
    cXUASTC_LDR_8x6 = 11,
    cXUASTC_LDR_10x5 = 12,

    cXUASTC_LDR_10x6 = 13,
    cXUASTC_LDR_8x8 = 14,
    cXUASTC_LDR_10x8 = 15,
    cXUASTC_LDR_10x10 = 16,

    cXUASTC_LDR_12x10 = 17,
    cXUASTC_LDR_12x12 = 18,
    
    // Standard (non-supercompressed) ASTC LDR variants (the standard ASTC block sizes)
    cASTC_LDR_4x4 = 19,
    cASTC_LDR_5x4 = 20,
    cASTC_LDR_5x5 = 21,
    cASTC_LDR_6x5 = 22,

    cASTC_LDR_6x6 = 23,
    cASTC_LDR_8x5 = 24,
    cASTC_LDR_8x6 = 25,
    cASTC_LDR_10x5 = 26,

    cASTC_LDR_10x6 = 27,
    cASTC_LDR_8x8 = 28,
    cASTC_LDR_10x8 = 29,
    cASTC_LDR_10x10 = 30,

    cASTC_LDR_12x10 = 31,
    cASTC_LDR_12x12 = 32,

    cTotalFormats
};
```

## `basis_tex_format` helpers

```
inline bool basis_tex_format_is_xuastc_ldr(basis_tex_format tex_fmt)
inline bool basis_tex_format_is_astc_ldr(basis_tex_format tex_fmt)
inline void get_basis_tex_format_block_size(basis_tex_format tex_fmt, uint32_t &width, uint32_t &height)
```

## `struct basis_compressor_params`

## `class basis_compressor`

