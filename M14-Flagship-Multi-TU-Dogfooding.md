# M14 Flagship Multi-TU Dogfooding

M14a–M14d are complete in **v14.0.0**. The freeze on new `sc_*` built-ins and intrinsics stayed active throughout M14. [GitHub tag](https://github.com/Slighting4275/MemSafeC/tree/v14.0.0) · [GitLab tag](https://gitlab.com/Slighting4275/MemSafeC/-/tags/v14.0.0)

## Build and run sc_wav

`sc_wav` writes a PCM16 WAV to stdout and reports frame count, peak magnitude, and sum of squares on stderr. Choose `half`, `unity`, or `double` gain. Unity is the default.

```sh
make
./build/safec23 build --backend=native --target=x86_64-linux-gnu -o build/sc_wav \
    tools/sc_wav/main.sc tools/sc_wav/riff.sc tools/sc_wav/dsp.sc
./build/sc_wav input.wav half > filtered.wav
```

Use `--cpu-features=avx2` for supported x86-64 systems, or select `--target=aarch64-linux-gnu` or `--target=x86_64-windows-msvc` for those systems. Use an `.exe` output name for Win64. Check the exit status before using a redirected WAV, because late validation or I/O errors can occur after streaming starts. [Tool guide](https://github.com/Slighting4275/MemSafeC/blob/v14.0.0/tools/sc_wav/README.md)

## M14a–M14c

- **M14a — Streaming Safe C23 WAV tool.** [`tools/sc_wav/`](https://github.com/Slighting4275/MemSafeC/tree/v14.0.0/tools/sc_wav) streams mono or stereo PCM16 in 1,024-frame blocks on Linux x86-64, Linux AArch64, and Win64. `main.sc` handles the CLI and I/O, `riff.sc` validates and writes RIFF/WAVE headers, and `dsp.sc` applies half, unity, or double binary32 gain, clamps and truncates to PCM16, and computes per-channel peak magnitude and 64-bit sum of squares. The tool exercises M12 arenas and cross-TU slice returns, M10a helper inlining, M13 FP gain SIMD, and M9/M10 widening integer SIMD using existing built-ins.
- **M14b — Parity, debugging, and compiler fixes.** `make test` runs 174 parity executions across Backend A (`-O3 -Wall -Wextra -Werror`), native SSE2, native AVX2, QEMU AArch64, Wine Win64, and `--verify-filc`. The suite checks output WAV SHA-256, stdout, stderr, and exit status, including 21 malformed-input cases per configuration. DWARF 4, `.eh_frame`, and scripted GDB checks cover `riff.sc` and the inlined `pcm16_sample` helper. Targeted regressions cover cross-TU record and enum merging with deduplicated DWARF file indices (`SC0227` for conflicting duplicates), proven byte extents on audited I/O built-ins (`SC0225` still enforced), and disjoint array-field MIR projections through arena pointers.
- **M14c — Production SIMD audit and paired benchmarks.** Widening sum of squares reuses one sample-vector load. The audit verified all 12 vector bodies were free of inner-loop spills, reloads, and bounds-trap branches. The two gain loops and sum-of-squares loop use 6 and 10 instructions respectively on AVX2 and 7 each on NEON. All three Linux/macOS NEON pairs matched byte-for-byte. The AVX2 audit checked `vzeroupper` at vector exits and upper-lane cleanup on paths to calls and returns. `make bench-sc-wav` verified output WAV SHA-256 and stderr metrics in all 66 pairs on approximately 16 MiB PCM16 workloads against Plain C `-O3`.

| `sc_wav` configuration | Mono speedup | Stereo speedup |
|---|---:|---:|
| Native x86-64 SSE2 | 6.2135× | 4.8961× |
| Native x86-64 AVX2 | 6.1837× | 4.9201× |
| QEMU AArch64 NEON | 2.6233× | 1.9323× |

## M14d verification

The gate ran at `d357b7e`. Full `make -j4 test` passed M0–M14c with warning-free Backend A (`-Wall -Wextra -Werror`), 135/135 `sc_inspect` runs in each of the baseline and `-g` matrices, 174/174 `sc_wav` parity executions, automated DWARF, `.eh_frame`, and GDB checks, QEMU AArch64, Wine Win64, and Mach-O SHA-256 signature verification. The x86-64 GDB checks used QEMU when host ptrace blocked native launch.

All 18 integer and six FP benchmark image pairs matched v13.0.0 (`4d68d11`) byte-for-byte in `.text` and `.eh_frame` across SSE2, AVX2, and NEON, with and without `-g`. `sc_wav` had byte-identical `.text` and `.eh_frame` with and without `-g` on all three ISAs. Backend A's emitted benchmark C and compiled `.text` matched v13.0.0 in both benchmark blocks. [M14 specification](https://github.com/Slighting4275/MemSafeC/blob/v14.0.0/docs/SPEC.md#412-m14--flagship-multi-tu-dogfooding--end-to-end-hardening)

### M14d integer benchmarks

Two blocks of seven sequential `SC_BENCH_AVX2=1 make bench` runs pinned to logical CPU 1 verified checksum exit `76` on every run. Wall times and ns/op are medians. Ratios are medians of the paired comparisons against Plain C `-O3`.

| Configuration | First wall time | First ns/op | First paired ratio | Repeat wall time | Repeat ns/op | Repeat paired ratio |
|---|---:|---:|---:|---:|---:|---:|
| Plain C `-O3` | 6.39 ms | 0.1248 | 1.0000× | 6.30 ms | 0.1230 | 1.0000× |
| Backend A `-O3` | 6.49 ms | 0.1267 | 1.0226× | 6.37 ms | 0.1245 | 1.0040× |
| `--verify-filc` | 47.22 ms | 0.9222 | 7.3866× | 47.40 ms | 0.9258 | 7.4694× |
| Native x86-64 SSE2 | 8.47 ms | 0.1654 | 1.3601× | 8.36 ms | 0.1633 | 1.3439× |
| Native x86-64 AVX2 | 3.91 ms | 0.0763 | 0.6142× | 3.90 ms | 0.0763 | 0.6244× |

SSE2 and AVX2 met their 1.50× and 1.00× limits in both blocks. Backend A exceeded its 1.00× limit in both blocks. Release review granted a host timer jitter waiver based on the byte-identical emitted C and compiled `.text` against v13.0.0.

### M14d Fil-C randomized suite

Seed 0 ran 10,020 mutations plus 20 corpus seeds per target with zero compiler or harness traps, crashes, or Fil-C panics. `make fuzz-replay` resolved all 321 external-dependency cases. Each target accepted one fewer input than v13.0.0 because the M14b fix rejects a duplicate `IntView` tag with `SC0227`.

| Target | Checked | Machine-encoded | Calls resolved initially | External cases resolved on replay | Calls resolved after replay |
|---|---:|---:|---:|---:|---:|
| `x86_64-linux-gnu` | 303/303 | 303/303 | 196 | 107/107 | 303/303 |
| `aarch64-linux-gnu` | 303/303 | 303/303 | 196 | 107/107 | 303/303 |
| `x86_64-windows-msvc` | 303/303 | 303/303 | 196 | 107/107 | 303/303 |

## Source archive

The annotated tag `v14.0.0` points to commit `b06351123da7dbb4927063bf7010ced1e5aa5968`. Two independent `make dist DIST_REV=v14.0.0` builds from fresh checkouts of the GitHub and GitLab tags produced byte-identical source archives.

| Archive | SHA-256 |
|---|---|
| `safec23-b06351123da7dbb4927063bf7010ced1e5aa5968.tar.gz` | `9236b491c4d9238e666694214b32209235cbd7083e23acad0054626db9ee0455` |
