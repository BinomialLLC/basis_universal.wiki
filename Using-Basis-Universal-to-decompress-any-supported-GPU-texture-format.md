The Basis Universal encoder/transcoder libraries contain easy to use functions to unpack the following standard compressed GPU texture formats:

- BC7 - Fully supported, in transcoder .cpp module, see `transcoder/basisu_transcoder_internal.h`, low-level function `basist::bc7u::unpack_bc7()`.
- ASTC - Full specification, any block size, LDR/HDR, logical and physical block packing and unpacking, two low-level decoders: See `transcoder/basisu_astc_helpers.h` or `encoder/3rdparty/android_astc_decomp.h`.
- BC1-5 - Fully supported
- ETC1 - Fully supported
- ETC2 RGB/RGBA8 - Only supports ETC1 for color data (no planar, T/H modes). EAC alpha data is fully supported
- ETC2 EAC R11/RG11 - Fully supported
- PVRTC1 4bpp RGB/RGBA - Fully supported. Decompression has been verified against PVRTexTool's output for correctness.
- PVRTC2 - Limited support. Just the non-interpolated mode our transcoders use.
- ATC RGB/RGBA - Fully supported
- FXT1 - Limited support (just the mode we use)

Before you can unpack textures, be sure to call `basisu_encoder_init()` once at startup.

To unpack individual 4x4 (or 8x4 for FXT1) texel blocks to raw RGBA pixels, use one of these functions declared in `encoder/basisu_gpu_texture.h`:

```
bool unpack_block(texture_format fmt, const void *pBlock, color_rgba *pPixels, bool astc_srgb);
bool unpack_block_hdr(texture_format fmt, const void* pBlock, vec4F* pPixels);
```

This doesn't work on PVRTC1 textures, because the decoder needs access to the surrounding blocks. Alternately, you can create a `basisu::gpu_image` object, then call `gpu_image::unpack()` or `gpu_image::unpack_hdr()`. This works on any supported format, including PVRTC1. 

