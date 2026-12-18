# MemSafeC (`safec23`) Wiki

MemSafeC is a standalone compiler for **Safe C23**, a checked dialect of ISO C23. The compiler is written in C23 and built with Fil-C.

The current release, **v20.0.2**, provides a source archive that builds a compiler reporting `20.0.2` through `--version`, `-V`, and `--help`. [GitHub release](https://github.com/Slighting4275/MemSafeC/releases/tag/v20.0.2) · [GitLab release](https://gitlab.com/Slighting4275/MemSafeC/-/releases/v20.0.2)

**v20.0.1** fixes cleanup after moving an owned field out of a temporary struct. Both backends drop the remaining fields once at the end of the full expression. [Changelog](https://github.com/Slighting4275/MemSafeC/blob/main/CHANGELOG.md)

All nine Fil-C validation gates passed for clean candidate `fcc7b59` with zero omissions. MSC-024 gains conditional frontend exit-plan selection, initialization and ownership dataflow, cleanup guard and arena destruction correspondence. The proof gate checks 26 production function bodies and eight scoped dispatch sites. Seven observed arena optimizer instances, all nine dedicated native helper checks and 44 concrete linked scenarios retain their original scope. Full frontend-to-binary refinement and same-commit physical target qualification remain open. [Safety verification](Safety-Verification) · [Frontend cleanup proof](https://github.com/Slighting4275/MemSafeC/blob/fcc7b594393a8dbe821a6d1ccbb464b6e2b3825b/docs/FRONTEND_CLEANUP.md) · [Candidate report](https://github.com/Slighting4275/MemSafeC/blob/c9da9c83f5d2dc12294b6c962db3fbfbdff5d04f/docs/verification/fcc7b59.json)

Starting with v20.0.0, MemSafeC requires checked source. Replace `__unsafe` and `--link-obj` with checked source modules, and use lexical arenas for temporary allocation. [Migration guide and runnable example](Migrating-to-v20)

Interactive builds can apply verified fixes for supported safety errors and continue compiling. The control-flow suite compares Fil-C, optimized native, and native with retained bounds checks. [Safety verification and replay](Safety-Model#verification) · [Reviewing safety suggestions](Diagnostics#reviewing-memory-safety-suggestions)

The lifetime suite checks whether an arena-backed borrow passed through a helper in another source file stays valid across a reset. [Arena lifetime fuzzing](Safety-Model#arena-lifetime-fuzzing)

Current C23 support includes alignment queries, checked constant array bounds, `_Generic` in integer `case` labels, standalone forward record declarations, and function-like macros. [Language rules and runnable example](Safety-Model#iso-c23-coverage)

Both backends share the guarded byte-slice call sequence, and the compiler resolves brace-initializer destinations once. C arithmetic uses shared conversions for nominal and machine types. The standalone safety gate now uses the common test plan. [Compiler architecture](Architecture#shared-lowering-decisions-on-main)

v19.0.0 added checked command-line arguments and native file and arena I/O for Apple Silicon and Intel Macs. Native Linux and macOS emit DWARF 5. [M19 release and verification](M19-Mach-O-Checked-Argv)

v18.0.0 added the streaming Safe C23 `sc_pack` tool and improved native scalar loops for irregular integer workloads. [M18 release details, archive, and benchmarks](M18-Irregular-Integer-Optimization)

v17.0.0 adds typed locals, parameters and Safe C23 slices to native DWARF 4. The built-in and intrinsic freeze continues. [M17 release details, archive, and benchmarks](M17-Native-DWARF-Types-and-Variable-Locations)

v16.0.0 adds native stereo PCM16 interleaving and introduces the streaming Safe C23 `sc_img` tool. The built-in freeze stayed active throughout M16. [M16 release details, archive, and benchmarks](M16-Stereo-PCM16-and-Streaming-Image-SIMD)

v15.0.0 adds profile-driven scalar loop hardening and narrow-width SIMD for PCM16 `sc_wav` processing. The built-in freeze stayed active throughout M15. [M15 guide and release verification](M15-Scalar-Loops-and-Narrow-Width-SIMD)

v14.0.0 completed M14 flagship multi-TU dogfooding and end-to-end hardening with the streaming Safe C23 `sc_wav` tool. The freeze on new `sc_*` built-ins and intrinsics stayed active throughout M14. [M14 tool guide and release verification](M14-Flagship-Multi-TU-Dogfooding)

v13.0.0 completed M13 floating-point SIMD auto-vectorization for `float` and `double`. The freeze on new built-ins and intrinsics stayed active throughout M13. [M13 SIMD guide and verification](M13-Floating-Point-SIMD)

v12.0.0 completed M12 lifetime and escape hardening. [M12 lifetime rules and verification](M12-Lifetime-and-Escape-Hardening)

v11.0.0 completed M11 with read-only unwind tables and opt-in DWARF 4 on native Linux x86-64 and AArch64. [M11 debugging guide and gate results](M11-Native-Debugging)

## Wiki Pages
- [Migrating to v20.0.0](Migrating-to-v20) covers checked source builds and lexical arenas.
- [Architecture](Architecture): Compiler pipeline, MIR, and dual backends
- [Safety Model](Safety-Model): Ownership, Polonius borrow checking, arenas, tagged unions, VRP, and Send/Sync
- [Safety Verification](Safety-Verification) covers reproducible gates, measured results, and proof scope.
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
- [M19 Mach-O Checked Argv](M19-Mach-O-Checked-Argv) covers native macOS arguments, file and arena I/O, signatures, and debug bundles.
- [Diagnostics](Diagnostics): Error code catalog (`SC0001`–`SC0999`)

## Repositories
- **GitHub:** https://github.com/Slighting4275/MemSafeC
- **GitLab:** https://gitlab.com/Slighting4275/MemSafeC
