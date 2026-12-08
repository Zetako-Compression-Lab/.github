# Zsat lossless Landsat benchmark on STM32H743 — 4 December 2026

Zsat encoded a complete Landsat 8 red band on a physical STM32H743 development board and reduced it from **111,478,262 bytes to 45,531,602 bytes**, a **59.16% reduction** including archive overhead. Decoding on the board and with the native host tool independently recovered every input byte.

## Input and result

The test used band B4 of Landsat 8 Collection 1 Level-1GT Tier 2 scene `LC08_L1GT_044034_20130330_20170310_01_T2`. The input held 7,511 × 7,421 pixels in their original order as unsigned 16-bit digital numbers, with zero-valued margins preserved. USGS now distributes Collection 2. Exact replication requires the retained Collection 1 input identified by the hash below. [USGS Landsat Collections](https://www.usgs.gov/landsat-missions/landsat-collections)

| Measurement | Result |
| --- | ---: |
| Pixels processed | 55,739,131 |
| Input | 111,478,262 bytes |
| Complete archive | 45,531,602 bytes |
| Stored fraction of input | 40.84% |
| Encode | 1,615.74 core cycles/pixel |
| Decode for validation | 1,308.90 core cycles/pixel |

## Method and scope

The Cortex-M7 ran at a nominal 64 MHz with instruction and data caches disabled. The board counters measured codec cycles. A Mac relayed the input, archive and reconstruction over USB and checked the outputs. The test ran once on the complete band.

- Input and both independent reconstructions, SHA-256 `97314433d0a7c7c06b4b392c28717aea90c6599f3bcdce41a6fde703095f1528`
- Board archive and matching native reference archive, SHA-256 `b2c0d3a9938f5cb801c77fbbe3f155cd87c884eba6800991e844660394d7e08e`

The cycle counts describe codec execution under these settings. The test scope covers one band, one scene and one board configuration. Measuring variation across scenes, repeat runs and integration settings would establish how broadly the result transfers.
