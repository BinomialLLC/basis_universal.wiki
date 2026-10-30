The current release is v2.5, and the next v2.6 release is in the planning stages. We'll be heavily optimizing XUASTC LDR in various ways: higher compression ratios on natural imagery/photographic content, and various decompression/transcoding optimizations.

## Release Notes

### 10/30/2026: PVRTC1 small mipmap levels fixed; DDS writer fixes

* PVRTC1 4bpp textures are at least 2x2 blocks (8x8 texels): GL sizes them as `(max(width, 8) * max(height, 8) * 4 + 7) / 8`, and PowerVR's decoders (the PowerVR SDK's `PVRTDecompress`, and PVRTexTool) decode levels smaller than 8x8 as that 2x2-block grid. The transcoders only wrote the level's own `ceil(width/4) x ceil(height/4)` blocks, so the remaining blocks (zeroed by `.basis`, left unwritten by KTX2 and the low-level transcoders) blended into the image, and an 8x4 level's second block landed in the wrong place. Every mip chain down to 1x1 has at least 3 such levels.
* The transcoders now fill the 2x2-block minimum for levels smaller than 8x8, by tiling the level's own blocks in PVRTC1's swizzled order. Decoding that gives exactly the image the transcoder computed. This applies to the .basis, .KTX2 and .DDS `transcode_image_level()` functions, the low-level `transcode_image()` functions (ETC1S, UASTC LDR 4x4, XUASTC/ASTC LDR, XUBC7), and `basisu_transcoder::transcode_slice()`, whenever the output buffer is at least `basis_compute_transcoded_image_size_in_bytes()`. A buffer of only the level's own blocks is still accepted and gets only those blocks, as do the low-level transcoders' `transcode_slice()` functions, which take no buffer size. Levels of 8x8 and larger are unchanged.
* API note: for PVRTC1 levels smaller than 8x8, the output buffer size you pass now determines how much is written (up to the GL size). Always pass the buffer's real size; don't pass "bytes remaining" in a larger buffer holding a tightly packed mip chain, or the fill will overwrite the following levels. Documented on the `transcode_image_level()` and `transcode_slice()` functions in `basisu_transcoder.h`.
* basisu's PVRTC1 decoder (`pvrtc4_image`) now decodes small levels as the 2x2-block grid like PowerVR's decoder, and `gpu_image` holds GL-sized PVRTC1 levels. Decoded pixels for basisu's own output are unchanged. PVRTC1 `.KTX` (KTX1) files written by `basisu` now store levels smaller than 8x8 at GL's 32-byte minimum (previously 8 or 16 bytes, which GL rejects).
* `basisu_transcoder::transcode_slice()` no longer rejects PVRTC1 output from XUASTC/ASTC LDR sources with blocks larger than 4x4 (its power-of-2 check used the source block counts).
* WebGL: the low-level wrappers (`LowLevelETC1SImageTranscoder.transcodeImage()`, `transcodeUASTCImage()`, `transcodeUASTCImage2()`) now validate the dimensions, block counts, row pitch and row count passed from JS the way `.basis` slice descriptors are checked (dimensions 1-16384, block counts consistent with them), and require the output to fit the JS array. Inconsistent values previously could crash the module with an out-of-bounds write.
* Verified against PowerVR's `PVRTDecompress` and PVRTexTool 5.7: every level, including 8x4/4x2/2x1/1x1, decodes identically to basisu's decoder. Also ASAN/UBSAN tested with exact-size output buffers.
* DDS writer (vendored tinydds): 1x1 and Nx1 textures are now written with DX10 `resourceDimension` `TEXTURE2D`. 1x1 was written as 0 (unknown) and Nx1 as `TEXTURE1D`, neither of which basisu's own DDS reader, DirectXTex or DirectXTK accept as 2D.
* DDS writer: the DX10 header's `arraySize` is now 1 for a plain texture or a single cubemap (was 0). Microsoft's DirectXTK `DDSTextureLoader` (D3D11 and D3D12) rejects `arraySize` 0, so it couldn't load any single-slice DDS basisu wrote.
* DDS input: 1x1 and Nx1 2D .DDS files now load as encoder input (tinydds' `TinyDDS_Is1D/Is2D/Is3D` now use the DX10 `resourceDimension`), and `-tinydds_info` no longer reports them as 1D or plain textures as arrays.
* Rebuilt: the single-file transcoder in `contrib/previewers/lib`, the WebGL (Emscripten) and WASI WASM modules, and the Python modules (Linux `.so` and Windows `.pyd`).
* PVRTC1 RGBA from XUASTC and XUBC7 sources without alpha now uses the RGB encoder, matching .basis; KTX2 output bytes change slightly for those files. Plain ASTC LDR is unchanged, so alpha from third-party ASTC KTX2 files is kept.


### 10/23/2026: Now using the Wuffs library for fast, secure image loading

* .PNG, .TGA, .QOI and .JPG/.JPEG now load with [Wuffs](https://github.com/google/wuffs) v0.4 (Apache-2.0, vendored unmodified in `encoder/3rdparty`)
* On by default: `BASISU_USE_WUFFS_LDR_LOADER=1`. Set it to 0 to use the older loaders (pvpngreader, jpgd, `read_tga()`, qoi.h), still in the source
* Wuffs' results are final: no fallback to the older loaders
* Only those 4 LDR formats changed; .DDS, .EXR, .HDR, .basis and .KTX2 reading are unchanged
* qoi.h is now only used to write .QOI files
* Images over 16384 in either dimension are rejected before any allocation (the older PNG/JPEG loaders allowed 32768)
* Wuffs' work buffer is capped at 1 GiB + 64 KiB (`BASISU_WUFFS_LDR_MAX_WORKBUF_BYTES`), which rejects some very large progressive JPEGs (above ~15.4K^2 for 4:2:0) and 16-bit PNGs (above ~13.4K^2 RGB, ~11.6K^2 RGBA)
* JPEG pixels now match libjpeg-turbo, so encodes from JPEG sources change slightly
* Not loadable with Wuffs: JPEGs with 16-bit quantization tables, truncated JPEGs or JPEGs without an EOI marker, PNGs with extra data after the zlib stream, RLE TGAs whose runs cross rows, and a few unusual TGA headers
* PNG colour-key (tRNS) transparent pixels now load as (0,0,0,0); alpha is unchanged
* APNG: if the default image is hidden, the first animation frame is loaded
* Large PNGs use about 2x the peak memory of the older loader
* `basisu -info` on .PNG now prints dimensions only, and fails (`EXIT_FAILURE`) for images over the 16384 limit
* Containers: `try_resize()` and other nofail allocations no longer assert in Debug builds when an allocation fails

### 9/4/2026: ETC1S Chroma Artifact Filtering
This feature was added in early 2025, but we apart from a small Release Note we haven't documented it much. See the post [here](https://richg42.blogspot.com/2026/09/etc1s-chroma-artifact-filtering-example.html) for example images.

### 7/18/2026: KTX2 transcoder related fixes
- KTX2: overflow-safe range checks and input bounds in `ktx2_transcoder::init()`
- previewers: regenerate single-file transcoder with KTX2/Zstd enabled (in contrib/single_file_transcoder)
- single file transcoder is created with KTX2/Zstd support now
- rebuilt artifacts

### 7/1/2026: 2.5 merge to public repo
- Optimized our original ASTC LDR/XUASTC LDR encoder: up to ~2x faster in WASM at higher avg. quality
- Increased avg. quality on largest block sizes by ~0.3-1 dB in our original encoder by refining the analytical error estimation equations
- Added an entirely new ASTC LDR/XUASTC LDR encoder: "astcf", which is substantially faster than our first encoder. It supports all 14 block sizes, single/dual planes, 2-3 subsets. This encoder uses different techniques (such as the pseudoinverse method for weight grid downsampling) than our first encoder, and has very high single subset quality. This encoder has a purposely different artifact profile vs. the original encoder.
- Both ASTC/XUASTC encoders can now be combined together for even higher combined quality, or used individually. At the default and higher effort levels, on large block sizes, we combine together both of our ASTC/XUASTC encoders for higher quality.
- Added in-loop deblocking, which defaults to enabled for 10x8 or larger block sizes. The standardized reconstruction operator can be implemented in a simple GPU pixel shader (1+4 samples) or on the CPU during transcoding.
- CPU and GPU shader deblocking support added to .KTX2/.DDS Studio WASM/WebGL tool.
- Added deblocking filter ID KTX2 key-value field, which specifies which deblocking filter should be applied.
- ASTC/XUASTC encoder uses global optimization (Stochastic Coordinate Descent - SCD) when deblocking is enabled to optimize the output blocks taking into account the deblocking filter. SCD options are tunable in the UI or via the command line tool.
- Many ASTC/XUASTC encoder memory optimizations.
- UI tool now supports using the browser to load image files. It now supports (in addition to the previous .JPEG and .PNG) .WebP, .AVIF, .GIF, .BMP, .TIFF, .HEIC, .HEIF, .JXL (depending on browser support).
- C++ Emscripten wrappers now support loading .QOI format images, now supports transcoding from .DDS, encoding .DDS, and exporting from .KTX2 to .DDS
- The ASTC/XUASTC/XUBC7 encoders now default to perceptually tuned colorspace weights (9,11,1,11) for higher perceptual quality on sRGB photos. Encoder profiles can set the weights to linear for other texture types such as normal maps.
- Added GPU pixel shader deblocking WebGL, Python OpenGL and native OpenGL samples. Tested on OSX (M1), Linux (Ubuntu WSL2), and Windows x64, Windows ARM (Snapdragon X Elite), and various tablets/phones.
- Added BC7 to ASTC LDR 4x4 latent to latent transcoder: if the BC7 2/3 subset pattern isn't ASTC compatible, we fall back to a real-time encoder
- Now uses real-time ASTC encoding when the block size is 4x4 and the effort=0 (internally uses our bc7f real time encoder which is transcoded to ASTC LDR 4x4)
- LDR .KTX2 files can now be exported to Microsoft .DDS files. Supports cubemaps, texture arrays, mipmapping, and a variety of target formats: BC1-7, uncompressed etc.
- Transcoder now supports reading and transcoding LDR .DDS files in a variety of source formats (BC1-7, many uncompressed formats) to all of our supported LDR GPU texture formats (BC1-7, ASTC LDR 4x4, ETC1, ETC2, uncompressed, PVRTC1 etc.) - supports cubemaps, texture arrays, mipmapping, DX9 or DX10 files. Basis Universal now speaks the dominant native GPU texture container used by a huge amount of existing tooling.
- Encoder library, the command line tool, and the UI now supports creating standard Microsoft .DDS files in a variety of formats. .DDS files can be loaded and viewed using a variety of popular applications/tools (RenderDoc, Paint Shop Pro, Windows Explorer etc.)
- Ported our high quality bc7e.ispc encoder to standard portable C++ ("bc7e_scalar"), which is now available for creating .DDS files or for XUBC7.
- WebGL KTX2 testbed renamed to "Basis Universal .KTX2/.DDS Studio v2.50", UI updated, .DDS exporting, creating, and transcoding support added, channel weights added, encoding now occurs on a worker thread by default to avoid locking up the browser page. Some older versions of Safari have known WASM threading problems, so we've added a warning to the user to upgrade.
- XUBC7 codec (absolute and residual DCT, universal) added to encoder, transcoder, Emscripten wrappers, UI, command line tool. Reuses a lot of XUASTC code so the transcoder impact was minimal. Supports lossless or lossy BC7 supercompression, transcodes near-losslessly to ASTC LDR 4x4 and other GPU texture formats.
- .basis files now support ktx2-style key-value fields (file format is backwards compatible, i.e. no file format changes as we had this featured planned)
- Command line tool now supports the "-test_codecs" option, which tests all codecs at a variety of settings and reports regressions
- Added Visual Studio .natvis files so our custom containers can be previewed by the debugger in watch windows
- Bug fixes: tinyexr (UBSAN fixes - shifting), pvpngreader (found via AI audit)
- basisu command line tool command line parsing improvements, AI audit
- BC1-5 encoders ported to SIMD using cppspmd via a mostly automated conversion, however not currently used and may be removed.
- Forked astcenc, added per-block candidate generation and XUASTC LDR support. The encoder can be optionally compiled with astcenc support, and it can be combined with our existing ASTC encoders for even higher quality. May release this in the future as time permits.
- Added PSNR-HVSM support

### 3/20/2026
- Modified our fork of the [tinydds](https://github.com/DeanoC/tiny_dds/) library so it writes .DDS files with the correct flags, so [dds-ktx](https://github.com/septag/dds-ktx) can view our .DDS files (as long as they are divisible by 4, which is a [Direct3D limitation](https://learn.microsoft.com/en-us/windows/win32/direct3d10/d3d10-graphics-programming-guide-resources-block-compression)).
- Modified emscripten WASM encoder so its compiled with a max Memory64/WASM64 heap size of 15GB. Max WASM64 texture size for compression is 16 megatexels (which currently requires a lot of RAM for XUASTC).
- WebGL .KTX2 encoding/transcoding testbed increased to v2.19

### 3/18/2026: WebGL .KTX2 GPU Texture Encoding/Transcoding Testbed updated to v2.18
- Left mouse button now scrolls around the texture display pane.
- Mouse wheel zooms in/out the texture display
- Added View R,G,B buttons
- Added "Save Framebuffer as PNG" checkbox (useful for hardware GPU texture decoder testing)

### 3/10/2026: Upcoming v2.20 release being tested
This release will support arbitrary textual or binary key-value data in .basis files, bringing the container format up to parity with .ktx2. We left this planned ability in the original file format, so we're able to add this capability without breaking file format compatibility in any way. Older transcoders will be able to consume files with key-values fields - they'll just ignore the data.

### 3/8/2026: [KTX-Software-Binomial-Fork](https://github.com/BinomialLLC/KTX-Software-Binomial-Fork/) created
We are fixing key KTX-Software codec parameter integration bugs in this fork, back porting security fixes from v2.1 to v1.6, and then integrating basisu v2.1 with our ASTC LDR 4x4-12x12, ASTC HDR 6x6 and XUASTC LDR codecs into this fork. 

### 3/3/2026: WebGL .KTX2 GPU Texture Encoding/Transcoding Testbed updated to v2.14

[KTX2 viewer/compression testbed](https://subquantumtech.com/xu/ktx2_encode_test/) sample updated:
- "Encoding please wait" modal dialog is now just a small dialog with no screen dimming
- Minor UI improvements

### 3/2/2026: WebGL .KTX2 GPU Texture Encoding/Transcoding Testbed updated to v2.11

[KTX2 viewer/compression testbed](https://subquantumtech.com/xu/ktx2_encode_test/) sample updated:
- Codec options/controls and WebGL canvas panes are now independently scrollable
- Added zooming
- Bilinear filtering checkbox
- Mipmap level selection
- Texture array selection
- Cubemap face selection
- Most mipmap generator options now exposed

LDR and HDR texture video files can now be examined using the viewer, now. We've tested it up to ~1900 frames of 1920 XUASTC LDR video at 8x8 and 12x12. Note scrubbing ETC1S texture video files may show block artifacts because of directly seeking to individual P-frames, which we'll fix in a future update.

At this point the KTX2 WebGL testbed is now a full viewer for our KTX2 files. (Just drag and drop or select a .KTX2 file to view it.) The major remaining constraint are WASM/WASM64 memory limits (which limit the maximum texture or image we can compress using XUASTC LDR), which we'll be working on reducing in our next major release.

### 2/28/2026: KTX2 header parser potential overflow fix

- The KTX2 DFD and KVD offset/length checks were [upgraded to 64-bits](https://github.com/BinomialLLC/basis_universal/commit/58e3afbabae592e97e6a736e0908c03bc7a4dd4f). Thanks to k1rnt for the report.

### 2/24/2026: v2.1 release: KTX-Software (KTX2 file format) compatibility changes for UASTC HDR 4x4, UASTC HDR 6x6i, and XUASTC LDR formats

This update impacts the UASTC HDR 4x4, UASTC HDR 6x6i, and XUASTC LDR formats. New UASTC HDR 6x6i and XUASTC LDR KTX2 files written using basisu v2.1 can't be loaded using v2.0, however we've kept full backwards compatibility with all of our previously written KTX2 files in v2.1. The v2.1 transcoder/introspection API's transparently supports the KTX2 headers and supercompressed data written by v1.6 and v2.0. This is part of our effort to be compatible with Khronos's KTX2 specification.

- Updated our wiki reference page [KTX2 File Format Support Technical Details](https://github.com/BinomialLLC/basis_universal/wiki/KTX2-File-Format-Support-Technical-Details).
- KTX-Software's "info" command validates all of our new codecs now, except for XUASTC LDR (which is expected as KTX-Software is using basisu v1.6). Note we had to make some fixes for "extract" to work, see the [PR in their repo here](https://github.com/KhronosGroup/KTX-Software/issues/1134). (Work is ongoing to make extract work with ASTC HDR and our HDR formats.)
- Our KTX2 DFD `bytesPlane0` fields should match KTX-Software's now. (We don't read these fields, but other software might.)
- We're now using new KTX2 supercompression ID values:

```
KTX2_SS_UASTC_HDR_6x6I = 4, // UASTC HDR 6x6i (picked by Khronos, in KTX-Software as of 2/19/2026)
KTX2_SS_XUASTC_LDR = 5 // XUASTC LDR 4x4-12x12 (not in KTX-Software yet as of 2/19/2026)
```

- UASTC HDR 6x6i/ASTC HDR 6x6 encoder now accepts a `m_write_basisu_1_6_compatible_files` parameter, which defaults to true.
- bc6hf encoder's smooth block path (`assign_weights_simple_4()`) updated to handle inputs with texels close to MAX_HALF_FLOAT. Found via more fuzz testing.
- Adding command line options to basisu tool so it can write either v2.0 or v1.6 compatible UASTC HDR 6x6i files: `-hdr_6x6i_16_compatibility` and `-hdr_6x6i_20_compatibility`. The default is now v1.6 for compatibility with KTX-Software, which is still using v1.6 (a snapshot around Nov./Dec. of last year).
- Updating WebGL KTX2 testbed to v2.1 so for ASTC formats it automatically switches between sRGB or linear internal formats for the created texture. After sampling from sRGB textures it by default converts from linear back to sRGB for display in the pixel shader.
- Compressor now always writes the `KTXmapRange` key-value field to the output KTX2 file. This is a 8 byte structure with two floats (scale and offset) which a pixel shader can use to recover the original range of the input .EXR/.HDR file. It defaults to scale=1, offset=0. scale will be set to something other than 1.0 if our .EXR/.HDR loader had to rescale the input RGB values so they can be represented as half floats (or really, within ASTC HDR which is a bit more constrained).
- Updating the DFD written for alpha channel ETC1S files so it passes validation using KTX-Software's "info" command (planeBytes was 8,0,0,0 not 8,8,0,0).

### 2/19/2026: KTX2 compatibility work
- We've begun modifying the encoder and transcoder to be compatible with [KTX-Software](https://github.com/KhronosGroup/KTX-Software). This primarily impacts UASTC HDR 6x6i and XUASTC LDR files. They've made some minor changes to the header and the supercompression structs used for seeking (but not the codec format itself, which remains unchanged). We will be keeping full backwards compatibility with all of our older written KTX2 files, and the standard files. We'll be releasing these changes in the v2.1 release near the end of Feb. 2026.

### 2/19/2026: Bug fix to v1.6 transcoder initialization (already fixed in repo/v2.0)

- In transcoder/basisu_transcoder.cpp, function `basisu_transcoder_init()`, there is a call to `astc_helpers::init_tables(false)` (line ~2044). This should be `true`, or transcoding UASTC HDR 6x6i could fail accessing an empty ASTC rank table, if the transcoder module is compiled and used alone without the encoder present. (The encoder does call `astc_helpers::init_tables(true)`, which hid the problem.) Alternatively, you can call `astc_helpers::init_tables(true)` after initializing the transcoder. (We intended this fix to be backported to the v1.6 repo while it was live, but it somehow got lost in the rush to v2.0.) This issue was fixed in the initial v2.0 release. (Thanks to Khronos for the report.)

### 2/10/2026: Added [Shader deblocking OpenGL sample](https://github.com/BinomialLLC/basis_universal/blob/master/shader_deblocking_glfw/README.md)

### 2/4/2026: Minor additions
- Added "khronos/CMakeLists.txt" file, specifically for isolated [KTX-Software](https://github.com/KhronosGroup/KTX-Software) build usage
- Added [KTX2 File Format Support Technical Details](https://github.com/BinomialLLC/basis_universal/wiki/KTX2-File-Format-Support-Technical-Details) document
- Added [XUASTC LDR](https://github.com/BinomialLLC/basis_universal/wiki/XUASTC-LDR) specification documents updated
- Added [JPEG for ASTC](https://github.com/BinomialLLC/basis_universal/wiki/JPEG-for-ASTC) document
- Added [GPU Textures as Derived (Compiled) Data](https://github.com/BinomialLLC/basis_universal/wiki/GPU-Textures-as-Derived-(Compiled)-Data) document

### 1/19/2026 - v2.0 released: full ASTC LDR support, XUASTC LDR, new fully analytical real-time BC7 and ETC1 block encoders, WASM WASI executables/modules, WASM64 support, early Python support
- WASM64 is now optionally supported for web use, CMakeLists.txt file cleaned up for WebGL builds.
- Main CMakeLists.txt file: options now begin with `BASISU_` prefixes, but the previous options should still work (with warnings)
- Added Python support for encoding/transcoding
- Encoder, WebGL encoder wrappers, WebGL KTX2 testbed, and the basisu command line tool now fully supports unified and simplified `-quality` [1,100] and `-effort` [0,10] options. These unified/high level settings will be automatically converted to low-level codec-specific options. (The older codec-specific quality/effort related options still work as before.)
- Secure [WASM WASI](https://wasi.dev/) executables are now supported, either single or multi-threaded, tested with [wasmtime](https://wasmtime.dev/) under Linux and Windows so far
- Added full ASTC LDR support (`-ldr_4x4` or `-astc_ldr_4x4` etc. command line options), supports all standard ASTC block sizes, with fast transcoding to all other LDR texture formats.
- Added XUASTC LDR support (supercompressed ASTC with Weight Grid DCT, `-ldr_4x4i` or `-xuastc_ldr_4x4` etc. command line options), supports all standard ASTC block sizes, arithmetic, Zstd profiles, and hybrid entropy profiles, with optional real-time deblocking when transcoding to BC7
- UASTC 6x6 HDR: Encoder currently only outputs files that are compatible with v2.0 of the library, however older format files are still completely supported for decoding/transcoding (we may change this to also support generating older format files if there's any interest)
- KTX2 WebGL testbed updated to support ASTC and XUASTC LDR at all block sizes, UI improvements, direct loading/viewing of already compressed KTX2 files, optional WASM64 support
- Added bc7f and etc1f: very high speed full-featured analytical BC7 and ETC1 encoders. These encoders are significantly faster than other SIMD encoders, including our own previous SIMD encoders such as bc7e.ispc. bc7f supports the entire BC7 texture format (RGB or RGBA, all modes/all features/all component swizzles).
- Other changes: basisu tool help text updated/cleanup, more CMakeLists.txt improves/fixes/cleanup, gcc/clang compiler warnings fixed, APIs and enums updated to support ASTC LDR/XUASTC LDR, `basis_compress()` API updated to support unified effort/quality levels.
- Added a pure C API to the encoder/transcoder libraries, see `example_capi`. The pure C API is used for WASM WASI modules and Python support (note the C API is completely independent of Python).
- Zstd library updated to latest version
- Checked in before v2.0 release, in Nov. 2025: Added LDR/HDR compression fuzzing, by feeding random synthetic test signals into all compressors (in addition to our transcoder fuzzing). Fixed a rare 1-bit overflow edge case in the ETC1S encoder's error function (that wouldn't cause any hard errors or failures - just slightly lower PSNR). Fixed an overflow issue in the ASTC HDR 6x6/UASTC HDR 6x6 intermediate encoder.
- See above: Bug fix to v1.6 transcoder initialization in `basisu_transcoder_init()`

### 10/17/2025 - upcoming release note
- The next major update (scheduled in early 2026) will likely be making a slight quality improvement to the UASTC 6x6 HDR transcoder (specifically, a minor fix to how 2x2 weight grids, used when lambda is higher than 0, are upsampled to 4x4). We're going to rev the UASTC 6x6 HDR file format, but keep backwards compatibility with files compressed with older versions of the transcoder library.

### 9/5/2025 release note
- Fixed super rare issue in the thread pool class in encoder/basisu_enc.cpp, class `job_pool::job_thread` that could cause the thread pool's destructor to wait forever. Over many years of testing on a variety of machines (and in WASM) this code was fine, but with latest MSVC the problem showed up. Also made the main thread pool function itself more conservative, timing out every second which shouldn't be a big deal as this pool is only active during compression.
- Fixed a very minor ASTC mode triage issue in the HDR 6x6 encoder. Only would have impacted blocks containing 1 or 2 active/used channels, causing the compressor to use dual plane mode a bit less than it could have.

### 2/19/25 v1.60.0 release notes
- Added Windows ARM support to Visual Studio .sln/vcproj files (not looked at cmake yet). The platform is ARM64EC, but this can be changed to ARM64 (we don't have any 3rd party dependencies). 

### 1/21/25 v1.60.0 release notes
- C++17 compiler support is now required.
- Added support for UASTC HDR 6x6, RDO UASTC HDR 6x6, and UASTC HDR 6x6 using a custom intermediate file format ("GPU Photo"). Each of these modes can be transcoded to ASTC HDR 6x6, BC6H, RGB9E5 or RGB/RGBA half (the same list of tex/pixel formats as UASTC HDR 4x4).
- ETC1S->BC7 transcoder now supports real-time chroma filtering (ETC1S->ASTC planned in a future version), for greatly reduced chroma artifacts.
- UASTC HDR 4x4 encoder is now faster at the lower comp levels, and has slightly higher average quality.
- Added 6x6 HDR tests (-test_hdr_6x6 and -test_hdr_6x6i), 4x4 HDR test option renamed to -test_hdr_4x4. Updated help text.
- Optional WASM multithreading is now supported by all encoders, and by the WASM wrappers.
- Updated ktx2_encode_test WASM sample to support the ASTC HDR 6x6 formats and optional WASM multithreading.
- Updated texture format naming conventions throughout library and command line tool. The supported modes are named "ETC1S", "UASTC LDR 4x4", "UASTC HDR 4x4", "ASTC HDR 6x6", and "ASTC HDR 6x6 intermediate". (Note these last two should be named "UASTC HDR 6x6" and "UASTC HDR 6x6 Intermediate", which we'll be fixing in the next release.)
- Low-level container classes and printf-style formatting updated to utilize C++17, custom vector replacement supports large (64-bit size_t) arrays.
- Note the KTX2 file format support for our custom ASTC HDR 6x6 format is not finalized with Khronos yet - some minor header/enum changes are likely.
- Note the LDR to HDR upconversion nit multiplier is now 100 nits for UASTC HDR 4x4. Previously, it was 1 nit. (This can be controlled via codec or command line options.) The default LDR->HDR upconversion nit multipler is 100 nits for all HDR modes (4x4, 6x6 or 6x6i).

### 9/10/24 v1.50.0 release notes

- Added UASTC HDR mode to C/C++ encoder and transcoder libraries. (Existing API is unchanged.)
- We actually had two builds by the release date: a ~40% faster one in UASTC HDR levels 0-1, and the one we released which was more tested/stable. The next update will have this faster encoder.
- Added .EXR (via [TinyEXR](https://github.com/syoyo/tinyexr)) and .HDR image file support.
- Added [.QOI image](https://qoiformat.org/) loading support.
- Added HDR mipmap generation support.
- Modified WebGL wrappers (in webgl/transcoder/basis_wrappers.cpp) to support UASTC HDR API's.
- Command line tool now defaults to writing .KTX2 files (previous it defaulted to .basis). Use -basis to get old behavior.
- Added support for reading and writing .DDS texture files
- Add simple C++ encoder/transcoder library API examples (in "example" folder)
- Moved 3rd party code used by encoder to encoder/3rdparty
- Encoder is now its own library
- Integrated Android's test ASTC encoder into encoder library (in encoder/3rdparty/andoir_astc_decomp.cpp/.h), tested in HDR mode.
- More WebGL demo work
- Updated CMakeLists.txt file. Building is now done under "build" folder.
- Added -compare_hdr and -tonemap options

### 2/24/22 v1.16.3 release notes

- Added "SAN" option to CMakeLists.txt, which enables clang's undefined behavior and address sanitizer.
- Fixed an overflow issue in the encoder's color error metric that could have occurred on textures with extreme colors. (As a side note, eventually we're switching to a new OKLAB-based metric.)
- Disable unaligned reads in transcoder and miniz when UBSAN is enabled. 
- Removing unnecessary optimization in UASTC transcoder that was causing the address sanitizer to complain
- Rebuilt WASM builds
- Retested codec with MSVC, clang and gcc

### 1/28/22 v1.16 release notes:

This is a major release, focusing on smaller code size, less 3rd party dependencies (just Zstd), OpenCL support, faster ETC1S encoding, and fully multithreading/parallel processing. This work was sponsored by [Esri](https://www.esri.com/en-us/home) (thanks!).

- **ETC1S encoding is now approximately 30% faster.** We added more optimizations to the encoder's backend and more SSE optimizations to the frontend.

- **Optional OpenCL support has been added to the ETC1S encoder.** To enable it, compile with `cmake . -DOPENCL=1` (you can also include -DSSE=1 too, but that's optional), then use the -opencl command line option when you run basisu.exe. The command line tool will display "OpenCL support initialized successfully" if OpenCL support is available and enabled. 

Note that OpenCL may not be any faster when encoding individual files - it highly depends on your hardware. OpenCL encoding is intended (but not required) to be used with parallel processing (see the -parallel option, next).

The `BASISU_SUPPORT_OPENCL` macro must be set to 1 to enable OpenCL usage in the encoder. Otherwise it's completely disabled.

OpenCL support has been tested under Windows using AMD/NVidia/Intel drivers, under Ubuntu Linux using NVidia drivers, and on an Intel OSX MacBook.

On very old NVidia GPU's the driver may crash during OpenCL encoding. The encoder should transparently fall back to CPU-only processing when this occurs. Also, too much GPU memory may be required when processing very large/long ETC1S videos, in which case it will also fall back to CPU-only encoding.

With both OpenCL and parallel processing enabled the OpenCL driver is called from multiple threads. **AMD OpenCL drivers are not thread safe** (which is incorrect behavior), so we automatically detect AMD drivers and serialize all calls to the OpenCL API on these parts.

- **We added a new encoder option: "-parallel".** Normally the encoder processes a single file at a time, on a single thread, where it spawns numerous jobs to parallelize specific stages of compression. This is very inefficient due to [Amdahl's law](https://en.wikipedia.org/wiki/Amdahl's_law). "-parallel" causes the encoder to instead spawn a single job per input texture, which can be far more efficient. -opencl and -parallel can be used together for significantly faster ETC1S encoding.

- **The default behavior in v1.16 is now to process each source file individually, instead of always generating a texture array like in previous versions.** To create a texture array, specify the "-tex_array" command line option.

- **Encoder/transcoder test mode:** Specify "-test" to have the command line tool invoke the ETC1S/UASTC encoders/transcoders on a known set of test files located in the "test_files" subdirectory. Specify "-test_dir X" to override this directory. The process exit status will be set to EXIT_SUCCESS (0) if the codec test succeeds, or EXIT_FAILURE (1) on any failures.

- **Other new command line options:**

"-max_threads X" - Sets the # of maximum total threads to X if threading is enabled (also see -no_multithreading)

"-ktx_only" - Write only KTX files during unpacking (no PNG's)

"-split X.png" - Splits a PNG file to a 24bpp file and four grayscale PNG files (one each for each component)

"-combine rgb.png a.png" - Combines two PNG files into a single 32bpp PNG file

- **Some old/dead code was removed from the encoder and transcoder:** transcoder/basisu_global_selector_palette.h. (The feature supported by these classes in this file were removed during KTX2 standardization.) This impacts the API: All pointers to "etc1_global_selector_codebook" have been removed. The very earliest versions of the ETC1S encoder could output .basis files that used global selector palettes. It's unlikely you have any files this old (we quickly disabled this feature because it was too slow), but if you do you'll have to re-encode them.

- **A simplified C-style API has been added to the encoder:** See `basis_compress()` and `basis_parallel_compress()` in encoder/basisu.comp.h. 

- The webgl, webgl_videotest, and contrib directories have been updated and re-tested to reflect the API changes (the removal of the global selector codebook related pointers).

- **Except for Zstandard, all 3rd party code dependencies have been removed from the repo** to simplify certification and code licensing. PNG reading/writing is now handled by new code (pvpngreader.cpp) instead of lodepng, Android's ASTC block unpacker is no longer required to build the encoder (we instead unpack the UASTC pixels directly to 24/32bpp pixels), and BMP loading has been temporarily removed.

The removal of BMP reading is unfortunate - let us know if this is an issue for anyone.

- The -compare option now displays RGBA histograms.

### 5/28/21 notes:
- When compiling the encoder with emscripten, be sure to compile in the file encoder/basisu_resample.cpp, otherwise mipmapping will always fail. This is a known problem with emscripten (the link should fail with an undefined symbol, but it silently doesn't and the global g_num_resample_filters will be 0 which is invalid).

### 4/13/21 release notes:
- We fixed a rare bug found by a user in the ETC1S encoder's backend that would cause files to fail CRC checks during compression. This would cause the command line tool to exit with an error, and the compressor's `process()` method to return an error code.

### 4/12/21 v1.15 release notes:
- The KTX2 file format and [ZStandard](https://facebook.github.io/zstd/) is now fully supported throughout the system. By default the encoder still outputs .basis files - use the "-ktx2" command line option to output KTX2 format files. (Or, in basis_compressor_params in encoder/basisu_comp.h, set the m_create_ktx2_file member variable to true.)

Note that **KTX2 1D textures are not supported yet** - we're working on it. Importantly, if you use the official `toktx` tool from the [KTX-Software repo](https://github.com/KhronosGroup/KTX-Software), it defaults to writing 1D images if the input height is 1. You'll need to always specify the **'-2d' option when using toktx** if you intend on reading its files with Basis Universal's current transcoder.

**IMPORTANT**: By default KTX2 support is enabled when compiling basisu_transcoder.cpp. Because KTX2 utilizes Zstandard (for UASTC supercompression), by default this means **the transcoder now depends on the Zstandard single file decoder in the "zstd" subdirectory (zstd/zstddeclib.c)**. (This is new for v1.15. Before we had no other dependencies to any other .C/CPP files.) The transcoder supports entirely disabling KTX2/Zstandard support at compile time: **Set BASISD_SUPPORT_KTX2 to 0 to disable KTX2 and Zstandard entirely, and set BASISD_SUPPORT_KTX2_ZSTD to 0 to just disable Zstandard support.** If you leave KTX2 support enabled, but disable Zstandard, the transcoder (and encoder) will not be able to transcode (or encode) supercompressed UASTC files, so this isn't recommended unless you're positive you won't be using or ever transcoding Zstandard compressed UASTC files. 

When compiling the WASM transcoder and encoder, you can disable KTX2 and KTX2 Zstandard support by setting the "KTX2" and "KTX2_ZSTANDARD" CMake options to 0: "emcmake cmake ../ -DKTX2=0" etc. By default KTX2 and Zstandard support are enabled. (The transcoder supports disabling either KTX2 or Zstandard. The encoder always supports KTX2 but allows for Zstandard to be disabled.)

The encoder always supports generating KTX2 files. However, you can disable Zstandard compression support by setting BASISD_SUPPORT_KTX2_ZSTD to 0. By default the encoder now depends on the Zstandard compressor and decompressor. 

We have included the [single source file versions](https://github.com/facebook/zstd/tree/dev/contrib/single_file_libs) of the Zstandard compressor/decompressor in the "zstd" subdirectory. If your project already links in Zstandard, you can modify your CMake files to not use the single file variants. We only depend on 2 Zstandard API's (the ones for simple memory buffer compression/decompression). Notably, Zstandard uses the BSD license, while most of the files in the repo use the Apache 2.0 or zlib licenses.

The -unpack/-info/-validate options now support KTX2 files. Or you can just specify a KTX2 file on the command line and it'll be automatically unpacked. The unpack mode writes .PNG and .KTX1 format files (KTX1 because most tools don't support KTX2 yet).

The WASM JavaScript wrappers (in webgl/transcoder/basisu_wrappers.cpp) now fully support KTX2. See the "webgl/ktx2_encode_test" sample for example code on how to encode and transcode KTX2 files in JavaScript.

The KTX2 transcoder does not support 1D files yet. Importantly, the "toktx2" tool, by default, outputs 1D textures if the height of the input is 1. We will be fixing this very soon (should be simple).

The official KTX2 validation tool (ktx2check) has a bug that doesn't account for mipPadding alignment on non-supercompressed UASTC files. To workaround this bug, the encoder will sometimes add a small variable length key-value field into the output, consisting of all 0x7F bytes, in order to force the mip levels array to be aligned on a 16 byte boundary without having to use any mip padding bytes. We'll remove this workaround once the validator tool is fixed. (This is not an issue with the KTX2 specification itself. It's just a bug in the validation tool.)

### 3/9/21 v1.13 release notes:
- ETC1S encoder is now 3-4.5x faster *when our built-in multithreading is disabled*. With threading enabled, the speedup is lower (approximately 2-3x). If you care about lowest overall encoding time across a large set of textures, disable our multithreading and call our encoder across multiple threads in parallel with different textures. This is classic [Amdahl's Law](https://en.wikipedia.org/wiki/Amdahl's_law) in action, because our built-in multithreading has large purely serial sections in between fork & join-style sections. 
These perf optimizations will also improve the WASM build.
- SSE 4.1 support is in. Enabled with "-D SSE=1" in cmake. Use -no_sse command line option to disable. Results in 15-30% faster encoding.
- The UASTC RDO encoder has been updated for higher quality per bit. Unfortunately the command line parameter which controls quality has changed. It's now "-uastc_rdo_l X". The higher the value, the *lower* the quality but the more compressible the file. Values close to 0 result in very little quality loss. 
We have more optimizations to RDO UASTC encoding coming in the next release.
- std::vector usage has been removed.
- cppspmd_fast is used for SSE 4.1. support. It uses the Apache 2.0 license.

### 12/17/20 release notes:
- All encoder/compressor files moved to the "encoder" directory. The encoder can be easily placed into a library now.
- Encoder now supports being compiled to WebAssembly using emscripten. (Currently multithreading is disabled, but we hope to enable it soon once we figure out why std::function and lambdas are failing with a stack overflow.)
- Added the webgl/encode directory, which compiles the encoder and transcoder to WebAssembly.
- Added the webgl/encode_test sample, which shows how to use the compressor from JavaScript.
- Added new API's to the JavaScript wrappers in webgl/transcoder/basis_wrappers.cpp. There are now JavaScript wrappers for  compression, container independent transcoding, and .basis file information retrieival. Added lots of comments to basis_wrappers.cpp. Every codec feature is now available from JavaScript.

### 3/25/20 release notes:
- Added fuzz-safe JPEG reading. We support full-safe JPEG/BMP/TGA/PNG now.

### 3/14/20 release notes:
- UASTC support is in. We have removed BC7 mode 6 support from the ETC1S transcoder to reduce its size, although the format enum still works (it aliases to BC7 mode 5). We are still updating the docs for UASTC.
- Adding fuzz-safe BMP support using apg_bmp. We will be adding fuzz-safe JPEG and TGA next.

### 9/26/19 release notes:
- Automatic global selector palettes are disabled by default, because searching the virtual selector codebook is very slow.
You can enable them by specifying -auto_global_sel_pal on the command line, for slightly smaller files on small textures/images.
- PVRTC2 RGB support added. This format looks great and transcoding is fast - approximately as good as BC1. It supports non-power of 2, non-square textures, and should be used instead of PVRTC1 whenever possible.
- PVRTC2 RGBA support added. This format looks OK if the texture has a very simple alpha channel (like simple opacity mask). The texture should use premulitplied alpha, otherwise on alpha=0 pixels the color channel may slightly leak into the alpha channel due to issues with the PVRTC2 format itself. Transcoding is fast unless the texture's alpha channel is very complex.
It's a tossup whether PVRTC1 or PVRTC2 would look better for alpha textures. 
- ETC2 EAC R11/RG11 (unsigned) support checked in. Thanks to Juan Linietsky for suggesting it.
- The format enum names have changed, but I tried to keep compatibility with old code. The actual values haven't changed so Javascript code should work without modifications. 
- We're now using "enum class transcoder_texture_format" instead of "enum transcoder_texture_format" in basisu_transcoder.h
- Fixed a couple encoder bugs (one assert in basisu_enc.h), and a uninitialized variable issue in the frontend. Neither issue would cause corrupted files or artifacts.
- FXT1 RGB support is checked in, for Intel/3DFX GPU's. Mostly for completeness and to test block sizes other than 4x4.
- The PVRTC1 wrap vs. clamp flag has been removed from the entire codebase, because PVRTC1 always uses wrap addressing when fetching the adjacent blocks (even when the user selects clamp UV addressing).

### Milestone 2 (9/19/19) release notes:

- **Beware that the "transcoder_texture_format" enum names and their values are in flux** as we add new texture formats.
This issue particularly affects Javascript code. Passing the old enum values to the transcoder will cause bugs. 
We are adding a few more texture formats, renaming the enums and then stabilizing them on the next minor release (within a couple days or so).
- This is a major transcoder update. The encoder hasn't been modified at all. 
A minor update will be coming in a couple days which adds additional lower priority formats (notable PVRTC2 4bpp RGB) to the transcoder.
- When the "BASISD_SUPPORT_BC7" transcoder macro is set to 0, both mode 5 and mode 6 BC7 transcoders are disabled.
When cross compiling the transcoder for Web use to WebAssembly/asm.js, be sure to set BASISD_SUPPORT_BC7=0. You can also just disable the mode 6 transcoder by just setting BASISD_SUPPORT_BC7_MODE6_OPAQUE_ONLY=0.
The older BC7 mode-6 RGB function seriously bloats the transcoder's compiled size. (The mode-6 transcoder is of marginal value and might be disabled by default or just removed.) The new BC7 mode 5 RGB/RGBA transcoder uses substantially smaller lookup tables and provides basically the same quality as mode-6 for RGB (becaue we're starting with ETC1S texture data.)
Set BASISD_SUPPORT_BC7_MODE6_OPAQUE_ONLY to 0 when compiling on platforms which don't support BC7 well/at all, or if transcoder size is an issue.
- Added ATC RGB/RGBA, ASTC 4x4 L/LA/RGB/RGBA, BC7 mode 5 RGB/RGBA, and PVRTC1 4bpp RGBA support to the transcoder and KTX writer.
- Major perf. optimizations to all the transcoders. Transcoding to BC1 is approx. 2x faster when compiled native and executed on a Core i7. Similar perf. improvements should be seen when executed in WebAssembly. This was done by more closely coupling the .basis file decompression and format transcoding steps (before we unpacked to plain ETC1/ETC1S, then transcoded those bits, which was costly.)
- PVRTC1 4bpp RGB opaque is slightly higher quality 
- Added various uncompressed raster pixel formats to the transcoder. When outputting raw pixels, the transcoder writes to regular raster images, not blocks. 
No dithering or downsampling yet, but it's coming.
A couple of the parameters to basisu_transcoder::transcode_image_level() and  basisu_transcoder::transcode_slice() have new meanings when these methods are used with uncompressed raster pixel formats:
"output_blocks_buf_size_in_blocks_or_pixels" and "output_row_pitch_in_blocks_or_pixels". There's also a new parameter, "output_rows_in_pixels". When transcoding to uncompressed raster pixel formats, these parameters are in pixels, not blocks. The output buffer is also treated as a plain raster image, not a 2D array of compressed blocks. These parameters are sanity checked, and if they look fishy the transcoder will return an error.
- basisu command line tool's "-level" command line option changed to "-comp_level", to avoid confusion vs. the "-q" option. This option is NOT the same as the -q option, which directly controls the output quality. Most users shouldn't use this option. (See below.)
