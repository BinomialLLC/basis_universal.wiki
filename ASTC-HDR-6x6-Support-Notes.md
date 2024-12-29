As of Dec. 2024, the system now supports encoding to, and transcoding from, two additional formats. The first is 100% standard [ASTC](https://www.khronos.org/opengl/wiki/ASTC_Texture_Compression) HDR 6x6 (3.56 bits/pixel or texel, RGB only), and the second is a custom variable block size compressed intermediate format that is rapidly transcodable to ASTC HDR 6x6. Both formats can be rapidly transcoded to [BC6H](https://learn.microsoft.com/en-us/windows/win32/direct3d11/bc6h-format), or to a variety of uncompressed pixel formats for GPU devices or API's that don't support ASTC HDR.

Our ASTC 6x6 HDR encoder was designed to handle a wide range of HDR/LDR photographic content. It goes to great lengths to reduce block artifacts, and has been extensively tested on a wide range of positive half-float HDR and upconverted LDR/SDR content. It's not just a texture compressor, but a high quality LDR/HDR photo compressor.

The two new formats:

- `basis_tex_format::cASTC_HDR_6x6`: 100% standard [ASTC](https://en.wikipedia.org/wiki/Adaptive_scalable_texture_compression) HDR 6x6 (3.56 bits/texel), with or without RDO (Rate-distortion optimization). RDO support in this mode is fairly basic at the moment, as most of our implementation effort was focused on the custom intermediate format. Only RGB inputs are currently supported (ASTC HDR 6x6 supports alpha, but BC6H doesn't.)

- `basis_tex_format::cASTC_HDR_6x6_INTERMEDIATE`: A custom compressed intermediate format which can achieve smaller bitrates (roughly 1.2-3 bits/texel). Internally, this custom variable block size format is designed to be rapidly transcodable to the fixed block size ASTC 6x6 HDR format. It is approximately 20% smaller than an equivalent ASTC HDR 6x6 encoding followed by LZMA.

The compressor can write both .basis and .KTX2 files in these two texture formats. 

### Transcoder GPU Texture/Pixel Format Support

The transcoder can output the following GPU texture or pixel formats from either type of ASTC 6x6 HDR texture file (standard of intermediate):

- ASTC HDR 6x6 (3.56 bits/texel): RGB only.
- BC6H (8 bits/texel) - Real time transcoded/encoded. The `basisu_decode_flags::cDecodeFlagsHighQuality` decode flag controls max BC6H quality (1 or 2 subsets).
- RGB half float (48 bits/texel)
- RGBA half float (64 bits/texel, A is always 1.0)
- [RGB9E5](https://registry.khronos.org/OpenGL/extensions/EXT/EXT_texture_compression_astc_decode_mode.txt) (32 bits/texel)

### basisu command line tool options 

Note these map directly to low-level codec configuration settings in `basis_compressor_params` (in `encoder/basisu_comp.h`):

- `-hdr_6x6` or `-hdr_6x6i`: Sets the codec to 6x6 HDR or 6x6 HDR intermediate mode, at the default comp level (2).
Both LDR/SDR and HDR input images can be compressed to 6x6 HDR. For LDR/SDR inputs, the image will be upconverted to HDR first.

Note the "comp level" setting controls the quality vs. encoding speed tradeoff, which is not to be confused with "lambda", which is the bitrate (file size) vs. quality tradeoff.

- `-lambda X`: Controls the bitrate vs. quality (distortion) tradeoff (Lagrangian multiplier). If X=0 (the default), the compressor optimizes for lowest quality. Higher values of X progressively lower quality, but reduce bitrate. 

For HDR inputs, lambda values between 100-3,000 or so work well. For LDR/SDR inputs, values from 500-50,000 work well.

- `-hdr_6x6_level X` or `hdr_6x6i_level X`: Sets the codec to 6x6 or 6x6 intermediate mode, at the specified comp level X, where X ranges from [0,12]. The comp level X controls the quality vs. encoding speed tradeoff, where 0=fastest, but lowest quality, and higher levels increase the quality but lower encoding speed. Comp level 12 is exhaustive and impractically/extremely slow. 

- `-rec_2020`: The input image is in the Rec. 2020 color gamut, vs. the default Rec. 709. This setting controls how the input image is internally transformed into the delta E [ICtCp colorspace](https://en.wikipedia.org/wiki/ICtCp) (or see [here](https://www.portrait.com/resource-center/ictcp-color-difference-metric/)). 

- `-hdr_6x6_jnd X`: Enabled Just Noticeable Difference (JND) mode during rate-distortion optimization, for potentially high compression gains. Good values for X to try are .5-2.0. Works best on LDR/SDR inputs. If set too high, noticeable noise can be introduced into smooth image areas. Disabled by default. 

- `-hdr_ldr_no_srgb_to_linear` and `-hdr_ldr_upconversion_nit_multiplier X`: These settings control the LDR/SDR to HDR upconverter. -hdr_ldr_no_srgb_to_linear disables sRGB to linear conversion (i.e. it's assumed the input LDR input is already in linear light), and -hdr_ldr_upconversion_nit_multiplier X controls how the normalized [0,1] linear RGB values are converted to luminance in [nits](https://en.wikipedia.org/wiki/Luminance) (candelas per sq. meter). The default multiplier is 100 nits. (Typical SDR monitors range from 80-100 nits. Some systems/API's use a multiplier of 80 nits.)

- Other misc. low-level parameters:

`-hdr_6x6_comp_levels X Y` or `-hdr_6x6i_comp_levels X Y`: Directly sets the low-level 6x6 HDR codec's base and maximum internal compression vs. encoding speed levels, where X and Y range from [0,4]. Use instead of -hdr_6x6_level or -hdr_6x6i_level.

`-hdr_6x6_brute_force_pats`, `-hdr_6x6_extra_pats`: Controls how partition patterns are chosen.
