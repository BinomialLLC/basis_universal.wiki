I've been trying to track down all the available software (CPU) ASTC decoders in the wild, to use for testing and verification purposes.

- ARM: [astcenc](https://github.com/ARM-software/astc-encoder)  
Also includes their encoder.

- Binomial: [astc_helpers.h](https://github.com/BinomialLLC/basis_universal/blob/master/transcoder/basisu_astc_helpers.h)  
`astc_helpers.h` is a single header file library, but for integration into basisu it pulls in our headers.
Fuzzed vs. ARM's.

- Android: "drawElements Quality Program Tester Core" [tcuAstcUtils.cpp]  (https://chromium.googlesource.com/external/deqp/+/refs/heads/master/framework/common/tcuAstcUtil.cpp)
Solid decoder. Our variant with minor fixes is [here](https://github.com/BinomialLLC/basis_universal/blob/master/encoder/3rdparty/android_astc_decomp.cpp). We use a variant of this decoder for verification vs. our decoder internally.

- Google: [astc-codec](https://github.com/google/astc-codec)  
Not recommended: has a couple known decoding issues, extremely slow in debug, also archived. For a while we used this for verification purposes, but it was too slow and as the issues piled up we had to move on to `tcuAstcUtils.cpp`.

- Mesa: [texcompress_astc.cpp](https://gitlab.freedesktop.org/mesa/mesa/-/blob/main/src/util/texcompress_astc.cpp)

- [oastc](https://github.com/philiptaylor/oastc)  
Mesa used this as a base

