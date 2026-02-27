> [!NOTE]
> Page Under Construction

This documentation is up to date as of Basis Universal v2.1.

# Table of Contents 

- [Intro](#intro)
- [Debug Output](#debug-output)
- [Compressor Global Initialization](#compressor-global-initialization)
- [Compressor Library Functionality](#compressor-library-functionality)
  - [`struct basis_compressor_params`](#struct-basis_compressor_params)
    - [`basis_compressor_params` methods and member variables](#basis_compressor_params-methods-and-member-variables)
  - [`class basis_compressor`](#class-basis_compressor)
- [See Also](#see-also)

---

# Intro

The compression library, located in the [encoder](https://github.com/BinomialLLC/basis_universal/tree/master/encoder) subdirectory, defines the types and classes needed to compress .KTX2 or .basis files, given one or more LDR/SDR or HDR images. This document describes the key classes and types needed to directly call the C++ compressor, bypassing our higher level (but less capable) [C compression API](https://github.com/BinomialLLC/basis_universal/wiki/Pure-C-API-Compression). The tradeoff: the C++ API has sharper edges, and is a bit more tricky to use correctly because of all the codecs and file formats we've added to the system over time while also preventing older code from breaking.

Originally, when Basis Universal was released, the compressor wasn't a library but a command line tool with some internal classes (which also happened to be directly callable by others). Over time the compressor has evolved into a separate C++ encoder library (with a C API), but we've kept backwards API compatibility with existing C++ code as much as possible.

The JavaScript emscripten wrapper functions, and the C API (which is used by WASM WASI modules and Python) are both layered on top of this C++ API.

Compression functionality lives in the `basisu` namespace, and transcoder functionality lives in the `basist` namespace. The transcoder module also has some low-level functionality in the `basisu` namespace. The compression library depends on functionality provided by the transcoder module.

Also see the C++ [transcript module API](Transcoder-Module-Definitions-and-Classes) reference. The [compression C API](Pure-C-API-Compression) may also be a useful reference, as it's layered directly on top of this C++ API.

The compression library also includes numerous other useful features, such as a number of fast real-time [analytical GPU texture block encoders](https://github.com/BinomialLLC/basis_universal/wiki/Transcoder-Internals-Analytical-Real-Time-Encoders).

---

# Debug Output

The function `basisu::enable_debug_printf(bool enabled)`, defined in [`transcoder/basisu.h`](https://github.com/BinomialLLC/basis_universal/blob/master/transcoder/basisu.h), globally enables or disabled debug printing to stdout. You can then set the `m_debug` member of the `basis_compressor_params` compression parameter struct to `true` (see below) to see verbose debug output.

Enabling debug output can be very useful for verifying that you've properly initialized the compressor and each codec as expected. This corresponds to the command line tool's `-debug` parameter.

---

# Compressor Global Initialization

**The function `basisu::basisu_encoder_init()` in [`encoder/basisu_enc.h`](https://github.com/BinomialLLC/basis_universal/blob/master/encoder/basisu_enc.h) MUST be called before using any other functions or classes inside the compression library or the transcoder module (`transcoder/basisu_transcoder.cpp`). It must be allowed to complete and return before calling anything else inside the library or the transcoder module.**

This function will also initialize the transcoder by calling `basist::basisu_transcoder_init();`.

This function is globally mutexed (with `std::mutex`).

---

# Compressor Library Functionality

---

## Global macros

These macros, located in [`encoder/basisu_comp.h`](https://github.com/BinomialLLC/basis_universal/blob/master/encoder/basisu_comp.h), define the library's version:

```
#define BASISU_LIB_VERSION 210
#define BASISU_LIB_VERSION_STRING "2.10"
```

---

## `struct basis_compressor_params`

This structure holds all the parameters the compressor and each codec uses. It's located in [`encoder/basisu_comp.h`](https://github.com/BinomialLLC/basis_universal/blob/master/encoder/basisu_comp.h).

This structure is directly manipulated by the command line tool ([basisu_tool.cpp](https://github.com/BinomialLLC/basis_universal/blob/master/basisu_tool.cpp)) while parsing the command line. There's usually a 1:1 correspondence between command line parameters and members of this structure. However, note the command line tool's defaults for some codec parameter may differ from the `basis_compressor_params` member variables.

**Importantly, the `m_pJob_pool` member variable (defined in [`encoder/basisu_enc.h`](https://github.com/BinomialLLC/basis_universal/blob/master/encoder/basisu_enc.h) MUST be set to a pointer to an initialized `job_pool` object, like this:**

```
// num_total_threads is the number of TOTAL threads in the pool, so 1=no extra threads, 2=1 extra thread etc.
job_pool compressor_jpool(num_total_threads); 
comp_params.m_pJob_pool = &compressor_jpool;
```

The compressor will distribute parallel tasks to the supplied custom job pool object, if multithreading (controlled by the `m_multithreading` member variable, which defaults to `true`) is enabled.

---

### `basis_compressor_params` Methods and Member Variables

- `clear()`

Resets all member variables to their initial (construction time) state.

- `set_format_mode(basist::basis_tex_format m)`

This method sets the desired codec and block size: ETC1S, UASTC LDR 4x4, XUASTC LDR 4x4-12x12, etc. It's the preferred way of setting the desired codec. The default is the library's original format, ETC1S.

`basis_tex_format` is documented [here](https://github.com/BinomialLLC/basis_universal/wiki/Transcoder-Module-Definitions-and-Classes#enum-class-basis_tex_format).

- `bool set_format_mode_and_effort(basist::basis_tex_format mode, int effort = -1, bool set_defaults = true)`
- `bool set_format_mode_and_quality_effort(basist::basis_tex_format mode, int quality = -1, int effort = -1, bool set_defaults = true)`

These methods call `set_format_mode()` to set the desired codec format, then optionally set the unified effort [0,10] or quality [1,100] level parameters specific to that codec. They return `true` on success. (Note the quality level can also be set to 0 via this API, which is essentially the same as 1, but it's recommended to only use quality levels [1,100].)

A value of -1 for `quality` or `effort` results in not changing the specified parameter, unless `set_defaults` is `true`. If `effort` and/or `quality` are -1 and `set_defaults` is `true`, the default (construction-time) effort and/or quality level parameters set. 

Note the interpretation of the default setting for quality is codec dependent. For example, for ETC1S it causes the `m_quality_level` member variable to be set to -1, which causes the codec to use manually specified codebook sizes. For other formats it results in no DCT, or no RDO, etc.

These methods are the recommended way to set the codec quality and effort levels, however there are lower level methods available to directly set various codec specific configuration parameters, such as "lambda", directly. This can be particularly useful in HDR, because it's tricky for us to compute a RDO lambda setting useable across a wide range of HDR content.

- `void set_srgb_options(bool srgb_flag)`

This method sets three key member variables related to sRGB vs. linear sampling as a group:

```
m_perceptual = srgb_flag;
m_mip_srgb = srgb_flag;
m_ktx2_and_basis_srgb_transfer_function = srgb_flag;
```

Note: `m_ktx2_and_basis_srgb_transfer_function` used to be named `m_ktx2_srgb_transfer_func` in previous (pre-v2.0) library versions. We changed the default setting to `true` to match `m_perceptual`, so we renamed the method.

This is the recommended way to tell the compressor that the input is sRGB (photographic) or linear content.

`m_perceptual` is interpreted in a codec specific manner. It should be set to `true` if the input is photographic or sRGB content (like a typical image or albedo map), or `false` if the input is not photographic (linear light, such as a normal map) content. This setting defaults to `true`.

`m_perceptual` is used to control sRGB vs. linear resampling when the `m_resample_factor` is not 0.

ETC1S will use a simple perceptual colorspace error metric if `m_perceptual` is `true`. For ETC1S, which setting is best to use may need some experimentation for content which isn't a typical photo or albedo map.

Some codecs, such as UASTC LDR 4x4, ASTC LDR 4x4-12, and XUASTC LDR 4x4-12x12, always internally use plain linear SSE/MSE/PSNR metrics, ignoring this setting.

For UASTC HDR 4x4: If `m_perceptual` is `true` the RGB channel weights are set to (2,3,1), otherwise they are set to (1,1,1). If `m_perceptual` is `true`, it is possible to customize the channel weights directly by setting `m_uastc_hdr_4x4_options.m_r_err_scale` and `m_uastc_hdr_4x4_options.m_g_err_scale` member variables to the desired RG weights (B is always 1.0).

`m_ktx2_and_basis_srgb_transfer_function` controls the transfer function value written into the DFD of the generated .KTX2 file. It defaults to `true`. It most likely should match `m_perceptual`.

In HDR mode this member variable is ignored and the LINEAR transfer function is always written to the KTX2's DFD. A warning message will be printed if `m_ktx2_and_basis_srgb_transfer_function` is `true` in HDR mode.

The ASTC LDR 4x4-12x12 and XUASTC LDR 4x4-12x12 codecs use `m_ktx2_and_basis_srgb_transfer_function` to control how candidate ASTC blocks are decoded (linear vs. sRGB) during compression. **For maximum quality, it's important to match this setting against how the ASTC texture will be decoded by the GPU.**

`m_mip_srgb` controls whether the automatic mipmap generator converts the input from sRGB to linear space before filtering (and then back to sRGB). **Note this parameter defaults to `false` unless set the developer.** It's recommended `m_mip_srgb` match `m_perceptual` (which is why `set_srgb_options()` exists). The command line tool does this automatically unless `-mip_linear` or `-mip_srgb` were specified.

- `basist::basis_texture_type m_tex_type` member variable

Sets the texture type: 2D, 2D texture array, cubemap array, or texture video frames. See the documentation of this enum [here](https://github.com/BinomialLLC/basis_universal/wiki/Transcoder-Module-Definitions-and-Classes#enum-basis_texture_type).

This setting impacts the number of source images expected by the compressor. For example, cubemaps require a multiple of 6 images (one for each face), etc.

- Resampling related parameters

These settings control how the input images are resampled prior to compression. By default there is no resampling.

```
param<int> m_resample_width;
param<int> m_resample_height;
param<float> m_resample_factor;
```

If `m_resample_width` and `m_resample_height` are both > 0, the input images will be resampled to the specified dimensions in texels. If `m_resample_factor` is not 0.0, the input images will be resampled by the specified scaling factor using a box filter. 

In both cases, for LDR/SDR inputs, the `m_perceptual` member variable will control whether or not sRGB to linear conversion will be applied before filtering, and linear to sRGB conversion after filtering.

- `int m_quality_level` member variable

This member variable was previously named `m_etc1s_quality_level`. It was renamed because it's no longer ETC1S specific.

The `m_quality_level` member variable allows the developer to directly set the ETC1S or XUASTC LDR quality levels. It defaults to -1. It's recommended to use the method `set_format_mode_and_quality_effort()` (see above) to set the codec quality level, instead of directly manipulating this member variable.

ETC1S: this parameter ranges from [1,255] or [`BASISU_QUALITY_MIN`, `BASISU_QUALITY_MAX`]. (Note 0 is also a valid ETC1S quality level setting, but for all practical purposes it's the same as 1.) If `m_quality` is -1, manually set codebook sizes (controlled by the `m_etc1s_max_endpoint_clusters` and `m_etc1s_max_selector_clusters` member variables, which both default to 512, 512) will be used instead.

XUASTC LDR: this parameter, which controls the Weight Grid DCT's quantization table, ranges from [1,100]. (Note 0 is also a valid setting, but it'll be the same quality as 1.) If `m_quality` is -1, Weight Grid DCT will be disabled, otherwise it'll be enabled if `m_xuastc_ldr_use_dct` is also enabled. This parameter is a libjpeg-style DCT quality setting, where values 90 or above are very high quality, values 75 or higher are average quality, and lower values are progressively worse quality. Values below ~30 (depending on the content and XUASTC LDR block size) may be unusable without some sort of deblocking.

- `uint32_t m_etc1s_max_endpoint_clusters` and `uint32_t m_etc1s_max_selector_clusters` member variables

ETC1S: These settings directly control the codebook sizes. They are only used when `m_quality_level` is set to -1. The larger the codebook sizes, the higher the overall quality, but the higher the bitrate. Larger codebooks also take longer to unpack before transcoding.

- `m_uastc`, `m_hdr`, `m_hdr_mode`, and `m_xuastc_or_astc_ldr_basis_tex_format` member variables

These legacy member variables control which codec the format uses. *It's highly recommended to call `set_format_mode()` (or `set_format_mode_and_quality_effort()`, etc.) instead of directly manipulating these member variables, which takes care of setting them correctly for you.* 

They exist for backwards API compatibility with older code, which manipulates them directly.

- `m_use_opencl` `bool` member variable

Enables OpenCL usage in ETC1S mode. 

OpenCL usage is only available if the `BASISU_SUPPORT_OPENCL` macro was set to 1 at compile time, and if a OpenCL v1.2 driver is available.

- `std::string m_out_filename` member variable

The output filename. `m_write_output_basis_or_ktx2_files` must be set to `true` to have the compressor write output files to disk.

- 'm_multithreading' `bool` member variable

If `true`, the ETC1S codec will use multiple threads. The other codecs always distribute their work into the passed in job pool as tasks (see above). The job pool always has at least one thread (the calling thread). The job pool object can be configured to use only a single thread, or multiple threads.

- `m_compute_stats` and `m_print_stats` `bool` member variables

These member variables control codec statistic computation and display.

- `m_read_source_images` `bool` member variable

If `true`, input image files (in any of the supported image file or .DDS format) will be read using filenames in the `m_source_filenames` and `m_source_alpha_filenames` arrays. 

Otherwise, the inputs are assumed to be directly in the `m_source_images`, `m_source_images_hdr`, `m_source_mipmap_images`, and `m_source_mipmap_images_hdr` arrays.

- `basisu::vector<std::string> m_source_filenames` and `basisu::vector<std::string> m_source_alpha_filenames` member variables

The input filenames to process. `m_read_source_images` must be `true` to read images from files.

- `basisu::vector<image> m_source_images` and `basisu::vector<imagef> m_source_images_hdr` member variables

The source images to process. Note the compressor only accepts all-LDR or all-HDR input images (i.e. you can't mix LDR and HDR inputs).

- `basisu::vector< basisu::vector<image> > m_source_mipmap_images` and `basisu::vector< basisu::vector<imagef> > m_source_mipmap_images_hdr` member variables

The optional source mipmaps to process. These member variables allow the developer to bypass the automatic mipmap generator.

- `m_y_flip` `bool` member variable

If `true` each source image will be flipped on the Y axis, which is useful for API's such as WebGL/OpenGL.

- `m_status_output` `bool` member variable

If `true`, codec status output will be printed to stdout.

- `m_debug` `bool` member variable

If `true`, low-level codec debug information will be printed to stdout.

- `m_debug_images` `bool` member variable

If `true`, low-level codec specific debug images will be written to disk, typically as .PNG or .EXR files. (This slows compression.)

- `m_write_output_basis_or_ktx2_files` `bool` member variable. The default is `false`.

The output filename is controlled by `m_out_filename`.

If `true` an output file will be written to disk. 

- `m_check_for_alpha` and `m_force_alpha` `bool` member variables

These parameters control how the compressor decides if the input image(s) have alpha channels or not. For ETC1S, if the input is determined (or force) to have alpha, the output will contain alpha slices.

If `m_check_for_alpha` is `true`, the alpha channels of each source image are checked for any values < 255, and if so the input is assumed to have alpha.

If `m_force_alpha` is `true`, it's assumed the input always has alpha. It defaults to `false`.

- `uint8_t m_swizzle[4]` member variable

This array allows the developer to swizzle the input channels before compression. It defaults to (0,1,2,3). 

- `m_renormalize` `bool` member variable

Treats the input LDR image as a tangent space normal map. If `true` the input texels of all input images will be renormalized to approximately unit length. See the `image::renormalize_normal_map()` method for details on exactly how this is done.

- Mipmap generation: Controlled by the `m_mip_gen` `bool` member variable

The following parameters control the automatic mipmap generator:

```
// mipmap generation parameters
bool_param<false> m_mip_gen;
param<float> m_mip_scale;
std::string m_mip_filter;
bool_param<false> m_mip_srgb;
bool_param<true> m_mip_premultiplied; // not currently supported, but you can filter the mipmaps yourself and pass them in as .DDS or into member variables
bool_param<false> m_mip_renormalize; 
bool_param<true> m_mip_wrapping;
bool_param<true> m_mip_fast;
param<int> m_mip_smallest_dimension;
```

If `m_mip_gen` is `true` the automatic mipmap generator is enabled, and the other "mip" related settings control its behavior. It defaults to `false`.

`m_mip_smallest_dimension` defaults to 1 texel.

- `basist::ktx2_supercompression m_ktx2_uastc_supercompression` member variable

Sets the type of KTX2 supercompression to apply for those codecs which support it: UASTC LDR 4x4, UASTC HDR 4x4, ASTC HDR 6x6, and ASTC LDR 4x4-12x12. 

Set to `basist::KTX2_SS_ZSTANDARD` or `basist::KTX2_SS_NONE` (the default).

- `basist::ktx2_transcoder::key_value_vec m_ktx2_key_values` member variable

This member variable allows the developer to insert custom key-value entries into the output KTX2 file.

- `param<int> m_ktx2_zstd_supercompression_level` member variable

Sets the KTX2 Zstd supercompression level. The default Zstd level is 6. (See the Zstd documentation for more information.)

---

## `class basis_compressor`

This class compresses one or more source images (specified via filenames or directly as 32-bpp RGBA or float images in memory) to a .basis or .KTX2 file. It's located in [`encoder/basisu_comp.h`](https://github.com/BinomialLLC/basis_universal/blob/master/encoder/basisu_comp.h).

Here are the primary methods used for compression:

- `bool init(const basis_compressor_params &params)`

Initializes the compressor with the specified parameter structure. Returns `true` on success, or `false` on failure.

Note it should be possible to call `init()` multiple times with different inputs, but this scenario isn't well tested yet. Ideally, create one `basis_compressor` object, compress, then delete it.

- `error_code process()` 

Valid to call after a successful call to `init()`. Compresses the input to .basis and optionally .KTX2.

Returns `cECSuccess`, one of these error codes:

```
enum error_code
{
  cECSuccess = 0,
  cECFailedInitializing,
  cECFailedReadingSourceImages,
  cECFailedValidating,
  cECFailedEncodeUASTC,
  cECFailedFrontEnd,
  cECFailedFontendExtract,
  cECFailedBackend,
  cECFailedCreateBasisFile,
  cECFailedWritingOutput,
  cECFailedUASTCRDOPostProcess,
  cECFailedCreateKTX2File,
  cECFailedInvalidParameters
};
```

- `const uint8_vec &get_output_basis_file()`

Returns a reference to a `uint8_t` dynamic array containing the output .basis file data, which is always valid if `process()` succeeds.

- `const uint8_vec& get_output_ktx2_file()`

Returns a reference to a `uint8_t` dynamic array containing the output .KTX2 file data, which is valid if `process()` succeeds and KTX2 output file generation was enabled by setting the `m_create_ktx2_file` parameter to `true`.

# See Also

- [Transcoder Module Definitions and Classes](https://github.com/BinomialLLC/basis_universal/wiki/Transcoder-Module-Definitions-and-Classes)
