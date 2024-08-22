UASTC HDR is a strong, carefully constrained subset of the [Khronos lossy ASTC GPU texture specification](https://registry.khronos.org/DataFormat/specs/1.1/dataformat.1.1.html#ASTC) (or see Chapter 23 of the [Khronos Data Format Specification](https://registry.khronos.org/DataFormat/specs/1.2/dataformat.1.2.pdf), or [OES_texture_compression_astc](https://github.com/KhronosGroup/OpenGL-Registry/blob/main/extensions/OES/OES_texture_compression_astc.txt)). UASTC HDR is designed to be rapidly transcodable (i.e. without ever requiring any expensive per-texel reencoding or recompression) to Microsoft's [BC6H texture format](https://learn.microsoft.com/en-us/windows/win32/direct3d11/bc6h-format). This enables positive [half-float](https://en.wikipedia.org/wiki/Half-precision_floating-point_format) (FP16, or IEEE 754-2008) HDR image and texture content encoded to this subset of ASTC HDR to be efficiently deployed and utilized by virtually any modern GPU.

**UASTC HDR is 100% standard ASTC HDR texture data. No transcoding or special processing is required to deploy UASTC HDR content to GPU's or API's which support ASTC HDR.** UASTC HDR texture data completely follows the ASTC specification, making it compatible with existing rendering API's, and CPU/compute shader decoders. 

The input to the reference encoder is 48-bits/texel (positive-only FP16 RGB), resulting in fixed 6:1 compression for HDR texture content.

UASTC HDR can also be decoded to various uncompressed HDR formats such as half float, float, or [RGB_9E5](https://registry.khronos.org/OpenGL/extensions/EXT/EXT_texture_shared_exponent.txt) (just like ASTC HDR).

It's possible to modify existing ASTC HDR encoders to support UASTC HDR by limiting them to the permitted feature/partition pattern subset described here. It's also possible to encode UASTC HDR with the encoder not aware of BC6H at all, for IP reasons. However ideally the encoder will simultaneously minimize both ASTC HDR and transcoded BC6H block error. 

It's also possible to do the opposite, and modify existing BC6H encoders to support UASTC HDR.

Benchmark vs. [GPURealTimeBC6H](https://github.com/knarkowicz/GPURealTimeBC6H)
-------------------------------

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

The UASTC HDR specification and block format is explicitly not copyrighted by any entity, and to our knowledge is patent free. It may be used for any purpose whatsoever, including commercial purposes. The author of this work hereby waives all claim of copyright (economic and moral) in this work and immediately places it in the Public Domain; it may be used, distorted or destroyed in any manner whatsoever without further attribution or notice to the creator.

Note it is possible to encode high quality UASTC HDR without using [Principle Component Analysis](https://en.wikipedia.org/wiki/Principal_component_analysis).

Summary of Constraints
----------------------

- Only 4x4 texel blocks, so always 8-bits texel.
- Positive half float inputs only. (BC6H supports a variant allowing negative values, but ASTC HDR doesn't.)
- No alpha channel support. (ASTC HDR does support alpha, but BC6H doesn't.)

Blocks can utilize:
- Lossless solid color blocks (ASTC's HDR “void extent” blocks). LDR void extent blocks are not supported.
- 1 subset blocks utilizing either [ASTC CEM (Color Endpoint Mode)](https://registry.khronos.org/DataFormat/specs/1.1/dataformat.1.1.html#_color_endpoint_mode) 7 (HDR RGB, base+scale) or 11 (HDR RGB, direct) (only). 
- 2 subset blocks with 27 possible common partition patterns (out of 32 possible for BC6H). Only those patterns in common between both BC6H and ASTC are supported. Each subset can use either CEM 7 or 11 (only). Both subsets must use the same CEM.
- Only certain [ISE](https://registry.khronos.org/DataFormat/specs/1.1/dataformat.1.1.html#astc-integer-sequence-encoding) endpoint and weight ranges are supported for each subset/CEM configuration.
- For CEM 7, all submodes (0-5) are supported. For CEM 11, all submodes (0-7) and direct are supported.
- No dual plane, no weight grid upsampling (infill).
- Any other ASTC HDR feature, or unsupported ISE endpoint/weight range configuration not documented here, is forbidden and is not valid UASTC HDR.

Summary of Transcoding to BC6H
------------------------------

To transcode to BC6H, the ASTC block configuration is first decoded from its low-level physical encoding to a higher-level logical representation. This involves examining the ASTC header, decoding the CEM configuration and partition pattern seed index, and unpacking the ISE (Integer Sequence Encoding) encoded per-subset endpoints and the 16 texel weights. The CEM 7 or 11 ISE encoded subset endpoints are then unpacked and converted to FP16 values, depending on the submode used to encode them.

The BC6H mode (from 1-14, where 1-10 are 1 subset modes and 11-14 are 2 subsets modes) is determined by finding the highest precision BC6H mode that can delta encode the FP16 decoded ASTC CEM endpoints. The 16 texel weight indices are directly translated to BC6H's weight indices by using small fixed standardized 1D lookup tables (which are documented below). For 2 subset blocks, the 10-bit ASTC partition pattern index is translated to one of the 27 BC6H patterns using a fixed standardized 1D lookup table. No expensive per-texel work or partition pattern searching is required to transcode to BC6H.

UASTC HDR->BC6H is typically lossy (except for solid color blocks), however the extra error is typically a fraction of a dB PSNR (in 16-bit half-float space, with the FP16 values interpreted as uint16_t's). A good encoder that simultaneously tracks both ASTC HDR and transcoded BC6H error can minimize any extra error introduced when transcoding to BC6H. 

With the proper encoder, it is possible to encode some blocks to UASTC HDR that, when transcoded to BC6H, actually result in less error vs. the original texture compared to the block's ASTC HDR decoding.

[TODO]

