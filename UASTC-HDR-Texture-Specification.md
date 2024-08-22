UASTC HDR is a strong constrained subset of the [Khronos lossy ASTC GPU texture specification](https://registry.khronos.org/DataFormat/specs/1.1/dataformat.1.1.html#ASTC) (or see Chapter 23 of the [Khronos Data Format Specification](https://registry.khronos.org/DataFormat/specs/1.2/dataformat.1.2.pdf), or [OES_texture_compression_astc](https://github.com/KhronosGroup/OpenGL-Registry/blob/main/extensions/OES/OES_texture_compression_astc.txt)). UASTC HDR is designed to be rapidly transcodable (i.e. without ever requiring any expensive per-texel reencoding or recompression) to Microsoft's [BC6H texture format](https://learn.microsoft.com/en-us/windows/win32/direct3d11/bc6h-format). This enables positive [half-float](https://en.wikipedia.org/wiki/Half-precision_floating-point_format) (FP16, or IEEE 754-2008) HDR image and texture content encoded to this subset of ASTC HDR to be efficiently deployed and utilized by virtually any modern GPU.

**UASTC HDR is 100% standard ASTC HDR texture data. No transcoding or special processing is required to deploy UASTC HDR content to GPU's or API's which support ASTC HDR.** UASTC HDR texture data completely follows the ASTC specification, making it compatible with existing GPU's, rendering API's and CPU/compute shader decoders. 

The input to the reference encoder is 48-bits/texel (positive-only FP16 RGB), resulting in fixed 6:1 compression for HDR texture content.

UASTC HDR can also be decoded to various uncompressed HDR formats such as half float, float, or [RGB_9E5](https://registry.khronos.org/OpenGL/extensions/EXT/EXT_texture_shared_exponent.txt) (just like ASTC HDR). 

BC6H and ASTC HDR are similar enough that it's possible to write encoders for either format that can be transcoded to the other. It's possible to modify existing ASTC HDR encoders to support UASTC HDR by limiting them to the permitted feature/partition pattern subset described here. (It's also possible to encode UASTC HDR with the encoder not aware of BC6H at all, for IP reasons.) An ideal UASTC HDR encoder will simultaneously minimize both ASTC HDR and transcoded BC6H block error. It's also possible to do the opposite, and modify existing BC6H encoders to support UASTC HDR.

Note any ASTC specification references below refer to this specific [Khronos Data Format Specification v1.1 rev 9, Chapter 18 - ASTC Compressed Texture Image Formats](https://registry.khronos.org/DataFormat/specs/1.1/dataformat.1.1.html#ASTC).

UASTC HDR->BC6H Benchmark vs. [GPURealTimeBC6H](https://github.com/knarkowicz/GPURealTimeBC6H)
----------------------------------------------------------------------------------------------

```
FP16 PSNR (higher is better, this is standard RGB average PSNR computed 
directly on the FP16 values interpreted as 16-bit unsigned integers):

            GPURealTimeBC6H HQ  UASTC_HDR->BC6H L4
yucca       53.256              53.794
desk        51.702              51.167
memorial    54.337              54.048
backyard    63.362              63.656
atrium      59.023              58.512
--------------------------------------
Avg.        56.34 dB            56.24 dB
```            
            
Note GPURealTimeBC6H compares favorably to [Intel's ispc ASTC HDR encoder](https://github.com/GameTechDev/ISPCTextureCompressor) and [DirectXTex's encoder](https://github.com/microsoft/DirectXTex).

Public Domain Declaration
-------------------------

The UASTC HDR specification is explicitly not copyrighted by any entity. It may be used for any purpose whatsoever, including commercial purposes. The author of this work hereby waives all claim of copyright (economic and moral) in this work and immediately places it in the Public Domain; it may be used, deployed, implemented or distributed in any manner whatsoever without further attribution or notice to the creator.

In jurisdictions where this declaration does not apply, the [The CC0 Public Domain Dedication](https://creativecommons.org/publicdomain/zero/1.0/) applies.

Note it is possible to encode high quality UASTC HDR without using [Principle Component Analysis](https://en.wikipedia.org/wiki/Principal_component_analysis).

Summary of Constraints
----------------------

- Only 4x4 texel blocks, so always 8-bits texel.
- Positive half float inputs only. (BC6H supports a variant allowing negative values, but ASTC HDR doesn't.)
- No alpha channel support. (ASTC HDR does support alpha, but BC6H doesn't.)

Features supported:
- Only HDR blocks. (LDR blocks are not permitted in UASTC HDR textures.)
- Lossless solid color blocks ([ASTC's HDR “void-extent” blocks](https://registry.khronos.org/DataFormat/specs/1.1/dataformat.1.1.html#astc-void-extent-blocks)). LDR void-extent blocks are not supported, only HDR (i.e. the "Dynamic Range" flag must be set to 1, for FP16 values).
- 1 subset blocks utilizing either [ASTC CEM (Color Endpoint Mode)](https://registry.khronos.org/DataFormat/specs/1.1/dataformat.1.1.html#_color_endpoint_mode) 7 (HDR RGB, base+scale) or 11 (HDR RGB, direct) (only). 
- 2 subset blocks with 27 possible common partition patterns (out of 32 possible for BC6H). Only those patterns in common between both BC6H and ASTC are supported. Each subset can use either CEM 7 or 11 (only). Both subsets must use the same CEM.
- Only certain [ISE](https://registry.khronos.org/DataFormat/specs/1.1/dataformat.1.1.html#astc-integer-sequence-encoding) endpoint and weight ranges are supported for each subset/CEM configuration.
- For CEM 7, all submodes (0-5) are supported. For CEM 11, all submodes (0-7) and the "direct" encoding are supported. (See 18.15 - HDR Endpoint Decoding.)

Forbidden ASTC features:
- No other CEM's, no dual plane, and no weight grid upsampling (ASTC weight infill).
- Any other ASTC HDR feature, or unsupported ISE endpoint/weight range configuration not documented here, **is not valid UASTC HDR**.

Summary of Transcoding to BC6H
------------------------------

To transcode to BC6H, the ASTC block configuration is first decoded from its low-level physical encoding to a higher-level logical representation. This involves examining the ASTC header, decoding the CEM configuration and partition pattern seed index, and unpacking the ISE (Integer Sequence Encoding) encoded per-subset endpoints and the 16 texel weights. 

Void-extent (solid color) blocks are immediately transcoded to solid color BC6H blocks using BC6H mode 14.

Otherwise, the CEM 7 or 11 ISE encoded subset endpoints are dequantized (see [section 18.13 - Endpoint Unquantization of the ASTC spec](https://registry.khronos.org/DataFormat/specs/1.1/dataformat.1.1.html#ASTC)) and unpacked to ASTC HDR endpoints (see section 18.15). These endpoint values are then decoded to FP16 values by following the ASTC HDR spec (see section 18.19). Each block has 1 or 2 pairs of RGB endpoint vectors.

The [BC6H mode](https://learn.microsoft.com/en-us/windows/win32/direct3d11/bc6h-format) (from 1-14, where 1-10 are 1 subset modes and 11-14 are 2 subsets modes) is determined by finding the highest precision BC6H mode that can delta encode without clamping the ASTC CEM endpoints decoded to FP16 values. The integer 16 texel weight indices are directly translated to BC6H's weight indices by using small fixed standardized 1D lookup tables (which are documented below). For 2 subset blocks, the 10-bit ASTC partition pattern index is translated to one of the 27 BC6H patterns using a fixed standardized 1D lookup table. No expensive per-texel work or partition pattern searching is required to transcode to BC6H.

UASTC HDR->BC6H is typically lossy (except for solid color blocks), however the extra error is typically a fraction of a dB PSNR (in 16-bit half-float space, with the FP16 values interpreted as uint16_t's). An encoder that simultaneously tracks both ASTC HDR and transcoded BC6H error can minimize any extra error introduced when transcoding to BC6H. Because some BC6H and ASTC HDR weight interpolants slightly differ, an encoder can also choose to not utilize some ASTC weights in a block in order to minimize overall block error after transcoding.

It is possible to encode some blocks to UASTC HDR that, when transcoded to BC6H, actually result in less error vs. the original texture compared to the block's ASTC HDR decoding.

Note the reference BC6H transcoding method described in this specification is only a recommendation and not a requirement. Other potentially higher quality methods may be found and implemented in the future.

UASTC HDR Partition Pattern Table
---------------------------------

Here's a visualization of the supported 27 UASTC HDR patterns. Red pixels mean ASTC subset 0, and green means ASTC subset 1:

![image](https://github.com/user-attachments/assets/f9f96813-dd23-4772-a719-a1169a874a12)

UASTC HDR Pattern Index | ASTC Pattern Seed Index | BC6H Partition Index | Invert Subsets Flag 
| ----------- | ----------- | ----------- | -------- | 
0 | 28 | 0 | 0
1 | 20 | 1 | 0 
2 | 16 | 2 | 1
3 | 29 | 3 | 0
4 | 91 | 4 | 1
5 | 9 | 5 | 0 
6 | 107 | 6 | 1
7 | 72 | 7 | 1 
8 | 149 | 8 | 0
9 | 204 | 9 | 1
10 | 50 | 10 | 0
11 | 114 | 11 | 1
12 | 496 | 12 | 1
13 | 17 | 13 | 1
14 | 78 | 14 | 0
15 | 39 | 15 | 1
16 | 252 | 17 | 1
17 | 828 | 18 | 1
18 | 43 | 19 | 0
19 | 156 | 20 | 0
20 | 116 | 21 | 0
21 | 210 | 22 | 1
22 | 476 | 23 | 1
23 | 273 | 24 | 0
24 | 684 | 25 | 1
25 | 359 | 26 | 0
26 | 246 | 29 | 1 

Note: When the "Invert Subsets Flag" is 1, it means the BC6H subset index (from the [BC6H Partition Set tables](https://learn.microsoft.com/en-us/windows/win32/direct3d11/bc6h-format)) should be inverted to derive the ASTC HDR subset index.

Here are the { ASTC seed index, BC6H partition index, invert flag } entries as a C-style table:

```
{ 28, 0, 0 }, { 20, 1, 0 }, { 16, 2, 1 }, { 29, 3, 0 }, { 91, 4, 1 }, { 9, 5, 0 }, { 107, 6, 1 }, { 72, 7, 1 },
{ 149, 8, 0 }, { 204, 9, 1 }, { 50, 10, 0 }, { 114, 11, 1 }, { 496, 12, 1 }, { 17, 13, 1 }, { 78, 14, 0 }, { 39, 15, 1 },
{ 252, 17, 1 }, { 828, 18, 1 }, { 43, 19, 0 }, { 156, 20, 0 }, { 116, 21, 0 }, { 210, 22, 1 }, { 476, 23, 1 }, { 273, 24, 0 },
{ 684, 25, 1 }, { 359, 26, 0 }, { 246, 29, 1 }
```


Here are the UASTC HDR partition patterns as a C-style table (each line is one 4x4 pattern):

```
 { 0, 0, 1, 1, 0, 0, 1, 1, 0, 0, 1, 1, 0, 0, 1, 1 },
 { 0, 0, 0, 1, 0, 0, 0, 1, 0, 0, 0, 1, 0, 0, 0, 1 },
 { 1, 0, 0, 0, 1, 0, 0, 0, 1, 0, 0, 0, 1, 0, 0, 0 },
 { 0, 0, 0, 1, 0, 0, 1, 1, 0, 0, 1, 1, 0, 1, 1, 1 },
 { 1, 1, 1, 1, 1, 1, 1, 0, 1, 1, 1, 0, 1, 1, 0, 0 },
 { 0, 0, 1, 1, 0, 1, 1, 1, 0, 1, 1, 1, 1, 1, 1, 1 },
 { 1, 1, 1, 0, 1, 1, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0 },
 { 1, 1, 1, 1, 1, 1, 1, 0, 1, 1, 0, 0, 1, 0, 0, 0 },
 { 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1, 0, 0, 1, 1 },
 { 1, 1, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0 },
 { 0, 0, 0, 0, 0, 0, 0, 1, 0, 1, 1, 1, 1, 1, 1, 1 },
 { 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 0, 1, 0, 0, 0 },
 { 1, 1, 1, 0, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0 },
 { 1, 1, 1, 1, 1, 1, 1, 1, 0, 0, 0, 0, 0, 0, 0, 0 },
 { 0, 0, 0, 0, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1 },
 { 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 0, 0, 0, 0 },
 { 1, 0, 0, 0, 1, 1, 1, 0, 1, 1, 1, 1, 1, 1, 1, 1 },
 { 1, 1, 1, 1, 1, 1, 1, 1, 0, 1, 1, 1, 0, 0, 0, 1 },
 { 0, 1, 1, 1, 0, 0, 1, 1, 0, 0, 0, 1, 0, 0, 0, 0 },
 { 0, 0, 1, 1, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 0 },
 { 0, 0, 0, 0, 1, 0, 0, 0, 1, 1, 0, 0, 1, 1, 1, 0 },
 { 1, 1, 1, 1, 1, 1, 1, 1, 0, 1, 1, 1, 0, 0, 1, 1 },
 { 1, 0, 0, 0, 1, 1, 0, 0, 1, 1, 0, 0, 1, 1, 1, 0 },
 { 0, 0, 1, 1, 0, 0, 0, 1, 0, 0, 0, 1, 0, 0, 0, 0 },
 { 1, 1, 1, 1, 0, 1, 1, 1, 0, 1, 1, 1, 0, 0, 1, 1 },
 { 0, 1, 1, 0, 0, 1, 1, 0, 0, 1, 1, 0, 0, 1, 1, 0 },
 { 1, 1, 1, 1, 0, 0, 0, 0, 0, 0, 0, 0, 1, 1, 1, 1 }
```

Supported ASTC HDR Void-Extent (Solid Color) Blocks
---------------------------------------------------

See [Section 18.23](https://registry.khronos.org/DataFormat/specs/1.1/dataformat.1.1.html#astc-void-extent-blocks). Void-Extent blocks must always use HDR FP16 encoding (i.e. Bit 9, the Dynamic Range flag, must always be 0). The FP16 values cannot be negative, and cannot be NaN or Inf. They are encodable without any loss when transcoded to BC6H mode 14 blocks (i.e. 4-bit weights/partition indices, 16.4 Color Endpoints). In other words, UASTC HDR solid color blocks and the transcoded BC6H solid color blocks will always decode to the same FP16 values.

When transcoding HDR Void-Extent blocks to BC6H mode 14, the weight indices should be set to 0, and the Color Endpoints should be set to the nearest blog16 values (see Appendix A below) that represent the FP16 values stored in the void-extent blocks (which is always lossless).

Standard ASTC ISE Range Table Reference
---------------------------------------

For the purposes of this specification, here is a table defining all supported [ISE](https://registry.khronos.org/DataFormat/specs/1.1/dataformat.1.1.html#astc-integer-sequence-encoding) encoding ranges supported by the ASTC specification. Note these are the standard ASTC ISE ranges, presented in a simple table form. UASTC HDR further limits which specific ISE ranges can be utilized by each supported block configuration/CEM mode.

The UASTC HDR specification refers to these ISE ranges by the ISE Index rows in this table.

ISE Index | Bits | Trits | Quints | Encodable Range | Notes
| ----------- | ----------- | ----------- | -------- | -------- | ------ |
0 | 1 | 0 | 0 | 0..1 | min weight ISE index
1 | 0 | 1 | 0 | 0..2 | 
2 | 2 | 0 | 0 | 0..3 |
3 | 0 | 0 | 1 | 0..4 |
4 | 1 | 1 | 0 | 0..5 | min endpoint ISE index
5 | 3 | 0 | 0 | 0..7 |
6 | 1 | 0 | 1 | 0..9 |
7 | 2 | 1 | 0 | 0..11 |
8 | 4 | 0 | 0 | 0..15 |
9 | 2 | 0 | 1 | 0..19 |
10 | 3 | 1 | 0 | 0..23 |
11 | 5 | 0 | 0 | 0..31 | max weight ISE index
12 | 3 | 0 | 1 | 0..39 |
13 | 4 | 1 | 0 | 0..47 |
14 | 6 | 0 | 0 | 0..63 |
15 | 4 | 0 | 1 | 0..79 |
16 | 5 | 1 | 0 | 0..95 |
17 | 7 | 0 | 0 | 0..127 |
18 | 5 | 0 | 1 | 0..159 |
19 | 6 | 1 | 0 | 0..191 |
20 | 8 | 0 | 0 | 0..255 | max endpoint ISE index

In the ASTC specification, weight indices are limited to ISE ranges [0,11], and the CEM encoded ASTC endpoint values are limited to ISE ranges [4, 20]. 

As a C-style table:

```
// The total number of ASTC ISE range.
const int TOTAL_ISE_RANGES = 21;

// This array defines, for each possible ISE range [0,20], the number of bits (index 0), trits (index 1), and quints (index 2) in that range.
// [ise_index][bits/trits/quints]
int8_t ise_range_table[TOTAL_ISE_RANGES][3] = 
{
    //b  t  q
    //2  3  5    // rng    ise_index    notes

    // Note: These ranges by be utilized by only ASTC weights.
    { 1, 0, 0 }, // 0..1   0            min weight ISE index
    { 0, 1, 0 }, // 0..2   1
    { 2, 0, 0 }, // 0..3   2
    { 0, 0, 1 }, // 0..4   3

    // Note: These ISE ranges can be utilized by both ASTC weights and endpoints.
    { 1, 1, 0 }, // 0..5   4            min endpoint ISE index
    { 3, 0, 0 }, // 0..7   5
    { 1, 0, 1 }, // 0..9   6
    { 2, 1, 0 }, // 0..11  7
    { 4, 0, 0 }, // 0..15  8
    { 2, 0, 1 }, // 0..19  9
    { 3, 1, 0 }, // 0..23  10
    { 5, 0, 0 }, // 0..31  11           max weight ISE index
    
    // Note: These remaining ISE ranges can only be utilized by ASTC endpoints, not weights.
    { 3, 0, 1 }, // 0..39  12
    { 4, 1, 0 }, // 0..47  13
    { 6, 0, 0 }, // 0..63  14
    { 4, 0, 1 }, // 0..79  15
    { 5, 1, 0 }, // 0..95  16
    { 7, 0, 0 }, // 0..127 17
    { 5, 0, 1 }, // 0..159 18
    { 6, 1, 0 }, // 0..191 19
    { 8, 0, 0 }, // 0..255 20           max endpoint ISE index
};
```

Supported 1-Subset ASTC HDR CEM's and ISE Endpoint/Weight Configurations
------------------------------------------------------------------------

Here are the single subset ASTC CEM's and corresponding weight/endpoint ISE ranges supported by UASTC HDR:

CEM | Weights ISE Range | Endpoints ISE Range
--- | ----------------- | -------------------
7 | 1 (3 levels) | 20 (256 levels)
7 | 2 (4 levels) | 20 (256 levels)
7 | 3 (5 levels) | 20 (256 levels)
7 | 4 (6 levels) | 20 (256 levels)
7 | 5 (8 levels) | 20 (256 levels)
7 | 6 (10 levels) | 20 (256 levels)
7 | 7 (12 levels) | 20 (256 levels)
7 | 8 (16 levels) | 20 (256 levels)
11 | 1 (3 levels) | 20 (256 levels)
11 | 2 (4 levels) | 20 (256 levels)
11 | 3 (5 levels) | 20 (256 levels)
11 | 4 (6 levels) | 20 (256 levels)
11 | 5 (8 levels) | 20 (256 levels)
11 | 6 (10 levels) | 20 (256 levels)
11 | 7 (12 levels) | 20 (256 levels)
11 | 8 (16 levels) | 19 (192 levels)

Notes: Because one of these configurations uses quantized (less than 256) endpoint values, it's possible for quantization error to cause the decoded CEM 11 endpoints to result in invalid (Inf/Nan) values. These encodings are forbidden. Also, an encoder does not need to utilize all possible encodable weight levels.

Supported 2-Subset ASTC HDR CEM's and ISE Endpoint/Weight Configurations
------------------------------------------------------------------------

Here are the 2-subset ASTC CEM's and corresponding weight/endpoint ISE ranges supported by UASTC HDR. Note in UASTC HDR, both subset's CEM's must be equal (i.e. either both 7 or both 11).

CEM | Weights ISE Range | Endpoints ISE Range
--- | ----------------- | -------------------
7 | 1 (3 levels) | 20 (256 levels)
7 | 2 (4 levels) | 20 (256 levels)
7 | 3 (5 levels) | 19 (256 levels)
7 | 4 (6 levels) | 17 (128 levels)
7 | 5 (8 levels) | 15 (80 levels)
11 | 1 (3 levels) | 14 (64 levels)
11 | 2 (4 levels) | 12 (40 levels)

Notes: Because some of these configurations use quantized (less than 256) endpoint values, it's possible for quantization error to cause the decoded CEM 7/11 endpoints to result in invalid (Inf/Nan) values. These encodings are forbidden. Also, an encoder does not need to utilize all possible encodable weight levels.

1-Subset UASTC HDR->BC6H Transcode Weight Index Translation Tables
------------------------------------------------------------------

The rows in this table specify how to convert ASTC weight indices (which are encoded and do not always correspond to monotonically increasing interpolant weights, see [Section 18.16 - Weight Decoding](https://registry.khronos.org/DataFormat/specs/1.1/dataformat.1.1.html#_weight_decoding)) to 3 or 4-bit BC6H weight indices (which do always correspond to monotonically increasing interpolant values). 

ISE Weight Range | ASTC Weight Index to BC6H Index Conversion Table/Notes
---------------- | ------------------------------------------------------
1 (3 levels) | [ 0, 8, 15 ]
2 (4 levels) | [ 0, 5, 10, 15 ]
3 (5 levels) | [ 0, 4, 7, 11, 15 ]
4 (6 levels) | [ 0, 15, 3, 12, 6, 9 ]
5 (8 levels) | No change, select a 2-subset BC6H mode and encode the ASTC endpoints to two equal BC6H subsets (which use 3-bit weights)
6 (10 levels) | [ 0, 15, 2, 13, 3, 12, 5, 10, 6, 9 ]
7 (12 levels) | [ 0, 15, 4, 11, 1, 14, 5, 10, 2, 13, 6, 9 ]
8 (16 levels) | No change

Nearly all supported 1-subset ISE weight ranges can be transcoded to 4-bit weight index BC6H modes, except for blocks using ISE weight range 5 (8 levels), which is transcoded to a 3-bit weight index BC6H mode (with both subsets set to use the same endpoints).

2-Subset UASTC HDR->BC6H Transcode Weight Index Translation Tables
------------------------------------------------------------------

The rows in this table specify how to convert ASTC weight indices (which are encoded and do not always correspond to monotonically increasing interpolant weights, see [Section 18.16 - Weight Decoding](https://registry.khronos.org/DataFormat/specs/1.1/dataformat.1.1.html#_weight_decoding)) to 3-bit BC6H weight indices (which do always correspond to monotonically increasing interpolant values).

ISE Weight Range | ASTC Weight Index to BC6H Index Conversion Table/Notes
---------------- | ------------------------------------------------------
1 (3 levels) | [ 0, 4, 7 ]
2 (4 levels) | [ 0, 2, 5, 7 ]
3 (5 levels) | [ 0, 2, 4, 5, 7 ]
4 (6 levels) | [ 0, 7, 1, 6, 3, 4 ]
5 (8 levels) | No change

Suggested UASTC HDR->BC6H Transcoding Process
---------------------------------------------

- Unpack the ASTC block header, CEM configuration and CEM indices, partition seed index, determine the ISE endpoint range, and ISE decode the endpoints and weights.

The exact way ASTC blocks are encoded is complex and outlined in the ASTC specification. As this is a complex spec, you can also refer to any standard ASTC HDR decoder for how this is done. Alternatively, the reference transcoder library contains a single source file stand-alone C++ header library which can be used as a reference, in transcoder/basisu_astc_helpers.h. See function `unpack_block()`, which unpacks physical ASTC blocks to logical ASTC blocks.

As UASTC HDR is only a subset of full ASTC, this process can be optimized to only handle the subset of ASTC configurations UASTC HDR supports.

- If the block is a void-extent block, decode the FP16 block color. Then encode this solid color block to BC6H mode 14 (4-bit weights, 16.4 endpoints). Set the weights to 0. This is always a lossless operation.

- Otherwise, for 1 or 2 subset blocks, dequantize the block's ISE encoded endpoints, then decode the CEM 7 or 11 endpoints to half-float FP16 values.

- 1 subset blocks typically transcode to BC6H modes 11-14, which use 4-bit weights. (The exception are 1-subset blocks which utilize 8 weight levels, which transcodes to BC6H modes 1-10, with both endpoints set to the same values.) Translate the ASTC weight indices to BC6H weight indices using the "1-Subset UASTC HDR->BC6H Transcode Weight Tables" table above.

- 2 subset blocks transcode to BC6H modes 1-10. Translate the ASTC weight indices to BC6H weight indices using the "2-Subset UASTC HDR->BC6H Transcode Weight Tables" table above. 

- Each BC6H mode supports a different base quantization level and number of "delta" bits (see the "Transform Inversion for Endpoint Values" section in the [BC6H spec](https://learn.microsoft.com/en-us/windows/win32/direct3d11/bc6h-format)). The reference transcoder chooses the highest precision BC6H mode that can delta encode the ASTC endpoints (which have been fully decoded to FP16 values) with no clamping required. 

If a BC6H mode would require clamping, the next lowest precision mode is tried. In the worse case, the transcoder falls back to BC6H mode 10 (for 2-subsets) or mode 11 (for 1-subsets), which do not use endpoint value delta encoding.

- The 10-bit ASTC partition seed pattern is converted to a 5-bit BC6H partition pattern using the "UASTC HDR Partition Pattern Table" above. A 10-bit 1D lookup table can be used to accelerate this conversion.

- In BC6H, one weight index value in each subset is encoded to the 128-bit output block using 1 less bit. It may be necessary to swap the endpoint values if the MSB of these weights is set. This is a lossless transformation.

Appendix A: Notes on qlog16 (ASTC HDR) and blog16 (BC6H) Endpoint Values
------------------------------------------------------------------------

This document, as well as the reference encoder and transcoder, uses two special terms derived from the ASTC and BC6H specifications:

- ASTC HDR "qlog16" values: This is ASTC HDR's internal 16-bit pseudo-logarithmic endpoint representation. During ASTC HDR decoding, these internal values (which are 12-bits after CEM decoding) are dequantized to 16-bits, linearly interpolated and these 16-bit results are converted to half float values using a standard function. They are equivalent to the "C" values in [Section 18.19. Weight Application](https://registry.khronos.org/DataFormat/specs/1.1/dataformat.1.1.html#astc_weight_application). These values are converted to half float FP16 values (Cf) using the procedure outlined in this section.

More details: Internally in ASTC HDR decoding, the 12-bit endpoint C0 and C1 values ("blog12") are shifted left by 4 bits, then interpolation occurs, then the interpolated value C (which this UASTC HDR spec calls "qlog16") is converted to FP16: "In HDR mode, the color components from each endpoint, C0 and C1, are initially shifted left 4 bits to become 16-bit integer values and these are interpolated in the same way as LDR. The 16-bit value C is then decomposed into the top five bits, E, and the bottom 11 bits M, which are then processed and recombined with E to form the final value Cf."

During transcoding to BC6H, the ASTC HDR endpoint values must be converted from qlog16 values to half float FP16 values in the same way a ASTC HDR decoder does, so they can be converted to BC6H "blog16" values (and then potentially further quantized as needed by the chosen BC6H mode).

- BC6H "blog16" values: These are 16-bit endpoint values which have been dequantized (using function `unquantize()` in the [BC6H documentation](https://learn.microsoft.com/en-us/windows/win32/direct3d11/bc6h-format)), then interpolated (using function `generate_palette_unquantized()`). These values can then be converted to half float values using function `finish_unquantize()`.

The BC6H spec defines how to convert blog16 values to FP16, but importantly it does not specify how to convert FP16 values to blog16 (the inverse), which is necessary during transcoding from UASTC HDR. The following inverse function is utilized by the reference transcoder:

```
uint32_t bc6h_half_to_blog(half_float h, uint32_t num_bits)
{
    return (h * 64 + 30) / (31 * (1 << (16 - num_bits)));
}
```

`num_bits` may range from 6 to 16 (depending on the BC6H mode). half_float is uint16_t (i.e. the half float values reinterpreted as an unsigned short integer).

Note: The way BC6H and ASTC HDR internally interpolate blog16 vs. qlog16 values slightly differ. ASTC HDR's interpolation "is a considerably closer approximation to a logarithmic space than simple 16-bit interpolation" vs. BC6H's. Also, the interpolant values (derived from the block texel weight indices) used by each format can slightly differ. UASTC HDR encoders can work around these differences in various ways to minimize transcoding error.

Appendix B: Encoded Reference Blocks
------------------------------------

TODO

