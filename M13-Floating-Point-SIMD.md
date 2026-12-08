# M13 Floating-Point SIMD

M13a–M13d are complete in **v13.0.0**. The freeze on new `sc_*` built-ins and intrinsics stayed active throughout M13. [GitHub tag](https://github.com/Slighting4275/MemSafeC/tree/v13.0.0) · [GitLab tag](https://gitlab.com/Slighting4275/MemSafeC/-/tags/v13.0.0)

## Build a SIMD kernel

An eligible unit-stride slice loop over `float` or `double` vectorizes when range analysis proves its bounds. Use AVX2 only when the deployment CPU and operating system support AVX register state.

```sh
./build/safec23 build --backend=native --target=x86_64-linux-gnu -o build/fp-sse2 program.sc
./build/safec23 build --backend=native --target=x86_64-linux-gnu --cpu-features=avx2 \
  --fp-reassociate -o build/fp-avx2 program.sc
./build/safec23 build --backend=native --target=aarch64-linux-gnu \
  --fp-reassociate -o build/fp-neon program.sc
```

For eligible sums and dot products, opt-in accumulation seeds lane zero with the source accumulator and the other lanes with `-0.0`. AVX2 first adds corresponding lanes from its two 128-bit halves. The horizontal reduction then adds adjacent pairs, followed by a final pair sum for `float`. The scalar tail continues in source order. Trips shorter than a vector use the original scalar loop. [M13 specification](https://github.com/Slighting4275/MemSafeC/blob/v13.0.0/docs/SPEC.md#411-m13--floating-point-floatdouble-simd-auto-vectorization)

## M13a–M13c

- **M13a — Elementwise SSE2 and NEON.** Native code auto-vectorizes single- and multi-slice `float` and `double` addition, subtraction, multiplication, and division in unit-stride loops with proven bounds. M10b's static non-overlap proof or full byte-range runtime guard protects vectorization. Overlap or address wrap enters the original scalar loop at index zero, and unproven bounds retain scalar checks and traps. Scalar and packed `float` both round to binary32. The checkpoint verified portable 128-bit SSE2 and NEON, 33 loop bodies with zero inner-loop spills, reloads, or bounds-trap branches, and 11/11 byte-identical Linux/macOS NEON pairs.
- **M13b — AVX2 and opt-in sums and dots.** `--cpu-features=avx2` enables 256-bit elementwise FP loops with verified `vzeroupper` at vector exits and before direct calls, indirect calls, and returns in YMM-using functions. Default sums and dot products remain scalar and bit-exact. Native `build --fp-reassociate` enables deterministic lane-order SIMD sums and dot products on SSE2, AVX2, and NEON, with `-0.0` in extra lanes and separate rounded multiply and add operations, without FMA contraction. Invalid or duplicate flag uses report `SC0014`.
- **M13c — IEEE-754 differential and debug verification.** One Fil-C-compiled C23 runner in `make test` covers both FP types at lengths 0–33 and eight element offsets, including SIMD-unaligned addresses, with `-0.0`, `±Inf`, quiet and signaling NaNs, subnormals, and cancellation. Backend A (`-O3 -Wall -Wextra -Werror`), native Linux SSE2 and AVX2, QEMU AArch64, Wine Win64, and `--verify-filc` each passed 3,264 bit-exact elementwise comparisons and 8,840 strict sum/dot comparisons. SSE2, AVX2, and NEON each passed another 8,840 opt-in lane-order comparisons. Each configuration passed 32 overlap cases, two adjacent-range controls, and bounds-trap checks. The runner passed 66 range-guard probes across the three ISAs and verified exact DWARF source spans for vector instructions, scalar tails, horizontal reductions, and retained bounds traps, along with `.text` and `.eh_frame` byte-identity with and without `-g`.

## M13d verification

The gate ran at `2bcd440`. Full `make -j4 test` passed M0–M13c with warning-free Backend A under `-Wall -Wextra -Werror`, automated DWARF, `.eh_frame`, and GDB checks, QEMU AArch64, Wine Win64, and Mach-O SHA-256 signature verification. Both baseline and `-g` `sc_inspect` matrices passed 135/135. The x86-64 GDB checks ran under QEMU because the host blocked native ptrace.

All 18 native integer image pairs matched v12.0.0 (`01bb948`) byte-for-byte in `.text` and `.eh_frame` across SSE2, AVX2, and NEON, with and without `-g`. FP elementwise, sum, and dot kernels had byte-identical sections with and without `-g` on all three ISAs. Backend A's emitted benchmark C and compiled `.text` also matched v12.0.0 byte-for-byte. [M13 specification](https://github.com/Slighting4275/MemSafeC/blob/v13.0.0/docs/SPEC.md#411-m13--floating-point-floatdouble-simd-auto-vectorization)

### M13d integer benchmarks

Two blocks of seven sequential `SC_BENCH_AVX2=1 make bench` runs on logical CPU 1 verified checksum exit `76` on every execution. Times are medians and ratios are medians of paired comparisons against Plain C `-O3`.

| Configuration | First wall time | First ns/op | First paired ratio | Repeat wall time | Repeat ns/op | Repeat paired ratio |
|---|---:|---:|---:|---:|---:|---:|
| Plain C `-O3` | 7.27 ms | 0.1420 | 1.0000× | 7.80 ms | 0.1523 | 1.0000× |
| Backend A `-O3` | 7.34 ms | 0.1434 | 1.0056× | 7.99 ms | 0.1561 | 1.0334× |
| `--verify-filc` | 53.98 ms | 1.0542 | 7.2977× | 56.22 ms | 1.0981 | 7.2101× |
| Native x86-64 SSE2 | 9.85 ms | 0.1925 | 1.3418× | 10.15 ms | 0.1982 | 1.2845× |
| Native x86-64 AVX2 | 4.52 ms | 0.0883 | 0.6031× | 4.79 ms | 0.0935 | 0.6228× |

SSE2 and AVX2 met their 1.50× and 1.00× limits in both blocks. Backend A exceeded its 1.00× limit in both blocks. Release review granted a host clock/load jitter waiver based on the byte-identical emitted C and compiled `.text` against v12.0.0.

### M13d paired FP benchmarks

The same kernels ran in scalar and SIMD builds on each target. Each kernel used 11 alternating pairs pinned to CPU 1, with 4,099 elements and 4,096 iterations per sample. All 198 initial pairs passed output and checksum verification. The table gives median paired wall-time speedups.

| Kernel | Native x86-64 SSE2 | Native x86-64 AVX2 | QEMU AArch64 NEON |
|---|---:|---:|---:|
| `float` add | 10.724× | 10.419× | 1.0752× |
| `float` sum | 86.429× | 165.433× | 3.5004× |
| `float` dot | 84.076× | 173.845× | 2.1450× |
| `double` add | 2.636× | 3.228× | 1.0996× |
| `double` sum | 13.676× | 28.444× | 1.0121× |
| `double` dot | 14.177× | 20.209× | 0.8985× |

QEMU's two-lane NEON `double` dot repeat measured 1.0162× by wall time and 1.0253× by process CPU time. The pooled wall-time speedup across 22 pairs was 0.9974×, effectively neutral in this TCG workload.

### M13d Fil-C randomized suite

Seed 0 ran 10,020 mutations plus 20 corpus seeds per target with zero compiler or harness traps, crashes, or Fil-C panics. `make fuzz-replay` resolved all 321 external-dependency cases.

| Target | Checked | Machine-encoded | Calls resolved initially | External cases resolved on replay | Calls resolved after replay |
|---|---:|---:|---:|---:|---:|
| `x86_64-linux-gnu` | 304/304 | 304/304 | 197 | 107/107 | 304/304 |
| `aarch64-linux-gnu` | 304/304 | 304/304 | 197 | 107/107 | 304/304 |
| `x86_64-windows-msvc` | 304/304 | 304/304 | 197 | 107/107 | 304/304 |

## Source archive

The annotated tag `v13.0.0` points to commit `4d68d1117d225c6b0f437823f45ce75a8b6dd772`. Two independent `make dist DIST_REV=v13.0.0` builds from fresh checkouts of the GitHub and GitLab tags produced byte-identical source archives.

| Archive | SHA-256 |
|---|---|
| `safec23-4d68d1117d225c6b0f437823f45ce75a8b6dd772.tar.gz` | `67cd51f3112723953fabc4284cb19334f0012d3a0661230db12d40ec7346e589` |
