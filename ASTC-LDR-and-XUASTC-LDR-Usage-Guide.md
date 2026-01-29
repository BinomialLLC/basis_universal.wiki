[under construction]

The same internal codec is used for ASTC LDR and XUASTC LDR, so there is overlap between the options for each codec. 

Each supports all 14 standard ASTC block sizes: 

- "Small" block sizes: 4x4, 5x4, 5x5, 6x5  
   ASTC VRAM usage: 8bpp-4.27bpp

- "Medium" block sizes: 6x6, 8x5, 8x6  
   ASTC VRAM usage: 3.56-2.67bpp

- "Large" block sizes: 10x5, 10x6, 8x8, 10x8, 10x10, 12x10, 12x12  
   ASTC VRAM usage: 2.56bpp-0.89bpp  
   Default transcoder behavior is to adaptively deblock these block sizes when transcoding to *other* LDR texture/pixel formats like BC7 etc. (This behavior can be overridden using a transcoder flag.)

The XUASTC LDR transcoder, at specific ASTC block sizes, supports faster direct to BC7 transcoding on single subset blocks: 4x4, 6x6, and 8x6. Direct transcoding here means the ASTC's block parameters (or "latent") can be directly converted to BC7's block parameters without texel-wise recompression.

- `-ldr_4x4-12x12` or `-astc_ldr_4x4-12x12`: Enable ASTC LDR 4x4-12x12 mode
- `-ldr_4x4i-12x12` or `-xuastc_ldr_4x4-12x12`: Enable XUASTC LDR 4x4-12x12 mode

