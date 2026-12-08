# M11 Native Debugging

M11a–M11d are complete in v11.0.0. The freeze on new `sc_*` built-ins and intrinsics stayed active throughout M11. [v11.0.0 specification](https://github.com/Slighting4275/MemSafeC/blob/v11.0.0/docs/SPEC.md#m11d--m11-gate)

## Build with debug information

`build -g` emits DWARF 4 for native `x86_64-linux-gnu` and `aarch64-linux-gnu`. Backend A forwards `-g` to its C compiler. The driver reports `SC0013` for other commands and unsupported native targets.

```sh
./build/safec23 build -g --backend=native --target=x86_64-linux-gnu \
  -o build/app_debug program.sc
gdb ./build/app_debug
```

In GDB, use `break program.sc:LINE` with a line that contains executable code. Use `run` to reach the breakpoint and `bt` to inspect the stack. For a live slice named `view`, use `print view.len` and `print view.ptr`. For a nonempty slice, use `print view.ptr[0]` to inspect its first element.

## Source locations and call frames

- **M11a** carries file, line, and column spans from AST through LIR to native instructions. Nested M10a inlining retains callee spans and caller call sites. M9/M10 SIMD bodies, scalar tails, and traps retain their source locations. Read-only `.eh_frame` describes the CFA and saved registers at prologues, trap sites, and epilogues on both native Linux targets.
- **M11b** emits non-allocated `.debug_info`, `.debug_abbrev`, `.debug_line`, `.debug_str`, `.debug_ranges`, and `.debug_loc`. These sections describe compilation units, functions, typed parameters and locals, `ptr`/`len` slice structures, CFA-relative stack and register locations, and nested inline call sites.
- **M11c** validates six native `-g` images and 54 `.eh_frame` records with `readelf` and `llvm-dwarfdump --verify`. Scripted `gdb --batch` checks source breakpoints across multi-file fixtures and `tools/sc_inspect/`, ordinary and inline backtraces, bounds, overflow, and division-by-zero traps, and exact scalar, parameter, and slice values. The suite uses `qemu-aarch64 -g` on AArch64 and falls back to `qemu-x86_64 -g` when native ptrace is blocked.

## M11d verification

Full `make test` at `4d67014` passed through M11c with warning-free Backend A (`-Wall -Wextra -Werror`), both DWARF/GDB architectures, QEMU AArch64, Wine Win64, and Mach-O SHA-256 signature verification. Both baseline and `-g` inspector matrices passed 135/135. All 18 native ELF64 pairs produced identical `.text` and `.eh_frame` with and without `-g` across SSE2, AVX2, and NEON. Backend A's emitted C and compiled benchmark `.text` matched v10.0.0 byte-for-byte.

Two sequential seven-run blocks of `SC_BENCH_AVX2=1 make bench` were pinned to CPU 1 and verified checksum exit `76` every run. The table gives medians and paired ratios against Plain C `-O3`.

| Configuration | First block wall time | First block ns/op | First block paired ratio | Repeat wall time | Repeat ns/op | Repeat paired ratio |
|---|---:|---:|---:|---:|---:|---:|
| Plain C `-O3` | 3.83 ms | 0.0748 | 1.0000× | 3.91 ms | 0.0765 | 1.0000× |
| Backend A `-O3` | 3.83 ms | 0.0748 | 1.0039× | 3.82 ms | 0.0747 | 0.9961× |
| `verify-filc` | 29.52 ms | 0.5766 | 7.6772× | 29.21 ms | 0.5705 | 7.5442× |
| Native x86-64 SSE2 | 5.32 ms | 0.1039 | 1.3890× | 5.26 ms | 0.1027 | 1.3701× |
| Native x86-64 AVX2 | 2.42 ms | 0.0473 | 0.6476× | 2.40 ms | 0.0468 | 0.6182× |

SSE2 met its **1.50×** limit and AVX2 met its **1.00×** limit in both blocks. Backend A met its **1.00×** limit in the repeat block. Its pooled median rounded to **1.0000×** across both blocks.

The seed-0 extended Fil-C suite ran 10,020 mutations plus 20 corpus seeds per target with zero compiler or harness traps, crashes, or Fil-C panics. Each of Linux x86-64, Linux AArch64, and Win64 reached 304/304 checked cases and 304/304 machine encodings. Each target resolved 197 calls initially and 107/107 external-dependency cases on replay, for 304/304 final resolutions per target and 321/321 replay resolutions overall.
