# Introduction

> [!NOTE]
> This page is still being fleshed out. The default profile (Zstd) is the system's default so it was higher priority.

The arithmetic/range coding profile supports two modes:
- Full arithmetic: XUASTC metadata, endpoint data, and weight data are arithmetic coded
- Hybrid arithmetic/Zstd: Like full arithmetic except all weight data is coded with Zstd (just like the full Zstd profile) for faster transcoding

[Said-style range coding](https://github.com/richgel999/FastAC) is used by the arithmetic profile because it's extremely flexible and efficiently supports hundreds of contexts. The full low-level entropy decoder referenced by this document is described here:

* [XUASTC LDR ‐ Range Coding](https://github.com/BinomialLLC/basis_universal/wiki/XUASTC-LDR-%E2%80%90-Range-Coding)

The range coder supports binary and multi-alphabet symbols with adaptive context modeling, unsigned integers using [Truncated Binary Encoding](https://en.wikipedia.org/wiki/Truncated_binary_encoding), and plain bits or unsigned integers of various bit lengths.

All data (including raw bits) in the full arithmetic profile is sent via the arithmetic coder in a single large sequential stream. In the hybrid profile the weight related data is sent in different Zstd compressed sections.

# Mipmap Data Description

The first byte indicates the profile (or syntax):

```
enum xuastc_ldr_syntax
{
    cFullArith = 0,
    cHybridArithZstd = 1,
    cFullZStd = 2
};
```

If the first byte is `cFullArith` (0), the full arithmetic profile is used, and if `cHybridArithZstd` (1) the hybrid arithmetic+Zstd profile is used. This document covers these two cases, and the other case (`cFullZstd`, which doesn't use Said-style arithmetic coding at all) is covered [here](https://github.com/BinomialLLC/basis_universal/wiki/XUASTC-LDR-Specification-v1.0#system-header).

# Profile Header - Full Arithmetic

In the full arithmetic profile, there is no profile header after the first byte (`cFullArith`, or 0). The mipmap level's arithmetic coded data immediately follows this byte.

Top-Level Layout:

```
+----------------------------------------+
| syntax byte (cFullArith or 0)          |
+----------------------------------------+
| arithmetic coded data                  |
+----------------------------------------+
```

# Profile Header - Hybrid

In the hybrid profile, the mipmap level's data is prefixed by a 45 byte little endian header, and is then followed by various sections of arithmetic coded, uncompressed, or Zstd compressed data:

Top-Level Layout:

```
+----------------------------------------+
| syntax byte (cHybridArithZstd or 1)    |
+----------------------------------------+
| arithmetic coded data                  |
+----------------------------------------+
| mean0 (Zstd)                           |
| mean1 (Zstd)                           |
| run (Zstd)                             |
| coeff (Zstd)                           |
| sign (uncompressed/raw bits)           |
+----------------------------------------+
| weight2_bits (Zstd)                    |
| weight3_bits (Zstd)                    |
| weight4_bits (Zstd)                    |
| weight8_bytes (Zstd)                   |
+----------------------------------------+
```

There is one section of arithmetic coded data (which must always be present), and up to eight sections of Zstd compressed data. The minimum size of the arithmetic coded section is 5 bytes. A section length of 0 bytes indicates that this section is not present.

The first byte must be `cHybridArithZstd` (1), which is also the first byte of the 45 byte header.

```
#pragma pack(push, 1)
struct xuastc_ldr_arith_header
{
    uint8_t m_flags; // must be cHybridArithZstd (1)
    uint32_t m_arith_bytes_len; // byte size of arithmetic/range coded section
    uint32_t m_mean0_bits_len; // Zstd, byte size of mean0_bits section
    uint32_t m_mean1_bytes_len; // Zstd, byte size of mean1_bits section
    uint32_t m_run_bytes_len; // Zstd, byte size of run_bytes section
    uint32_t m_coeff_bytes_len; // Zstd, byte size of coeff_bytes section
    uint32_t m_sign_bits_len; // always uncompressed
    uint32_t m_weight2_bits_len; // Zstd, 2-bit weights (4 per byte), up to BISE_4_LEVELS
    uint32_t m_weight3_bits_len; // Zstd, 3-bit weights (2 per byte), up to BISE_8_LEVELS
    uint32_t m_weight4_bits_len; // Zstd, 4-bit weights (2 per byte), up to BISE_16_LEVELS
    uint32_t m_weight8_bytes_len; // Zstd, 8-bit weights (1 per byte), up to BISE_32_LEVELS
    uint32_t m_unused; // Future expansion
};
#pragma pack(pop)
```

# System Header (Both Profiles)

The following small System Header is always present at the beginning of the arithmetic coded section. It's coded using raw bits (using [`arith_dec::get_bits()`](https://github.com/BinomialLLC/basis_universal/wiki/XUASTC-LDR-%E2%80%90-Range-Coding#decode-multiple-bits-get_bits-num_bits-from-1-to-max_put_bits_len20) (i.e. through the arithmetic/range coder, not directly):

| Field                 | Bits         |
| --------------------- | ------------ |
| Stream Version        | 5            |
| ASTC Block Size Index | 4            |
| sRGB Decode Flag      | 1            |
| Actual Width          | 16           |
| Actual Height         | 16           |
| Has Alpha             | 1            |
| Use DCT               | 1            |
| DCT Q (dct_q)×2       | 8 (optional) |

This header is interpreted in the same way as the Zstd profile's [System Header](https://github.com/BinomialLLC/basis_universal/wiki/XUASTC-LDR-Specification-v1.0#system-header). The Stream Version must be 1.

---

# Arithmetic Decoding Models

The following [arithmetic models](https://github.com/BinomialLLC/basis_universal/wiki/XUASTC-LDR-%E2%80%90-Range-Coding#binary-model-arith_bit_model) must be initialized before decoding.

The `astc_helpers` namespace, which is directly based off the ASTC specification, is [defined here](https://github.com/BinomialLLC/basis_universal/blob/master/transcoder/basisu_astc_helpers.h).

Also see the [Reuse XY Delta Table here](https://github.com/BinomialLLC/basis_universal/wiki/XUASTC-LDR-Specification-v1.0#appendix-3-reuse-xy-delta-table).

```
const uint32_t REUSE_XY_DELTA_BITS = 5;
const uint32_t NUM_REUSE_XY_DELTAS = 1 << REUSE_XY_DELTA_BITS;

uint32_t PART_HASH_BITS = 6u;
uint32_t PART_HASH_SIZE = 1u << PART_HASH_BITS;

uint32_t TM_HASH_BITS = 7u;
uint32_t TM_HASH_SIZE = 1u << TM_HASH_BITS;

enum xuastc_mode
{
	cMODE_SOLID = 0,
	cMODE_RAW = 1,

	// Full cfg, partition ID, and all endpoint value reuse.
	cMODE_REUSE_CFG_ENDPOINTS_LEFT = 2,
	cMODE_REUSE_CFG_ENDPOINTS_UP = 3,
	cMODE_REUSE_CFG_ENDPOINTS_DIAG = 4,

	cMODE_RUN = 5,

	cMODE_TOTAL,
};

const uint32_t OTM_NUM_CEMS = 14; // 0-13 (13=highest valid LDR CEM)
const uint32_t OTM_NUM_SUBSETS = 3; // 1-3
const uint32_t OTM_NUM_CCS = 5; // -1 to 3
const uint32_t OTM_NUM_GRID_SIZES = 2; // 0=small or 1=large (grid_w>=block_w-1 and grid_h>=block_h-1)
const uint32_t OTM_NUM_GRID_ANISOS = 3; // 0=W=H, 1=W>H, 2=W<H

arith::arith_data_model mode_model((uint32_t)xuastc_mode::cMODE_TOTAL);

arith::arith_data_model solid_color_dpcm_model[4];
for (uint32_t i = 0; i < 4; i++)
	solid_color_dpcm_model[i].init(256, true);

arith::arith_data_model raw_endpoint_models[astc_helpers::TOTAL_ENDPOINT_ISE_RANGES];
for (uint32_t i = 0; i < astc_helpers::TOTAL_ENDPOINT_ISE_RANGES; i++)
	raw_endpoint_models[i].init(astc_helpers::get_ise_levels(astc_helpers::FIRST_VALID_ENDPOINT_ISE_RANGE + i));

arith::arith_data_model dpcm_endpoint_models[astc_helpers::TOTAL_ENDPOINT_ISE_RANGES];
for (uint32_t i = 0; i < astc_helpers::TOTAL_ENDPOINT_ISE_RANGES; i++)
	dpcm_endpoint_models[i].init(astc_helpers::get_ise_levels(astc_helpers::FIRST_VALID_ENDPOINT_ISE_RANGE + i));
		
arith::arith_bit_model is_base_ofs_model;
arith::arith_bit_model use_dct_model[4];
arith::arith_bit_model use_dpcm_endpoints_model;

arith::arith_data_model cem_index_model[8];
for (uint32_t i = 0; i < 8; i++)
	cem_index_model[i].init(OTM_NUM_CEMS);

arith::arith_data_model subset_index_model[OTM_NUM_SUBSETS];
for (uint32_t i = 0; i < OTM_NUM_SUBSETS; i++)
	subset_index_model[i].init(OTM_NUM_SUBSETS);

arith::arith_data_model ccs_index_model[OTM_NUM_CCS];
for (uint32_t i = 0; i < OTM_NUM_CCS; i++)
	ccs_index_model[i].init(OTM_NUM_CCS);

arith::arith_data_model grid_size_model[OTM_NUM_GRID_SIZES];
for (uint32_t i = 0; i < OTM_NUM_GRID_SIZES; i++)
	grid_size_model[i].init(OTM_NUM_GRID_SIZES);

arith::arith_data_model grid_aniso_model[OTM_NUM_GRID_ANISOS];
for (uint32_t i = 0; i < OTM_NUM_GRID_ANISOS; i++)
	grid_aniso_model[i].init(OTM_NUM_GRID_ANISOS);

arith::arith_data_model dct_run_len_model; // [0,63] or 64=EOB
arith::arith_data_model dct_coeff_mag; // [1,255] (blocks with larger mags go DPCM)
arith::arith_data_model weight_mean_models[2];
arith::arith_data_model raw_weight_models[astc_helpers::TOTAL_WEIGHT_ISE_RANGES];

if (!use_fast_decoding)
{
	// Models used for weight decompression in pure arithmetic mode.
	dct_run_len_model.init(65);
	dct_coeff_mag.init(255);

	weight_mean_models[0].init(DCT_MEAN_LEVELS0);
	weight_mean_models[1].init(DCT_MEAN_LEVELS1);
	
	for (uint32_t i = 0; i < astc_helpers::TOTAL_WEIGHT_ISE_RANGES; i++)
		raw_weight_models[i].init(astc_helpers::get_ise_levels(astc_helpers::FIRST_VALID_WEIGHT_ISE_RANGE + i));
}

arith::arith_data_model submode_models[OTM_NUM_CEMS][OTM_NUM_SUBSETS][OTM_NUM_CCS][OTM_NUM_GRID_SIZES][OTM_NUM_GRID_ANISOS];

arith::arith_bit_model endpoints_use_bc_models[4];

arith::arith_data_model endpoint_reuse_delta_model(NUM_REUSE_XY_DELTAS); // symbol from ASTC HDR 6x6 and XUASTC LDR Zstd profile
		
arith::arith_data_model config_reuse_model[4];
for (uint32_t i = 0; i < 4; i++)
	config_reuse_model[i].init(4);

arith::arith_gamma_contexts m_run_len_contexts;
uint32_t cur_run_len = 0;

int part2_hash[PART_HASH_SIZE];
std::fill(part2_hash, part2_hash + PART_HASH_SIZE, -1);

int part3_hash[PART_HASH_SIZE];
std::fill(part3_hash, part3_hash + PART_HASH_SIZE, -1);

arith::arith_bit_model use_part_hash_model[4];
arith::arith_data_model part2_hash_index_model(PART_HASH_SIZE, true);
arith::arith_data_model part3_hash_index_model(PART_HASH_SIZE, true);
```

---

# Temporary Buffers

The following temporary state is used during decompression. `num_blocks_x`, and `num_blocks_y` are computed from the System Header fields.

See the `log_astc_block` structure [here](https://github.com/BinomialLLC/basis_universal/wiki/XUASTC-LDR-%E2%80%90-log_astc_block-Structure).

```
basisu::vector2D<astc_helpers::log_astc_block> log_blocks;
log_blocks.resize(num_blocks_x, 8);

memset(log_blocks.get_ptr(), 0, log_blocks.size_in_bytes());
		
basisu::vector2D<prev_block_state> prev_block_states;
prev_block_states.resize(num_blocks_x, 2);
```

---
