# Safety Verification

The Fil-C-only validation plan tracks 28 permanent safety invariants. Ten have explicitly partial coverage. Each entry links to the implementation, existing regressions, mathematical assumptions, and the acceptance criteria that remain. The certificate verifiers are written in strict C23 and built with Fil-C, like the compiler and the other verification tools. [Verification dashboard](https://github.com/Slighting4275/MemSafeC/blob/main/docs/VERIFICATION_STATUS.md) · [MSC-024 frontend cleanup](https://github.com/Slighting4275/MemSafeC/blob/fcc7b594393a8dbe821a6d1ccbb464b6e2b3825b/docs/FRONTEND_CLEANUP.md) · [MSC-024 arena composition](https://github.com/Slighting4275/MemSafeC/blob/f9fcf8d7c133621511d97934ac84391bcee6421a/docs/ARENA_COMPOSITION.md) · [Native arena refinement](https://github.com/Slighting4275/MemSafeC/blob/32ad56d2ae930a8b47762f6fd1e25d6923110510/docs/NATIVE_ARENA_REFINEMENT.md)

## Current development results

[GD40](Bindgen-Argument-Retirement) checks argument retirement and resumption for two restricted production families. All 27 required gate executions passed across three builds, along with the seven separate safety checks. General recursive ownership and full platform qualification remain open.

[GD35](Bindgen-Input-Descriptors) checks the caller's input descriptor at all eight successful and seven failed-path cleanup observations. Both paste loops have a conditional proof of operand positions. Complete coverage of live objects and the permissions needed to overwrite an operand remain open.

[GD27](Private-Bindgen-Macro-Expansion) checks five outcomes of recursive macro argument expansion. The [initialization](Private-Bindgen-Initialization) and [root lexer](Private-Bindgen-Lexer) checks still pass. The full private route remains open across nested storage changes, parsing and final use.

[GD23](Interner-Probe-Loop) completes the production interner probe loop under its storage contract. All nine local gates passed. Caller proofs and universal scope-entry qualification remain open.

[GD19](Nested-Destructor-Transfers) restores missing copies through nested fields. All nine local gates passed on `18f023e`. The 92 conditional whole-function checks leave two strict helper assumptions open. No production primitive has universal qualification yet.

[GD18](Destructor-Helper-Calls) checks exported references after temporary region storage is freed. All nine local gates passed on `a7824e8`. Complete caller coverage and physical qualification remain open.

[GD17](Destructor-Transfer-Checks) passed all nine local gates with zero omissions on `b254bea`. All 321 saved decisions matched GD16. The two helper laws hold for represented rows. Complete caller coverage, general release authority, four physical target runs and independent assessment remain open.

[GD16](Repeated-Arena-Allocations) passed all nine local gates with zero omissions on `773f444`. It preserves older references across repeated arena allocations and proves that alignment padding fits the reserved space. The walkthrough covers the production regression and independent certificate replay.

GD15 passed all nine local gates with zero omissions on `8c61e71`. The checks cover disjoint storage intervals, weak updates, cleanup demand and stream ownership across descriptor reuse. All 321 saved decisions matched GD14. [Replay the checks](Storage-and-Stream-Proofs) · [Gate results](https://github.com/Slighting4275/MemSafeC/blob/7c0429cb9a376333146246b56476fc27fb8be1a2/docs/verification/gd15/gates.json)

GD14 passed all nine local gates with zero omissions on `24d21b4`. The compiler now tracks the old destructor’s effects after the replacement store. The example printed `199299399` on Linux x86-64, under AArch64 QEMU and under Windows Wine. The two macOS targets were cross-built. [GD14 walkthrough](Projected-Overwrite-Cleanup) · [Gate results](https://github.com/Slighting4275/MemSafeC/blob/e224e806f74d716dee3760a4bf3093906c710e20/docs/verification/gd14/gates.json)

GD13 passed all nine local gates with zero omissions at `81eda1e`. It corrected the three-byte Linux short-write result and executed the retained arena destructor body in the native LIR replay. Both review archives reconstructed byte-for-byte and passed independent local replay. [GD13 replay and proof scope](Partial-Writes-and-Cleanup) · [Gate report](https://github.com/Slighting4275/MemSafeC/blob/f383d0375dd5ee2ca7c7a8e8f229ebcfebfd0e72/docs/verification/gd13/gates.json)

GD12 passed all nine local gates with zero omissions at `d0323a4`. Independent replay matched 512 reset and free decisions. A scoped Linux file-limit test confirmed that a reported write failure can leave a partial file. All 2,928 historical code-generation comparisons matched. [GD12 replay and proof scope](Arena-Release-Authority) · [GD12 gate report](https://github.com/Slighting4275/MemSafeC/blob/ff851997014bef895082f2309b0eee18987ece29/docs/verification/gd12/gates.json)

MSC-024 remains partial. The compiler still needs a general proof that each release has valid arguments and that every applicable runtime failure preserves safety. Physical runs on Linux AArch64, Windows x86-64 and both macOS architectures, plus independent assessment, remain pending. [GD15 qualification record](https://github.com/Slighting4275/MemSafeC/blob/7c0429cb9a376333146246b56476fc27fb8be1a2/docs/verification/gd15/report.md)

## Earlier MSC-024 results

GD10 passed all nine local gates with zero omissions at `25a7274`. It automatically derives both surviving origin masks required by the guarded destructor copy, verifies the post-cleanup conflict regressions, and extends loop and runtime failure evidence. The 330-byte standalone certificate rejected 661 malformed inputs. All 321 historical saved decisions and 2,928 code-generation comparisons matched. [GD10 replay and proof scope](Destructor-Reference-Substitution) · [Gate report](https://github.com/Slighting4275/MemSafeC/blob/15e53f57a046261196d229ae878c655edea37d02/docs/verification/gd10/gates.json)

MSC-024 remains partial. The release reporter returned 1 and Make returned 2 because same-source physical qualification is pending. Linux x86-64 ran on hardware, Linux AArch64 under QEMU and Windows x86-64 under Wine. Both macOS architectures were cross-built. Complete runtime service correspondence and independent external review remain open. [Original acceptance requirements](https://github.com/Slighting4275/MemSafeC/blob/15e53f57a046261196d229ae878c655edea37d02/docs/verification/gd10/completion.tsv)

GD9 passed all nine local gates with zero omissions at `756decb`. Its independent checker derives nested reference holders and checks a guarded destructor read and integer write. The sibling-reference copy discrepancy identified by GD9 is corrected by GD10 in the admitted projected-copy domain. [GD9 historical replay and proof scope](Storage-Correspondence)

[GD8 alias-sensitive updates](Hidden-Cleanup-Reads) passed all nine gates with zero omissions at `d307b29`. The checker compares required references at 229 solver boundaries, including destructor and deferred reads. All 269 historical borrowing decisions and 2,928 code-generation comparisons matched GD7. MSC-024 remains partial pending broader proof coverage, physical runs and independent review.

[GD7 loan multiplicity](Loan-Multiplicity) passed all nine local gates with zero omissions at `cfbea8e`. All 269 historical borrowing decisions and 2,928 code-generation comparisons matched GD6. The proof covers a specific loop with two surviving shared loans. MSC-024 remains partial.

[GD6 projected ownership](Ownership-Loops) passed all nine local gates with zero omissions at `30021c9`. All 2,928 code-generation comparisons matched GD5. MSC-024 remains partial. Linux AArch64 and Windows x86-64 ran under QEMU and Wine respectively. Both macOS targets were cross-built. Those four targets still need same-source physical runs, and independent external review remains open.

[GD4 condition witnesses](Condition-Witnesses) passed all nine local gates with zero omissions at `adac849`. All 269 borrowing decisions and 2,928 code-generation comparisons matched GD3. The release reporter returned 1 and Make returned 2 because same-source physical evidence is incomplete. Independent external review remains open.

The separate legacy suites reported zero failures and four unsupported groups for `make test`, three for `make pre-tag`. With the archived corpus, `make verify-saved-decisions` matched 261 encodings, 57 expected diagnostics and three unsupported native wide-integer cases. The strict encoding gate still requires all 321 cases to encode.

## Earlier GD3 measurements

[GD3 on `verification/msc024-cross-projection`](Cross-Projection) passed all nine gates with zero omissions at `3a43d8e`. All 269 borrowing decisions and 2,928 code-generation comparisons matched GD2. Physical qualification remains pending. The reporter returned 1 and Make returned 2.

## Earlier GD1 measurements

[Implementation `0b9c208`](General-Derivation) passed all nine gates with zero omitted cases. The validation reporter returned 1 and Make returned 2 because physical target evidence for the same commit is incomplete. Linux x86-64 ran on hardware, Linux AArch64 under QEMU and Windows x86-64 under Wine. Both macOS targets were cross-built only.

[General derivation](General-Derivation) checks active scalar locals at 601 points in 11 function graphs. All 2,928 historical code-generation comparisons matched the parent. Two clean source builds replayed the certificates. Host compiler binaries still vary across builds.

[Frontend simulation](Frontend-Simulation) checks conditional induction and compares 24 combined execution paths with safety MIR. [Jumps and cleanup](Statement-Semantics) covers 64 executions and 10,556 ordered MIR events. All 269 historical decisions and diagnostics matched the parent. The inventory includes 71 conditional whole-source refinements across 1,324 production definitions. Complete executable proofs remain at zero.

[Expression order and cleanup](Expression-Semantics) covers nested ranges, computed destinations and scalar calls.

[Recursive borrow analysis](Verified-Summary-Scaling) explains the earlier optimization. The paired CPU 3 benchmark for 16 leaves measured 4.534 ms on the parent and 4.465 ms on this candidate. C23 emission on CPU 7 remained about 6% slower in two repeated comparisons.

## Reproduce the checks

Run the following from a clean checkout with Fil-C installed at `/opt/fil/bin/filcc`.

```console
make verify-filc-policy verify-gd3
make verify-gd2
make verify-general-derivation
make verify-primitive-refinement
make verify-frontend-simulation
make verify-statement-semantics
make verify-validator-soundness
make verify-validator-refinement
make verify-validator-acceptance
make verify-proofs
make -j4 safety-validation
VERIFY_CROSS=1 make -j4 release-validation
```

The acceptance command replays the model proof, the six earlier function refinements and the source checks for the direct LIR acceptance path. The release command adds Linux AArch64 execution under QEMU, Windows x86-64 execution under Wine, and QEMU vector probes. The report directory under `build/verification.*/` records the commit, source manifests, environment, commands, and results. The release command returns a failure status when required qualification evidence is missing, even when every executed gate passes. [Validation guide](https://github.com/Slighting4275/MemSafeC/blob/d6d9b75568557761a021fbe7c19b001946a01a7b/docs/SAFETY_VALIDATION.md)

## Earlier frontend cleanup results

All nine gates passed with zero omissions for clean candidate `fcc7b59`. Execution used physical Linux x86-64, QEMU AArch64 and Wine Win64. Both macOS targets were cross-built and decoded. The extracted Fil-C build reproduced twelve preprocessed proof subjects, nine LIR snapshots, both linked Linux lifecycle images and 44 cross-target binaries. Independently rebuilt checkers replayed all 16 sealed translation outcomes, including four expected unsupported outcomes, plus the register allocation bundle, both arena configurations and cleanup source rules. Both source archives and the local review archive reproduced byte for byte, with 265 package checksums verified. [Source commit](https://github.com/Slighting4275/MemSafeC/commit/fcc7b594393a8dbe821a6d1ccbb464b6e2b3825b) · [Machine-readable report](https://github.com/Slighting4275/MemSafeC/blob/c9da9c83f5d2dc12294b6c962db3fbfbdff5d04f/docs/verification/fcc7b59.json) · [Measured reproduction record](https://github.com/Slighting4275/MemSafeC/blob/c9da9c83f5d2dc12294b6c962db3fbfbdff5d04f/docs/verification/fcc7b59.md) · [Previous candidate](https://github.com/Slighting4275/MemSafeC/blob/da6bbe08e741ba9ad9ec00a29004e5a4c2a19722/docs/verification/f9fcf8d.json)

| Evidence | Result |
| --- | --- |
| Core 1 reference comparison | 256 Linux executions and 64 additional QEMU/Wine executions |
| Core 2 integer and control subset | 144 comparisons, including 27 expected traps |
| Core 3 initialized record, slice, and cleanup trace | 12 comparisons, including 6 expected traps |
| Packed record layout | Size 9, alignment 1, field offsets 0 and 1, and array stride 9. Packed copies and by-value calls passed on Fil-C, native x86-64, QEMU AArch64 and Wine Win64. |
| Native frame and arena alignment | 80 decoded frames across five targets and two configurations. Direct execution on Linux x86-64 and execution under QEMU AArch64 and Wine Win64 each produced 23 observations per configuration. Both macOS targets have cross-build and frame decoding evidence. |
| Alignment arithmetic | Seven conditional affine obligations and four padding induction cases checked. The production extent helper was exercised at 20,607 residues, and 42 Fil-C runtime arena requests covered alignments from 1 through 64 bytes. |
| Arena lifecycle model and source | The conditional abstract induction checks one base case and 16 preservation schemas. Four affine implications, raw Linux error exclusion and a native address bound are checked. Five C runtime helpers and all nine dedicated native arena helper bodies are checked. The historical general-function coverage remains six of nine, plus three arena dispatch sites. |
| Arena LIR construction | Two initial maps, five growth and allocation-commit fragments, eight drain loops and one reset tail checked under the declared entry-state and service conditions. Seven map and eight release sites have symbolic LIR guard evidence on both sides of first folding. |
| Arena optimization composition | Seven consecutive pass instances accepted across 83 blocks and 441 original instructions. Checks cover 17 literal folds, three identities, three operand rewrites, 33 removed definitions, 14 promoted slots, 24 relocated literals and eight rotated edges. Three pass instances were unchanged. Six resealed LIR mutations were rejected. |
| Frontend arena epoch correspondence | Nine scoped source functions and MIR cleanup routing checked using production-preprocessed C23. One invalidation mutation rejected. Complete frontend dataflow and source-to-binary correspondence remain open. |
| Frontend cleanup and dataflow | Conditional list-order induction, finite move-state join algebra, drop-guard obligations and ordered replacement. Source rules check five exit, eight move, seven construction and six emission functions, plus eight dispatch sites. Eleven source mutations and twelve missing-premise derivations rejected. Full borrow, flag and destructor-effect correspondence remains open. |
| Linked Linux arena guards | The symbolic checker covers all Word64 service-result values at 20 reached event positions across optimized and retained-check scalar images. The independent concrete instruction model replays 44 scenarios and 16,268 instruction steps, including map and release failures. General source-to-binary refinement remains open. |
| Production register allocation | Three scalar allocation subjects accepted and one unsupported. The linked x86-64 checker independently evaluated one accepted function. Two invalid allocations were rejected. |
| Native spills and aggregate ABI | Decoded 137 spill stores, 195 reloads and 116 homes observed across a nested call in five target descriptions and two configurations. Selected checks cover mixed arguments and results, including compact Apple ARM64 HFA stack fallback. |
| Production allocator source refinement | Two C23 storage-planning functions checked from the preprocessed release input. Two source mutations rejected. |
| Allocation and cleanup failures | Linux native initial mapping and later growth fault checks passed. An injected release failure trapped before reset continued. The Fil-C C arena aborted on injected header and backing allocation failures and released partial metadata when needed. |
| Core 4 ownership and cleanup | Eight local traces and four QEMU/Wine traces matched, including nested early-return and loop continue and break cleanup |
| Bounded ownership and arena model | 944 reachable states and 20,768 transitions |
| Core 5 sequentially consistent mutex model | 67 states, 134 scheduler choices, 30 blocked acquires and four terminal states |
| Fil-C POSIX synchronization probe | Competing try-lock, synchronized handoff and thread-local isolation passed |
| Core 5 abstract atomic message passing | 11 of 12 outcomes accepted. The stale read is rejected when release and acquire synchronize. |
| Core 1 fixed-array read and write theorems | Two symbolic intervals per theorem cover all 2³² indices under the model assumptions. An independent checker also verifies 13 affine obligations. |
| Core 1 production artifact check | The checker independently parses one closed source fixture and interprets both its lowered and optimized LIR projections. |
| Production first-pass LIR translation validation | Six actual input/output pairs validated over the full Word64 domain, and two production functions explicitly returned unsupported. |
| Linked SysV x86-64 correspondence | Six linked function bodies matched the validated symbolic observations and their claimed extents agreed with ELF unwind ranges. The checker rejected an altered return value and a resealed extended span. |
| Machine-checked translation rules | Eight universal affine transfer identities checked. |
| Validator model soundness | Nine theorems checked across 25 proof cases, including one universal acceptance theorem for guarded straight-line Word64 LIR. The two inductions cover word logs and instruction traces. |
| Guarded LIR source acceptance | All 23 direct-path project functions checked. The parser, evaluator and decision source rules compose with the universal Word64 model theorem. The proof trusts the specialized C23 source rules, byte-stream contracts and Fil-C build. |
| Earlier executable refinements | Six functions, three observation projection or implication theorems and all nine pairs of parser statuses. |
| Executable validator contracts | Nineteen contract cases passed. Ten invalid or out-of-scope mutations were rejected by the acceptance checker. Production artifact export and decoder correctness remain separate obligations. |
| Core 5 abstract release/acquire relay | Seven of eight outcomes accepted. Two synchronizes-with edges rule out a stale payload in the bounded three-actor model. |

MSC-015, MSC-024 and MSC-026 gain fixture-level evidence and remain partial. General production correspondence, independent review and same-candidate physical qualification remain open. [ABI, allocator and proof scope](https://github.com/Slighting4275/MemSafeC/blob/fe273c44e2629de56e20606fbaf6013104265c5a/docs/NATIVE_ABI_CORRESPONDENCE.md) · [Hardware qualification](https://github.com/Slighting4275/MemSafeC/blob/fe273c44e2629de56e20606fbaf6013104265c5a/docs/HARDWARE_QUALIFICATION.md)

The C23 emitter preserves the packed attribute and asserts the emitted layout. The frontend rejects packed representations that can misalign a reference. MSC-015 remains partial for the wider alignment contract. Zero whole compiler invariants and zero whole production translation boundaries are machine-proven. Independent external review and same-commit physical execution on Linux AArch64, Windows x86-64, and both macOS architectures remain pending. Full release qualification is pending. [Packed representation](https://github.com/Slighting4275/MemSafeC/blob/d6d9b75568557761a021fbe7c19b001946a01a7b/docs/PACKED_LAYOUT.md) · [Safety proofs](https://github.com/Slighting4275/MemSafeC/blob/d6d9b75568557761a021fbe7c19b001946a01a7b/docs/AFFINE_SAFETY_PROOFS.md) · [Translation validator](https://github.com/Slighting4275/MemSafeC/blob/d6d9b75568557761a021fbe7c19b001946a01a7b/docs/TRANSLATION_VALIDATION.md) · [Invariant qualification](https://github.com/Slighting4275/MemSafeC/blob/d6d9b75568557761a021fbe7c19b001946a01a7b/docs/TRANSLATION_QUALIFICATION.md) · [Hardware qualification](https://github.com/Slighting4275/MemSafeC/blob/d6d9b75568557761a021fbe7c19b001946a01a7b/docs/HARDWARE_QUALIFICATION.md) · [Independent review guide](https://github.com/Slighting4275/MemSafeC/blob/d6d9b75568557761a021fbe7c19b001946a01a7b/docs/INDEPENDENT_REVIEW.md) · [Soundness proof](https://github.com/Slighting4275/MemSafeC/blob/d6d9b75568557761a021fbe7c19b001946a01a7b/docs/VALIDATOR_SOUNDNESS.md) · [Implementation refinement](https://github.com/Slighting4275/MemSafeC/blob/d6d9b75568557761a021fbe7c19b001946a01a7b/docs/VALIDATOR_REFINEMENT.md) · [Guarded acceptance proof](https://github.com/Slighting4275/MemSafeC/blob/d6d9b75568557761a021fbe7c19b001946a01a7b/docs/VALIDATOR_ACCEPTANCE.md)
