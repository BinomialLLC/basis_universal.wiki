> [!NOTE]
> Page Under Construction

This documentation is up to date as of Basis Universal v2.1.

# Table of Contents 

- [Intro](#intro)
- [Compressor Global Initialization](#compressor-global-initialization)
- [`struct basis_compressor_params`](#struct-basis_compressor_params)
- [`class basis_compressor`](#class-basis_compressor)

# Intro

The compression library, located in the [encoder](https://github.com/BinomialLLC/basis_universal/tree/master/encoder) subdirectory, defines the types and classes needed to compress .KTX2 or .basis files, given one or more LDR/SDR or HDR images. This document describes the key classes and types needed to directly call the C++ compressor, bypassing the higher level (and less capable) [C API](https://github.com/BinomialLLC/basis_universal/wiki/Pure-C-API-%E2%80%94-Compression). The tradeoff: the C++ API has sharper edges, and is more difficult to use because of all the codecs and file formats we've added to the system over time while also keeping backwards API compatibility.

The JavaScript emscripten wrapper functions, and the C API (which is used by WASM WASI modules and Python), is layered on top of this C++ API.

# Compressor Global Initialization

**The function `basisu::basisu_encoder_init()` in `encoder/basisu_enc.h` MUST be called before using any other functions or classes inside the compression library or the transcoder module (`transcoder/basisu_transcoder.cpp`). It must be allowed to complete and return before calling anything else inside the library or the transcoder module.**

This function will also initialize the transcoder by calling `basist::basisu_transcoder_init();`.

This function is mutexed with `std::lock_guard` and `std::mutex`.

# `struct basis_compressor_params`

# `class basis_compressor`


