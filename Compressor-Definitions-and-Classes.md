> [!NOTE]
> Page Under Construction

This documentation is up to date as of Basis Universal v2.1.

# Table of Contents 

The compression library, located in the [encoder](https://github.com/BinomialLLC/basis_universal/tree/master/encoder) subdirectory, defines the classes needed to compress .KTX2 or .basis files, given one or more LDR/SDR or HDR images. This document describes the key classes and types needed to directly call the C++ compressor, bypassing the higher level [C API](https://github.com/BinomialLLC/basis_universal/wiki/Pure-C-API-%E2%80%94-Compression).

# Intro

# Compressor Global Initialization

**The function `basisu::basisu_encoder_init()` in `encoder/basisu_enc.h` MUST be called before using any other functions or classes inside the compression library or the transcoder module (`transcoder/basisu_transcoder.cpp`). It must be allowed to complete and return before calling anything else inside the library or the transcoder module.**

This function will also initialize the transcoder by calling `basist::basisu_transcoder_init();`.

This function is mutexed with `std::lock_guard` and `std::mutex`.

