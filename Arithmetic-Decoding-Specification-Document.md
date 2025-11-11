[Note this is an in-progress specification to be used in an upcoming format.]

# Introduction

This document provides a specification for implementing an arithmetic decoder, focusing exclusively on decompression (decoding) operations. The decoder is based on the range coding approach described by [Amir Said](https://scholar.google.com/citations?user=iRTzPLoAAAAJ&hl=en) in his Hewlett-Packard Laboratories April 21, 2004 technical report HPL-2004-76 ["Introduction to Arithmetic Coding - Theory and Practice,"](https://arxiv.org/abs/2302.00819) and his open-source [implementations on GitHub](https://github.com/richgel999/fastac). (Also see the _Lossless Compression Handbook_, ed. Khalid Sayood.) However, this specification is derived directly from the independent implementation in the Basis Universal compression library, although the intention is to closely follow Said's original design with extensions and minor improvements.

The decoder supports adaptive binary and multi-symbol models, as well as specialized encoding schemes like truncated binary, [Rice](https://grokipedia.com/page/Golomb_coding), and [Gamma codes](https://grokipedia.com/page/Elias_gamma_coding). It uses 32-bit unsigned integer arithmetic to avoid overflows, with renormalization to maintain precision. The design assumes input streams of at least 5 bytes and handles adaptive model updates during decoding. 

At a high level, the decoder works by maintaining a current range (defined by a base value and length) within a large integer space, progressively narrowing this range based on decoded symbols or bits. As the range shrinks below a minimum threshold, renormalization expands it by shifting in more bytes from the input stream. Adaptive models (binary or multi-symbol) are used to estimate probabilities, which guide how the range is subdivided for each decoding step. These models update their statistics after each decode to adapt to the data distribution, improving compression efficiency over time. 

Specialized decoders like Gamma or Rice build on basic bit decoding but incorporate adaptive contexts or fixed structures for efficient representation of non-negative integers. The overall system is modular: the core decoder state interacts with models during adaptive decoding, and non-adaptive routines serve as building blocks for higher-level ones.

This spec is structured from the lowest level (constants and basic structures) to the highest level (specialized decoding methods). 

