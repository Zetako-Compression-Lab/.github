# Zetako Compression Lab

Zetako develops lossless compression and sovereign workspace software in Luxembourg. This GitHub organization publishes benchmarks, research notes and release documentation. Proprietary implementations remain private. [zetako.ai](https://zetako.ai/)

## Latest published results

| Test date | Project and result | Report |
| --- | --- | --- |
| **4 Dec 2026** | **ZNano v4** Mini occupied 2,392 bytes of codec code in a Cortex-M0 build tested in emulation. The C codecs matched reference checks in 235,560 cases on an FPGA soft core. | [Embedded validation](https://github.com/Zetako-Compression-Lab/Znano-Structured-Telemetry-Compression/tree/main/docs/benchmarks/2026-12-04-znano-v4-hardware) |
| **4 Dec 2026** | **ZChain research** used 1.29% fewer compressed bytes than ZChain 8 on transaction RLP from the same 12 Ethereum blocks. | [Experimental Alloy/RLP benchmark](https://github.com/Zetako-Compression-Lab/ZChain-blockchain-native-lossless-compression-engine/blob/main/docs/ZCHAIN_X_ALLOY_RLP_2026-12-04.md) |
| **4 Dec 2026** | **Zsat research** reduced one complete Landsat 8 band by 59.16% with byte-exact recovery on a physical STM32H743 board. | [Landsat hardware benchmark](https://github.com/Zetako-Compression-Lab/.github/blob/main/research/ZSAT_LANDSAT_STM32H743_2026-12-04.md) |
| **1 Dec 2026** | **ZNano v4** used 43.46% fewer compressed bytes than NanoV3.1 on 17 telemetry batches. On Apple M4 it decoded 7.70× faster and took 2.00× as long to encode. A separate campaign verified 107,869 batch round trips. | [Version comparison](https://github.com/Zetako-Compression-Lab/Znano-Structured-Telemetry-Compression/tree/main/docs/benchmarks/2026-12-01-nanov31-vs-znano-v4) · [Application benchmarks](https://github.com/Zetako-Compression-Lab/Znano-Structured-Telemetry-Compression/tree/main/docs/benchmarks/2026-12-01-znano-v4) |
| **19 Nov 2026** | **ZCaps** produced 26.4%–29.8% smaller archives than a single Zstandard level 6 stream on four telecom CSV inputs. Zstandard restored the separate load-test file faster. | [Telecom measurements](https://github.com/Zetako-Compression-Lab/Zcaps-Adaptive-lossless-statistical-compressor/blob/main/docs/NOVEMBER-2026-BENCHMARKS.md#telecom-archives--19-november) |
| **12 Nov 2026** | **ZCaps** produced 150.4 MB of archives versus 182.1 MB with Zstandard on the frozen ZMDC corpus. The same test measured faster encoding and restoration with Zstandard. | [ZMDC measurements](https://github.com/Zetako-Compression-Lab/Zcaps-Adaptive-lossless-statistical-compressor/blob/main/docs/NOVEMBER-2026-BENCHMARKS.md#zmdc-1g-v10--12-november) |
| **13 Oct 2026** | **ZPulse research** reduced traffic by 15.51% with full ACK batches on a clean simulated link. The same batching limit increased traffic by 13.66% in a 70% ACK-loss test. | [ACK coalescing experiments](https://github.com/Zetako-Compression-Lab/ZPulse-ultra-low-bandwidth-communication/blob/main/research/ack-coalescing-experiments.md) |

## Engineering portfolio

### Products

| Project | What it does | Where to start |
| --- | --- | --- |
| **ZNano** | Lossless compression for structured telemetry and constrained devices | [ZNano v4 evidence and earlier validation](https://github.com/Zetako-Compression-Lab/Znano-Structured-Telemetry-Compression) |
| **ZCaps** | Lossless compression for structured and scientific data with selective access | [Benchmark index](https://github.com/Zetako-Compression-Lab/Zcaps-Adaptive-lossless-statistical-compressor/blob/main/docs/BENCHMARKS.md) |
| **ZChain** | Lossless compression for blockchain data and native serialization formats | [Supported integrations and benchmarks](https://github.com/Zetako-Compression-Lab/ZChain-blockchain-native-lossless-compression-engine) |
| **ZNode** | Self-hosted collaboration with messaging, files, meetings and governed AI | [v2.84 release notes](https://github.com/Zetako-Compression-Lab/Znode-sovereign-workspace-infrastructure/blob/main/docs/RELEASE_V2_84.md) · [v2.83 public demo](https://demo.zetako.ai/splash) |

### Research and open data

- **ZPulse** studies communication over very low-bandwidth links. [October research archive](https://github.com/Zetako-Compression-Lab/ZPulse-ultra-low-bandwidth-communication/tree/main/research)
- **Zsat** studies lossless compression of space mission data. [First public research note](https://github.com/Zetako-Compression-Lab/.github/blob/main/research/ZSAT_LANDSAT_STM32H743_2026-12-04.md)
- **ZMDC** is an open, deterministic benchmark corpus. The frozen v1.0 release contains 13 primary files spanning nine workload families. [Download, manifest and checksums](https://github.com/Zetako-Compression-Lab/zetako-modern-data-corpus/releases/tag/v1.0.0)

## Earlier reference results

- **ZNano** · The August host CLI test measured a 56.32% mean reduction across ten SHA-256-verified structured rows. The October work covers ESP32-C3 emulation, FPGA simulation and formal verification. [August benchmark](https://github.com/Zetako-Compression-Lab/Znano-Structured-Telemetry-Compression/blob/main/docs/BENCHMARKS_2026-08-15.md) · [Earlier validation](https://github.com/Zetako-Compression-Lab/Znano-Structured-Telemetry-Compression#earlier-validation)
- **ZCaps** · The original ZMDC comparison measured 150.05 MB using its own configuration. The index also links the heterogeneous, genomics, selective-access and parallelism campaigns. [Original comparison](https://github.com/Zetako-Compression-Lab/Zcaps-Adaptive-lossless-statistical-compressor/blob/main/docs/ZMDC-1G.md) · [Benchmark index](https://github.com/Zetako-Compression-Lab/Zcaps-Adaptive-lossless-statistical-compressor/blob/main/docs/BENCHMARKS.md)
- **ZChain** · The Ethereum Reth JSON reference measured 82.37% savings. The supported native Alloy/RLP benchmark used 24 blocks and measured 63.82% savings. [Multi-chain reference](https://github.com/Zetako-Compression-Lab/ZChain-blockchain-native-lossless-compression-engine/blob/main/docs/ZCHAIN_BLOCKCHAIN_C_1_2_0_M4_BENCH_REPORT.md) · [Supported RLP benchmark](https://github.com/Zetako-Compression-Lab/ZChain-blockchain-native-lossless-compression-engine/blob/main/docs/ZCHAIN_8_ETHEREUM_SCHEMA_DIRECT_ALLOY_SUPPORTED_REPORT.md)
- **ZNode** · The published count of 1,613 automated tests was collected for v2.80. [v2.80 release and baseline](https://github.com/Zetako-Compression-Lab/Znode-sovereign-workspace-infrastructure/blob/main/docs/RELEASE_V2_80.md)

Zetako S.à r.l. · Luxembourg · [contact@zetako.ai](mailto:contact@zetako.ai)
