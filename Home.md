# MemSafeC (`safec23`) Wiki

MemSafeC is a standalone compiler for **Safe C23**, a checked dialect of ISO C23. The compiler is written in C23 and built with Fil-C.

**GD44** — [Forward and backward ownership](Forward-Backward-Ownership) follows a stringified token from pp.c 389 into a later argument and proves in writing what a waiting macro call keeps.
**GD43** — [Scheduled token ownership](Scheduled-Token-Ownership) follows restricted rescan occurrences into raw arguments and records the open original theorem and qualification.
**GD42** — [Generated macro spelling](Generated-Macro-Spelling) compares three ways to produce `widz` and shows which bytes the caller can still read after scanner cleanup.

**GD41** — [Recursive argument ownership](Recursive-Argument-Ownership) follows nested descriptor loans and restoration under explicit service contracts.

**GD40** — [Bindgen argument retirement](Bindgen-Argument-Retirement) follows a cached token through cleanup and resumption.

**GD37** — [Bindgen argument preservation](Bindgen-Argument-Preservation) follows a collected token through storage changes and explains the remaining spelling and suspended caller obligations.

**GD35** — [What bindgen needs after a macro returns](Bindgen-Input-Descriptors) uses a two-line header to explain how a verifier can track every token and still miss the stack length.

**GD31** — [Memory ownership during token pasting](Private-Bindgen-Heap-Logic) follows two variadic macro calls through the preprocessor and explains which recursive caller guarantees remain open.

**GD27** — [Private bindgen macro expansion](Private-Bindgen-Macro-Expansion) explains why a failed expansion can leave a marked cache and how both callers avoid reading the partial result.

**GD26** — [Private bindgen lexer and storage](Private-Bindgen-Lexer) covers the root lexer, dynamic interning and checked growth under documented assumptions. The full private route remains open.

The current release, **v20.0.2**, provides a source archive that builds a compiler reporting `20.0.2` through `--version`, `-V`, and `--help`. [GitHub release](https://github.com/Slighting4275/MemSafeC/releases/tag/v20.0.2) · [GitLab release](https://gitlab.com/Slighting4275/MemSafeC/-/releases/v20.0.2)

**v20.0.1** fixes cleanup after moving an owned field out of a temporary struct. Both backends drop the remaining fields once at the end of the full expression. [Changelog](https://github.com/Slighting4275/MemSafeC/blob/main/CHANGELOG.md)

**GD24** — [Interner caller composition](Interner-Caller-Composition) covers both probe-loop entrances under explicit contracts and adds a verified preprocessing spelling component.

**GD23** — [Interner probe loop](Interner-Probe-Loop) verifies the production lookup loop under an explicit storage contract.

**GD21** — [Typed storage and allocation provenance](Storage-Provenance) covers tag publication, declaration vectors and conditional replay.

**GD20** — [Frontend scope entry](Frontend-Scope-Entry) covers the MIR allocation guard, conditional proof and replay.

**Unreleased on `main`** — [GD19 nested destructor transfers](Nested-Destructor-Transfers) traces a reference through a chain of pointers and shows how to check the recorded copy.

[GD18 destructor helper calls](Destructor-Helper-Calls) explains how the compiler follows writes and returned references across helper calls.

Follow [GD17 destructor transfer checks](Destructor-Transfer-Checks) to trace a reference through two copies and learn why the borrow checker keeps the first invalidation record.

[GD16 repeated arena allocations](Repeated-Arena-Allocations) follows a reference to the first object through three loop iterations. See why the old analysis could miss that reference even when the program returned the expected value.

[GD15 storage and stream proofs](Storage-and-Stream-Proofs) explains when cleanup must keep a reference alive, why a reused descriptor identifies a new stream, and how to replay the checks with Fil-C.

[GD14 overwrite cleanup](Projected-Overwrite-Cleanup) follows the three reads in each loop iteration when a destructor updates another object after an owned field is replaced.

[GD13 partial writes and cleanup](Partial-Writes-and-Cleanup) explains how both backends report the completed prefix in the Linux short-write probe and follows the destructor before arena reset.

[GD12 arena release and partial failures](Arena-Release-Authority) explains which references remain usable across reset and what can survive a failed write or close.

[GD10 reference substitution](Destructor-Reference-Substitution) follows references installed by destructors into surviving storage and explains the earlier allocation failure checks.

[GD9 storage correspondence](Storage-Correspondence) explains the earlier nested-reference model, independent replay and borrowing performance measurements.

[Why cleanup keeps a borrow live](Hidden-Cleanup-Reads) shows how a deferred print can conflict with a later write. Try the inner-scope fix and follow a pointer update through a loop.

[When can a parent write again?](Loan-Multiplicity) follows two references created by the same line of code. Try both exit sequences and see why an early write triggers `SC0401`.

[Ownership across loop iterations](Ownership-Loops) follows GD5 and GD6 through a move, an arena reset and final cleanup. See why a child reference survives the reset and when its parent can write again.

**Unreleased on `verification/msc024-condition-witnesses`** — [How GD4 checks a loop condition](Condition-Witnesses) follows `climb(1, 4)` through three updates and one exit. Learn how to replay the certificate and what the induction covers.

**Unreleased on `verification/msc024-cross-projection`** — [Branch decisions and cleanup](Cross-Projection) explains why a compound-literal assignment now prints `123` and how to replay the signed and unsigned comparison checks.

**On main, unreleased** — [Assignment order and scalar initialization](General-Derivation) walks through the three assignments that print `123456789` and explains how the checker follows a local across branches and cleanup.

[Primitive refinement](Primitive-Refinement) covers direct and cast subscript calls. Both backends print `123456` for that example.

[Deferred reads and frontend simulation](Frontend-Simulation) shows why both backends now build the constant-return example and print `3`.

[Jumps and cleanup](Statement-Semantics) explains how to fix a jump into a sibling block and which variable a deferred expression reads.

[Expression order and cleanup](Expression-Semantics) explains which slice bounds run first and how safety checks track an owned replacement through a returned pointer.

[Recursive borrow analysis](Verified-Summary-Scaling) ran 22.56× faster on the 16-leaf recursive benchmark. All 189 historical borrowing decisions and diagnostics matched. [Safety verification](Safety-Verification) covers the nine passing gates and pending physical target qualification.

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

* [[Indexed interner storage (GD22)|Interner-Invariant]]

[GD25 private bindgen initialization](Private-Bindgen-Initialization) covers all six initializer orders and records the remaining caller obligations.

**GD28** — [Private bindgen spelling](Private-Bindgen-Spelling) covers full-width token coordinates, iterative type emission and the remaining recursive lifetime obligations.

**GD30** — [Private bindgen recursive frames](Private-Bindgen-Recursive-Frames) covers populated temporary scanning, conditional parent preservation and the open caller theorem.

* [[Private bindgen joint induction (GD32)|Private-Bindgen-Joint-Induction]]
