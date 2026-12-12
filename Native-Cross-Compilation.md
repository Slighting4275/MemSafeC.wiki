# Native From-Scratch Cross-Compilation

MemSafeC includes a built-in native backend (`--backend=native`) and three concrete cross-linkers with zero dependency on LLVM, `zig cc`, MinGW, `osxcross`, external assemblers, or external linkers.

## Supported Targets (`--target=<triple>`)

| Target Triple | Data Model | `long` | `wchar_t` | `char` Signed | Calling Conv | Page Size | Format |
|---|---|---:|---:|---|---|---:|---|
| `x86_64-linux-gnu` | LP64 | 8 | 4 | signed | SysV AMD64 | 4 KB | ELF64 |
| `aarch64-linux-gnu` | LP64 | 8 | 4 | unsigned | AAPCS64 | 4 KB | ELF64 |
| `x86_64-windows-msvc` | LLP64 | 4 | 2 | signed | Win64 (+32B shadow) | 4 KB | PE32+ |
| `aarch64-macos` | LP64 | 8 | 4 | signed | Apple AAPCS64 | 16 KB | Mach-O 64 PIE |
| `x86_64-macos` | LP64 | 8 | 4 | signed | SysV AMD64 | 4 KB | Mach-O 64 PIE |

## Backend Highlights
- **LIR, Optimizer & Regalloc (`lir.c`, `opt.c`, `regalloc.c`):** Safe function pointers & native indirect calls (`LIR_FUNC_ADDR`, `LIR_CALL_INDIRECT` via `call r11` / `blr x11`), first-class `T[_Slice]` (locals, sub-slices, ABI-aware `{ptr, len}` function parameters and return values, and re-assignment), ABI stack-passed arguments (>6 x86-64 / >4 Win64 / >8 AArch64), multi-byte `struct` copy/assignment and full by-value C ABI `struct` parameters/returns, C-ABI tagged-union overlay layout, C23 `{}` zero-initialization, `<stdckdint.h>` (`ckd_add`/`ckd_sub`/`ckd_mul`), hardware bit intrinsics (`sc_clz64`/`sc_ctz64`/`sc_popcount64`/`sc_bswap64`/`sc_rotl64`/`sc_rotr64`), `sc_fnv1a64` hashing, `switch`, `do-while`, ternary `?:`, short-circuit `&&`/`||`, LIFO `defer`, `goto`/`label`, `mmap`-backed lexical `arena A` + `arena_alloc(A, T)`, `sizeof`, `enum` / `constexpr` globals, `.data` globals and `static` locals, unsigned arithmetic + zero-extending loads, shift-scaled indexing, `_Take`, `--trap-overflow`, IEEE-754 double FP (SSE2 on x86-64, ARMv8-A FP/SIMD on AArch64, including `sc_sqrt`/`sc_fabs`), constant folding, constant-branch folding, CFG unreachable-block pruning, algebraic peepholes, SSA copy propagation, DCE, and loop-weighted register allocation with CFG liveness, small-function inlining, and guarded multi-slice SIMD. [M10 native optimization](M10-Native-Optimization)
- **ELF64 (`link_elf.c`):** Emits runnable Linux `x86_64` and `aarch64` executables with `.text` + `.rodata` string literals + W^X RW `.data` mutable/initialized globals, `--static-syscall` Linux CRT mode with `main(argc, argv)` CLI arguments, `sc_print` / `sc_print_i64` / `sc_print_u64` / `sc_print_hex64` / `sc_print_f64` / `sc_strlen` / `sc_str_eq` / `sc_parse_i64`, `sc_memcpy` / `sc_memset` / `sc_memcmp`, `sc_write_stdout` / `sc_write_stderr` (`SYS_write`), `sc_read_stdin` (`SYS_read`), `sc_open_read` / `sc_open_write` / `sc_read_fd` / `sc_write_fd` / `sc_close_fd` / `sc_rename` / `sc_unlink` (`SYS_openat`/`SYS_close`/`SYS_renameat2`/`SYS_unlinkat`), lexical arena mapping (`SYS_mmap` / `SYS_munmap`), `sc_clock_ns` (`SYS_clock_gettime`), `sc_getpid` (`SYS_getpid`), `sc_getrandom` (`SYS_getrandom`), `sc_sleep_ms` (`SYS_nanosleep`), and `sc_exit` (`SYS_exit_group`), verified natively and under `qemu-aarch64`.
- **PE32+ (`link_pe.c`).** Emits Win64 `.exe` binaries with `mainCRTStartup`, `kernel32.dll` and `ucrtbase.dll` imports, `.rdata` string literals, `.data` globals, `.pdata` and `.xdata` unwind records, and inline stack probes.
- **Mach-O 64 (`link_macho.c` + `sha256.c`):** Emits macOS 12+ PIE executables with `__PAGEZERO`, `__TEXT` (`__text` + `__cstring`), `__DATA` (`__data`), `__LINKEDIT`, `LC_DYLD_CHAINED_FIXUPS`, `LC_DYLD_EXPORTS_TRIE`, and a built-in FIPS 180-4 SHA-256 ad-hoc `LC_CODE_SIGNATURE` (`CS_ADHOC | CS_LINKER_SIGNED`).

## x86-64 CPU features

Native x86-64 uses SSE2 by default. Set `--cpu-features=avx2` with `build --backend=native` to enable 256-bit SIMD when the deployment CPU and OS support AVX2. [Feature gate and verification results](M10-Native-Optimization)

## Native source debugging and unwind

Native Linux x86-64 and AArch64 emit read-only `.eh_frame` unwind tables for the entry trampoline and generated functions. Starting with v19.0.0, `build --backend=native -g` emits DWARF 5 on both Linux and macOS. macOS builds write a matching `.dSYM` bundle alongside the signed executable. [M19 native macOS guide](M19-Mach-O-Checked-Argv)
