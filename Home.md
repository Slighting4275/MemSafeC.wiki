# MemSafeC (`safec23`) Wiki

Welcome to the **MemSafeC** documentation wiki: a standalone, memory-safe **ISO C23** compiler written in strict C23 (`-std=c23`) and built with **Fil-C** (`/opt/fil/bin/filcc`).

The latest tagged release is v9.0.0. The M10 development checkpoint adds small-function inlining, multi-slice vectorization, and opt-in AVX2. [M10 changes and gate results](M10-Native-Optimization)

## Wiki Pages
- [Architecture](Architecture): Compiler pipeline, MIR, and dual backends
- [Safety Model](Safety-Model): Ownership, Polonius borrow checking, arenas, tagged unions, VRP, and Send/Sync
- [Native Cross-Compilation](Native-Cross-Compilation): `TargetInfo`, SSA LIR, x86_64/AArch64 encoders, and ELF64 / PE32+ / Mach-O 64 linkers
- [M10 Native Optimization](M10-Native-Optimization): Inlining, multi-slice SIMD, CPU feature options, and verified benchmarks
- [Diagnostics](Diagnostics): Error code catalog (`SC0001`–`SC0999`)

## Repositories
- **GitHub:** https://github.com/Slighting4275/MemSafeC
- **GitLab:** https://gitlab.com/Slighting4275/MemSafeC
