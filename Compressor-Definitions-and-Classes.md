> [!NOTE]
> Page Under Construction

This documentation is up to date as of Basis Universal v2.1.

# Table of Contents 

# Intro

# Compressor Global Initialization

**The function `basisu::basisu_encoder_init()` in `encoder/basisu_enc.h` MUST be called before using any other functions or classes inside the compression library or the transcoder module (`transcoder/basisu_transcoder.cpp`). It must be allowed to complete and return before calling anything else inside the library or the transcoder module.**

This function will also initialize the transcoder by calling `basist::basisu_transcoder_init();`.

This function is mutexed with `std::lock_guard` and `std::mutex`.

