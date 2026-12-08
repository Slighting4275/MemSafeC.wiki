# M15 Scalar Loops and Narrow-Width SIMD

MemSafeC **v15.0.0** completes M15. The freeze on new `sc_*` built-ins and intrinsics stayed active throughout the milestone. [Release notes and gate results](https://github.com/Slighting4275/MemSafeC/blob/v15.0.0/CHANGELOG.md#m15d-verification)

- M15a proves more strided slice accesses, hoists stable slice values, and lowers eligible scalar selections without changing bounds or arithmetic traps.
- M15b vectorizes PCM16 decode, clamp and pack, and widened peak magnitude on SSE2, AVX2, and NEON. `INT16_MIN` contributes 32,768 to the peak.
- M15c serializes Mono PCM16 with unaligned vector loads and stores when full source and destination ranges are disjoint. Overlap, wrap, unproven bounds, and tails retain scalar behavior. Stereo uses its separate interleaving loop.

## Verification

The release gate passed both 135-run `sc_inspect` matrices and all 174 `sc_wav` parity executions. The 18 integer benchmark pairs and all 32 FP kernel bodies on each ISA matched v14.0.0. GDB verification ran under QEMU because host `ptrace` policy blocked native launch.

Each paired WAV comparison used 66 checksum-verified runs pinned to CPU 1. Ratios below are against Plain C `-O3` and lower is faster.

| Target | Mono | Stereo |
|---|---:|---:|
| Native SSE2 | 0.8783× | 0.9614× |
| Native AVX2 | 0.8389× | 0.9376× |
| QEMU AArch64 NEON, TCG-emulated and directional | 1.5447× | 1.4494× |

## Canonical archive

The v15.0.0 `make dist` tarball and matching `.sha256` file are the authoritative release files and supersede the hosts' automatic source snapshots. [GitHub release](https://github.com/Slighting4275/MemSafeC/releases/tag/v15.0.0) · [GitLab release](https://gitlab.com/Slighting4275/MemSafeC/-/releases/v15.0.0)
