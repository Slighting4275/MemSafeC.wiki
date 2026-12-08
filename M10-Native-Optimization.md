# M10 Native Optimization

This page records the M10 development checkpoint `435c253`. The latest tagged release is v9.0.0. The freeze on new `sc_*` built-ins and intrinsics stayed active throughout M10. [M10 specification](https://github.com/Slighting4275/MemSafeC/blob/main/docs/SPEC.md#m10d--m10-gate)

## Inlining and SIMD

- The native LIR inliner uses a cost budget for small, non-recursive direct calls. It preserves argument and return semantics, side-effect order, trap order, and existing bounds proofs.
- SSE2 and NEON vectorize eligible unit-stride loops for elementwise integer operations and dot products, including signed and unsigned 32-to-64-bit widening. The legality pass uses M6a VRP bounds proofs. The byte-range guard sends potentially overlapping writes to the scalar loop. Incomplete vectors use a scalar tail. Unproven bounds and arithmetic that can trap under `--trap-overflow` preserve their scalar checks.
- Native x86-64 defaults to 128-bit SSE2. AVX2 uses eight 32-bit or four 64-bit lanes per YMM register and clears the upper halves at vector exits, calls, and returns. The allocator retains scalar execution if the vector body would need spills.

## Enable AVX2

Use `--cpu-features=avx2` with `build --backend=native` on an x86-64 target. The deployment CPU and OS must support AVX2. Use `--cpu-features=sse2` to request the default explicitly. The driver reports `SC0012` for an invalid, duplicate, or incompatible CPU feature option.

```sh
./build/safec23 build --backend=native --target=x86_64-linux-gnu \
  --cpu-features=avx2 -o build/app program.sc
```

## Gate results

`make test` passed through M10c, including 135/135 `sc_inspect` parity runs and Mach-O SHA-256 signature verification. Each SIMD configuration passed 5,168 kernel cases at lengths 0–33 and eight element offsets. The configurations were Backend A under `-Wall -Wextra -Werror`, Linux x86-64 SSE2 and AVX2, QEMU AArch64, Wine Win64, and `verify-filc`.

The benchmark loop has 11 instructions with SSE2, seven with AVX2, and six with NEON. Disassembly confirmed zero spills, reloads, or bounds-trap branches inside 40 checked loop bodies. The ten NEON bodies matched byte-for-byte between `aarch64-linux-gnu` and `aarch64-macos`.

Seven sequential `SC_BENCH_AVX2=1 make bench` runs on logical CPU 1 each measured 51.2 million slice operations per build and verified checksum exit `76`.

| Build | Median wall time | Median ns/op | Median paired ratio vs Plain C `-O3` |
|---|---:|---:|---:|
| Plain C `-O3` | 5.87 ms | 0.1146 | 1.0000× |
| Backend A `-O3` | 5.85 ms | 0.1142 | 0.9991× |
| `verify-filc` | 43.69 ms | 0.8533 | 7.4380× |
| Native x86-64 SSE2 | 7.97 ms | 0.1556 | 1.3451× |
| Native x86-64 AVX2 | 3.64 ms | 0.0711 | 0.6231× |

The QEMU AArch64 11.1.4 comparison used 11 alternating pairs per workload on CPU 1. Both builds matched each checksum, output, and exit status.

| Workload | v9.0.0 median | M10d median | Median paired speedup |
|---|---:|---:|---:|
| `sc_inspect` ELF64, 1 MiB | 43.885 ms | 23.162 ms | 1.9024× |
| `sc_inspect` PE32+, 1 MiB | 47.837 ms | 25.858 ms | 1.8491× |
| `sc_inspect` Mach-O, 1 MiB | 43.827 ms | 23.006 ms | 1.9050× |
| Signed widening dot | 131.768 ms | 29.652 ms | 4.4673× |
| Unsigned widening dot | 131.550 ms | 29.000 ms | 4.5324× |

The seed-0 Fil-C randomized run processed 10,020 mutations plus 20 corpus seeds per target with zero compiler or harness traps, crashes, or Fil-C panics. Each of Linux x86-64, Linux AArch64, and Win64 reached machine encoding and call resolution for all 304 checked cases. `make fuzz-replay` resolved all 321 external-dependency cases.
