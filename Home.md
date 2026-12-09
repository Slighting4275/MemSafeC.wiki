# MemSafeC (`safec23`) Wiki

Welcome to the **MemSafeC** documentation wiki: a standalone, memory-safe **ISO C23** compiler written in strict C23 (`-std=c23`) and built with **Fil-C** (`/opt/fil/bin/filcc`).

The current release, **v18.0.0**, adds the streaming Safe C23 `sc_pack` tool and improves native scalar loops for irregular integer workloads. The built-in and intrinsic freeze continues. [M18 release details, archive, and benchmarks](M18-Irregular-Integer-Optimization)

v17.0.0 adds typed locals, parameters and Safe C23 slices to native DWARF 4. The built-in and intrinsic freeze continues. [M17 release details, archive, and benchmarks](M17-Native-DWARF-Types-and-Variable-Locations)

v16.0.0 adds native stereo PCM16 interleaving and introduces the streaming Safe C23 `sc_img` tool. The built-in freeze stayed active throughout M16. [M16 release details, archive, and benchmarks](M16-Stereo-PCM16-and-Streaming-Image-SIMD)

v15.0.0 adds profile-driven scalar loop hardening and narrow-width SIMD for PCM16 `sc_wav` processing. The built-in freeze stayed active throughout M15. [M15 guide and release verification](M15-Scalar-Loops-and-Narrow-Width-SIMD)

v14.0.0 completed M14 flagship multi-TU dogfooding and end-to-end hardening with the streaming Safe C23 `sc_wav` tool. The freeze on new `sc_*` built-ins and intrinsics stayed active throughout M14. [M14 tool guide and release verification](M14-Flagship-Multi-TU-Dogfooding)

v13.0.0 completed M13 floating-point SIMD auto-vectorization for `float` and `double`. The freeze on new built-ins and intrinsics stayed active throughout M13. [M13 SIMD guide and verification](M13-Floating-Point-SIMD)

v12.0.0 completed M12 lifetime and escape hardening. [M12 lifetime rules and verification](M12-Lifetime-and-Escape-Hardening)

v11.0.0 completed M11 with read-only unwind tables and opt-in DWARF 4 on native Linux x86-64 and AArch64. [M11 debugging guide and gate results](M11-Native-Debugging)

## Wiki Pages
- [Architecture](Architecture): Compiler pipeline, MIR, and dual backends
- [Safety Model](Safety-Model): Ownership, Polonius borrow checking, arenas, tagged unions, VRP, and Send/Sync
- [Native Cross-Compilation](Native-Cross-Compilation): `TargetInfo`, SSA LIR, x86_64/AArch64 encoders, and ELF64 / PE32+ / Mach-O 64 linkers
- [M10 Native Optimization](M10-Native-Optimization): Inlining, multi-slice SIMD, CPU feature options, and verified benchmarks
- [M11 Native Debugging](M11-Native-Debugging): DWARF 4, unwind tables, GDB examples, and release verification
- [M12 Lifetime and Escape Hardening](M12-Lifetime-and-Escape-Hardening): Backing storage, nested structs, arena reset and free, and lifetime checks across calls
- [M13 Floating-Point SIMD](M13-Floating-Point-SIMD): Elementwise SSE2, AVX2, and NEON, opt-in sums and dot products, and IEEE-754 verification
- [M14 Flagship Multi-TU Dogfooding](M14-Flagship-Multi-TU-Dogfooding) covers the streaming WAV tool, compiler fixes, verification, and paired benchmarks.
- [M15 Scalar Loops and Narrow-Width SIMD](M15-Scalar-Loops-and-Narrow-Width-SIMD) covers scalar loop hardening, PCM16 SIMD, and release verification.
- [M16 Stereo PCM16 and Streaming Image SIMD](M16-Stereo-PCM16-and-Streaming-Image-SIMD) covers the image tool, compiler changes, and release verification.
- [M17 Native DWARF Types and Variable Locations](M17-Native-DWARF-Types-and-Variable-Locations) covers live debugger values and the release verification.
- [M18 Irregular Integer Optimization](M18-Irregular-Integer-Optimization) covers pack framing and CRC32, scalar bounds proofs, benchmarks, and release verification.
- [Diagnostics](Diagnostics): Error code catalog (`SC0001`–`SC0999`)

## Repositories
- **GitHub:** https://github.com/Slighting4275/MemSafeC
- **GitLab:** https://gitlab.com/Slighting4275/MemSafeC
