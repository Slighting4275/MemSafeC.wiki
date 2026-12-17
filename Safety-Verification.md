# Safety Verification

The Fil-C-only validation plan tracks 28 permanent safety invariants. Ten have explicitly partial coverage. Each entry links to the implementation, existing regressions, mathematical assumptions, and the acceptance criteria that remain. The certificate verifiers are written in strict C23 and built with Fil-C, like the compiler and the other verification tools. [Verification dashboard](https://github.com/Slighting4275/MemSafeC/blob/d8d8c2c68b4d2fd1a2535a2b4385c43a6888775f/docs/VERIFICATION_STATUS.md) · [Partial-invariant results](https://github.com/Slighting4275/MemSafeC/blob/17f9e14f241e817e9b7f75835a8cf28e2bef8a26/docs/TRANSLATION_QUALIFICATION.md)

## Reproduce the checks

Run the following from a clean checkout with Fil-C installed at `/opt/fil/bin/filcc`.

```console
make verify-validator-soundness
make verify-validator-refinement
make -j4 safety-validation
VERIFY_CROSS=1 make -j4 release-validation
```

The two standalone commands replay the model proof and check the validator’s preprocessed C23 source. The release command adds Linux AArch64 execution under QEMU, Windows x86-64 execution under Wine, and QEMU vector probes. The report directory under `build/verification.*/` records the commit, source manifests, environment, commands, and results. The release command returns a failure status when required qualification evidence is missing, even when every executed gate passes. [Validation guide](https://github.com/Slighting4275/MemSafeC/blob/17f9e14f241e817e9b7f75835a8cf28e2bef8a26/docs/SAFETY_VALIDATION.md)

## Measured development results

All nine gates passed with zero omissions for clean commit `17f9e14`. Local execution used physical Linux x86-64 hardware. Linux AArch64 ran under QEMU, Windows x86-64 under Wine, and both macOS targets were cross-built. Two source archives, the preprocessed proof subject, and eight cross-built hardware probes reproduced byte for byte. The extracted archive rebuilt with Fil-C and passed the proof gate and sealed-artifact replay. [Source commit](https://github.com/Slighting4275/MemSafeC/commit/17f9e14f241e817e9b7f75835a8cf28e2bef8a26) · [Machine-readable report](https://github.com/Slighting4275/MemSafeC/blob/d8d8c2c68b4d2fd1a2535a2b4385c43a6888775f/docs/verification/17f9e14.json)

| Evidence | Result |
| --- | --- |
| Core 1 reference comparison | 256 Linux executions and 64 additional QEMU/Wine executions |
| Core 2 integer and control subset | 144 comparisons, including 27 expected traps |
| Core 3 initialized record, slice, and cleanup trace | 12 comparisons, including 6 expected traps |
| Packed record layout | Size 9, alignment 1, field offsets 0 and 1, and array stride 9. Packed copies and by-value calls passed on Fil-C, native x86-64, QEMU AArch64 and Wine Win64. |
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
| Executable validator source refinement | Six compiled-source functions refined. Three observation projection or implication theorems and all nine pairs of parser statuses checked. Seven invalid or out-of-scope mutations rejected. |
| Executable validator contracts | Fourteen contract cases passed. The executable parser, remaining evaluator and production artifact fidelity still require proofs. |
| Core 5 abstract release/acquire relay | Seven of eight outcomes accepted. Two synchronizes-with edges rule out a stale payload in the bounded three-actor model. |

The C23 emitter preserves the packed attribute and asserts the emitted layout. The frontend rejects packed representations that can misalign a reference. MSC-015 remains partial for the wider alignment contract. Zero whole compiler invariants and zero whole production translation boundaries are machine-proven. Independent external review and same-commit physical execution on Linux AArch64, Windows x86-64, and both macOS architectures remain pending. Full release qualification is pending. [Packed representation](https://github.com/Slighting4275/MemSafeC/blob/17f9e14f241e817e9b7f75835a8cf28e2bef8a26/docs/PACKED_LAYOUT.md) · [Safety proofs](https://github.com/Slighting4275/MemSafeC/blob/17f9e14f241e817e9b7f75835a8cf28e2bef8a26/docs/AFFINE_SAFETY_PROOFS.md) · [Translation validator](https://github.com/Slighting4275/MemSafeC/blob/17f9e14f241e817e9b7f75835a8cf28e2bef8a26/docs/TRANSLATION_VALIDATION.md) · [Invariant qualification](https://github.com/Slighting4275/MemSafeC/blob/17f9e14f241e817e9b7f75835a8cf28e2bef8a26/docs/TRANSLATION_QUALIFICATION.md) · [Hardware qualification](https://github.com/Slighting4275/MemSafeC/blob/17f9e14f241e817e9b7f75835a8cf28e2bef8a26/docs/HARDWARE_QUALIFICATION.md) · [Independent review guide](https://github.com/Slighting4275/MemSafeC/blob/17f9e14f241e817e9b7f75835a8cf28e2bef8a26/docs/INDEPENDENT_REVIEW.md) · [Soundness proof](https://github.com/Slighting4275/MemSafeC/blob/17f9e14f241e817e9b7f75835a8cf28e2bef8a26/docs/VALIDATOR_SOUNDNESS.md) · [Implementation refinement](https://github.com/Slighting4275/MemSafeC/blob/17f9e14f241e817e9b7f75835a8cf28e2bef8a26/docs/VALIDATOR_REFINEMENT.md)
