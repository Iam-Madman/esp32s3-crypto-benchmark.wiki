# Welcome to the esp32s3-crypto-benchmark wiki!
## esp32s3-crypto-benchmark

ESP-IDF v6.1 firmware that benchmarks legacy (pre-PQC) cryptography on an
ESP32-S3 and reports cycles, latency, throughput, cycles/byte, heap/stack and
acceleration flags.

## Status

- **Stage 1 complete** — legacy baseline measured, 1,703 rows, zero failures.
- **Stage 2 not started** — post-quantum cost is out of scope for this repo.

## Roadmap

| Item | State |
|---|---|
| Firmware measurement engine | ✅ Done |
| Dataset browser + campaign sweep | ✅ Done |
| PZEM-004T live payload | ✅ Done |
| PQC (ML-KEM / ML-DSA) porting | ⬜ Not planned |
| Software-only vs accelerator A/B | ⬜ Not planned |

## Quick links

- [README](https://github.com/<you>/esp32s3-crypto-benchmark) — overview, quickstart
- [Build](Build) — toolchain, flashing
- [Dashboard](Dashboard) — UI walkthrough, API
- [Measurement](Measurement) — metric contract
- [Results](Results) — Stage-1 findings
- [Dataset](Dataset) — cleaning and on-device browser
- [PZEM](PZEM) — wiring and diagnostics
- [Contributing](Contributing) — conventions