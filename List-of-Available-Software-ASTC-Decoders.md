# ASTC Decoding: Software Decoders, Spec Issues, and ARM Errata

## Table of Contents
- [ASTC Spec Complexity and Known Issues](#astc-spec-complexity-and-known-issues)
- [ARM Errata](#arm-errata)
- [How We Interpret the Latest ASTC Spec](#how-we-interpret-the-latest-astc-spec)
- [Negative color values in void-extent blocks: a spec footgun](#negative-color-values-in-void-extent-blocks-a-spec-footgun)
- [ARM's reference decoder in astcenc doesn't return error codes on invalid blocks](#arms-reference-decoder-in-astcenc-doesnt-return-error-codes-on-invalid-blocks)
- [Physical Block Decoders](#physical-block-decoders)
- [Logical to Physical ASTC Block Packers](#logical-to-physical-astc-block-packers)

*ASTC's complexity has created an ecosystem where correctness is an ongoing research problem rather than a fully solved one.*

We've been trying to track down all the available open-source software CPU ASTC decoders in the wild, to use for testing and verification purposes. There are also several known ASTC compute shader decoders, but it's unknown to us how correct or reliable they are. (Given their exposure to driver and shader compiler variability, we’re wary.)

There are also known hardware decoding bugs with ASTC decoding.

## ASTC Spec Complexity and Known Issues

The ASTC specification is complex enough that, when fuzzing, it’s possible to generate random 128 bit blocks that one decoder accepts and another rejects, and it can be a challenge to determine which decoder is actually correct. For example, there are software decoders that don't fully enforce the specification on reserved bits in void-extent blocks, and void-extent NaN/Inf handling can differ between software decoders.

This problem is serious enough that we decided to not implement [LZ match-injection style RDO ASTC encoding](https://github.com/richgel999/bc7enc_rdo) for ASTC, because the resulting bitwise-distorted blocks may not be reliably decoded by all GPU hardware decoders. (By comparison, this is not a problem with BC1-BC7.) The end result: you can't safely bit-distort ASTC blocks to create LZ matches because different decoders might reject the resulting blocks. (If you're only targeting a single vendor's GPU, perhaps you can safely do so, but if they change their decoder in the future, who knows.)

The Khronos ASTC specification is so dense that it's barely enough for implementors to use to create robust decoders (let alone encoders). For example, there is a [known issue with 8-bit alpha decoding in ASTC](https://github.com/ARM-software/astc-encoder/issues/447), because the spec was (and still is) too vague/incomplete. Also see ["Inconsistent decode formats"](https://themaister.net/blog/2021/08/29/compressed-gpu-texture-formats-a-review-and-compute-shader-decoders-part-3-3/).

This is from a newer version of the Khronos ASTC spec [here](https://raw.githubusercontent.com/KhronosGroup/DataFormat/refs/heads/main/astc.txt):

```
NOTE: There are a number of implementations in the wild which have
small inaccuracies in the decoded result.
Future hardware should be bit-exact, so software should rely on the
behavior documented in this specification.
```

*That's not a spec, that's hope.*

The end result: ASTC decoding is unfortunately not quite bit-exact in all cases, depending on decode profile and whether sRGB conversion is enabled. This further complicates decoder fuzz testing and deciding when a decode is "correct" or not.

## ARM Errata

See ["Arm GPU Errata for Application Developers, Software Developer Errata Notice, v3.0, Date of issue: March 06, 2025"](https://documentation-service.arm.com/static/67ca1a5ece2747241fced502), section "3922301 ASTC decompression incorrectly rounds linear color endpoints when using
unorm8 decode mode".

<img width="1102" height="1223" alt="image" src="https://github.com/user-attachments/assets/bbb39d7d-3d12-44ec-80e4-a02e102a153d" />

## How We Interpret the Latest ASTC Spec

*The entire "Weight Application" section should just be pseudocode.* Something like:

```
for each component c in {R, G, B, A}:
    C0 = endpoint0[c]  // 8-bit, 0-255
    C1 = endpoint1[c]  // 8-bit, 0-255
    
    // 16-bit expansion (all 4 components, same expansion)
    if srgb_mode:
        C0 = (C0 << 8) | 0x80
        C1 = (C1 << 8) | 0x80
    else:
        C0 = (C0 << 8) | C0  // note: this is the ARM Errata 3922301 if decode_unorm8 is active; ARM uses "| 0x80" instead
        C1 = (C1 << 8) | C1
    
    // Interpolation (weight is 0-64, from weight unquantization and weight infill)
    C = floor( (C0 * (64 - weight) + C1 * weight + 32) / 64 )
    
    // Output depends on operation mode and decode mode
    if srgb_mode:
        // decode mode is ignored in sRGB operation mode
        if c in {R, G, B}:
            output[c] = srgb_eotf_u8(C >> 8)    // RGB only: Apply sRGB EOTF (sRGB to linear conversion) to UNORM8 value (top 8 bits of C). Input is UNORM8 in [0,255].
        else:
            output[c] = C >> 8               // Alpha: final result is the top 8 bits of C
    else if decode_mode == decode_unorm8:
        output[c] = C >> 8 // all components: final result is the top 8 bits of C
    else if decode_mode == decode_float16:
        // Per ASTC specification:
        // If C == 65535, the final result is 1.0 (0x3C00).
        if C == 65535:
            output[c] = 1.0  // 0x3C00 in FP16
        else:
            // Otherwise, take the infinite-precision result of dividing C by 65536,
            // and convert that value to a 16-bit floating-point number (FP16) using
            // round-to-zero rounding semantics.
            output[c] = round_to_zero_fp16(C / 65536.0)
```

## Negative color values in void-extent blocks: a spec footgun

ASTC HDR doesn't support encoding negative values in general (non-void extent) blocks, but there is a (overly clever) loophole: void-extent FP16 colors can be negative. However, the spec says "In the HDR case, if the decoding mode is decode_rgb9e5, then any negative color component values are set to 0 before conversion to the shared exponent format".

One ramification of this loophole: the only way you can determine if a ASTC HDR texture can be fully decoded to rgb9e5 format is to examine every single block to check for negative values in void-extent blocks. 

This loophole breaks the ability to make format decisions from metadata alone. (In our opinion, this should have been disallowed in the spec.)

## ARM's reference decoder in astcenc doesn't return error codes on invalid blocks

*ARM's reference decoder silently swallows invalid blocks.*

For fuzzing, we had to slightly modify [astcenc](https://github.com/ARM-software/astc-encoder/) to return proper error codes if it encounters invalid blocks during decompression. Otherwise, the caller has to examine all the texels of every single output block to determine which ones were set to the error color (which isn't reliable, because the actual texture could have these "invalid" error colors). For a reference decoder, this behavior (of silently failing) isn't acceptable.

To fix this issue, you can patch `astcenc_decompress_image()` in `source/astcenc_entry.cpp` like this (new/changed lines marked):

```
astcenc_error astcenc_decompress_image(
    astcenc_context* ctxo,
    const uint8_t* data,
    size_t data_len,
    astcenc_image* image_outp,
    const astcenc_swizzle* swizzle,
    unsigned int thread_index
) {
    astcenc_error status;
    astcenc_image& image_out = *image_outp;
    astcenc_contexti* ctx = &ctxo->context;

    // Today this doesn't matter (working set on stack) but might in future ...
    if (thread_index >= ctx->thread_count)
    {
        return ASTCENC_ERR_BAD_PARAM;
    }

    status = validate_decompression_swizzle(*swizzle);
    if (status != ASTCENC_SUCCESS)
    {
        return status;
    }

    unsigned int block_x = ctx->config.block_x;
    unsigned int block_y = ctx->config.block_y;
    unsigned int block_z = ctx->config.block_z;

    unsigned int xblocks = (image_out.dim_x + block_x - 1) / block_x;
    unsigned int yblocks = (image_out.dim_y + block_y - 1) / block_y;
    unsigned int zblocks = (image_out.dim_z + block_z - 1) / block_z;
    unsigned int block_count = zblocks * yblocks * xblocks;

    int row_blocks = xblocks;
    int plane_blocks = xblocks * yblocks;

    // Check we have enough output space (16 bytes per block)
    size_t size_needed = xblocks * yblocks * zblocks * 16;
    if (data_len < size_needed)
    {
        return ASTCENC_ERR_OUT_OF_MEM;
    }

    image_block blk {};
    blk.texel_count = static_cast<uint8_t>(block_x * block_y * block_z);

    // Decode mode inferred from the output data type
    blk.decode_unorm8 = image_out.data_type == ASTCENC_TYPE_U8;

    // If context thread count is one then implicitly reset
    if (ctx->thread_count == 1)
    {
        astcenc_decompress_reset(ctxo);
    }

    // Only the first thread actually runs the initializer
    ctxo->manage_decompress.init(block_count, nullptr);

    bool any_failed = false; // <-- rg: new line

    // All threads run this processing loop until there is no work remaining
    while (true)
    {
        unsigned int count;
        unsigned int base = ctxo->manage_decompress.get_task_assignment(128, count);
        if (!count)
        {
            break;
        }

        for (unsigned int i = base; i < base + count; i++)
        {
            // Decode i into x, y, z block indices
            int z = i / plane_blocks;
            unsigned int rem = i - (z * plane_blocks);
            int y = rem / row_blocks;
            int x = rem - (y * row_blocks);

            unsigned int offset = (((z * yblocks + y) * xblocks) + x) * 16;
            const uint8_t* bp = data + offset;

            symbolic_compressed_block scb;

            physical_to_symbolic(*ctx->bsd, bp, scb);

            if (scb.block_type == SYM_BTYPE_ERROR) // <-- rg: new line
                any_failed = true;                 // <-- rg: new line

            decompress_symbolic_block(ctx->config.profile, *ctx->bsd,
                                      x * block_x, y * block_y, z * block_z,
                                      scb, blk);

            store_image_block(image_out, blk, *ctx->bsd,
                              x * block_x, y * block_y, z * block_z, *swizzle);
        }

        ctxo->manage_decompress.complete_task_assignment(count);
    }

    return any_failed ? ASTCENC_ERR_BAD_PARAM : ASTCENC_SUCCESS; // <-- rg: changed line (can also create a new error code like ASTCENC_ERR_BAD_BLOCK)
}
```

## Physical Block Decoders

| Decoder | Coverage | State | Notable Issues |
|---|---|---|---|
| ARM astcenc | LDR + HDR | Active | Reference; should match hardware |
| Binomial basisu_astc_helpers.h | LDR + HDR | Active | Fuzzed ~1.8M configs vs. ARM |
| Android tcuAstcUtil.cpp | LDR + HDR | Active (forked) | Reserved bit check wrong; NaN/Inf throws |
| Google astc-codec | LDR only | Archived | Known bugs; Binomial abandoned it |
| Mesa texcompress_astc.cpp | LDR only | Active | MIT; agrees with ARM on unorm8/sRGB |
| oastc | LDR only | Stale | Mesa's base; Mesa is likely newer |
| FasTC | LDR only | Unknown | 16-bit output only, untested by Binomial |

- ARM: [astcenc](https://github.com/ARM-software/astc-encoder)  
Also includes their encoder, so it's a big library. One would hope (or pray) their reference decoder matches the actual hardware and the latest ASTC spec.

As pointed out [above](#arms-reference-decoder-in-astcenc-doesnt-return-error-codes-on-invalid-blocks), invalid blocks don't cause actual error codes to be returned, so out of the box it's not ideal for robust verification purposes.

- Binomial: [transcoder/basisu_astc_helpers.h](https://github.com/BinomialLLC/basis_universal/blob/master/transcoder/basisu_astc_helpers.h)

`basisu_astc_helpers.h` is a single header file library for unpacking logical and physical ASTC LDR/HDR blocks to texels, packing logical blocks to physical blocks, unpacking physical blocks to logical blocks, BISE quantization helpers, etc. Fuzzed vs. ARM's (as of 3/3/2026) decoder for HDR FP16 decoding, sRGB, and unorm8 linear, on 387,471 LDR-only configs at 12x12 and 1,835,364 total LDR/HDR configs at 12x12. We follow this [ASTC spec](https://raw.githubusercontent.com/KhronosGroup/DataFormat/refs/heads/main/astc.txt), dated 2/12/2025 (KDFS 1.4.0).

For testing, we have iterated through all ASTC configurations our LDR/HDR encoders use, packed physical ASTC blocks using these configurations, unpacked them using various decoders to texels, and ensured the results are the same. Our ASTC/XUASTC LDR compressor unpacks each candidate block using both this decoder and `tcuAstcUtil.cpp` for verification purposes.

We have also created millions of ASTC blocks filled with random bits, fed them into ARM's decoder and ours in HDR mode at 12x12, and ensured both decoders agree on if the block is correct or not. We also ensured the resulting random blocks decompressed to the exact same texels. To do this, we had to disable NaN/Inf void-extent color checks in our decoder (and Android's).

- Android's "drawElements Quality Program Tester Core": [tcuAstcUtil.cpp](https://chromium.googlesource.com/external/deqp/+/refs/heads/master/framework/common/tcuAstcUtil.cpp)

This is the best (non-ARM) LDR/HDR decoder we've found so far, but it still needed some fixes. `decodeVoidExtentBlock()` doesn't correctly check the reserve bits (at bit positions 10,11) to ensure they are 1, but other software decoders do, which is wrong ("Bits 10 and 11 are reserved and must be 1."). It'll throw an exception on NaN/Inf void-extent colors, which goes against the spec ("In the HDR case, if the color component values are infinity or NaN, this will result in undefined behavior. As usual, this must not lead to an API’s interruption or termination.").

Our variant with minor fixes is [here](https://github.com/BinomialLLC/basis_universal/blob/master/encoder/3rdparty/android_astc_decomp.cpp). We use a forked version for verification vs. our decoder internally. We have fuzzed our fork vs. ARM's decoder and our decoder.

- Google: [astc-codec](https://github.com/google/astc-codec)  
LDR only. Has a couple of known decoding issues (see its github Issues), slow in debug, and archived. Early on we used this for verification purposes, but as the issues piled up we had to move on to `tcuAstcUtil.cpp`.

An unknown variant of this decoder is also in the [Android open source code](https://android.googlesource.com/platform/external/astc-codec/%2B/refs/heads/emu-31-release). It's LDR only and doesn't support sRGB decoding.

- Mesa: [texcompress_astc.cpp](https://gitlab.freedesktop.org/mesa/mesa/-/blob/main/src/util/texcompress_astc.cpp)  
LDR only. As of 3/3/2026, unorm8 and sRGB decompression agrees with ARM's, our decoder and our fork of Android's tcuAstcUtil.cpp. It's MIT, so we'll be integrating this decoder into our encoder in the next major release.

- [oastc](https://github.com/philiptaylor/oastc)  
LDR only. Mesa used this as a base, so Mesa's is likely the latest version.

- [FasTC](https://github.com/GammaUNC/FasTC/blob/master/ASTCEncoder/src/Decompressor.cpp)  
LDR only, only 16-bit per channel output (no srgb/unorm8). We haven't tried it yet.

## Logical to Physical ASTC Block Packers

The opposite functionality (taking a logical ASTC block description and packing a standard ASTC physical block from it) are useful while writing your own encoders or transcoders:

- Binomial: [astc_helpers.h](https://github.com/BinomialLLC/basis_universal/blob/master/transcoder/basisu_astc_helpers.h)  
Includes a logical to physical block packer for LDR/HDR. See function `pack_astc_block()`.

- Intel: [ispc_texcomp](https://github.com/GameTechDev/ISPCTextureCompressor)  
This ASTC encoder includes a working ASTC logical to physical block packer. Note this encoder is archived, and in our analysis has several serious quality issues and only supports up to 8x8 - but it does more or less work. See function `pack_block()` [here](https://github.com/GameTechDev/ISPCTextureCompressor/blob/master/ispc_texcomp/ispc_texcomp_astc.cpp#L374).
