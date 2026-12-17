# Safety Verification

The Fil-C-only validation plan tracks 28 permanent safety invariants. Ten have explicitly partial coverage. Each entry links to the implementation, existing regressions, mathematical assumptions, and the acceptance criteria that remain. The certificate verifier is written in strict C23 and built with Fil-C, like the compiler and the other verification tools. [Verification dashboard](https://github.com/Slighting4275/MemSafeC/blob/4a7ec73e36b46e404a2f17000a01dd4375c279f7/docs/VERIFICATION_STATUS.md) · [Coverage review](https://github.com/Slighting4275/MemSafeC/blob/4a7ec73e36b46e404a2f17000a01dd4375c279f7/docs/SAFETY_COVERAGE_REVIEW.md)

## Reproduce the checks

Run the following from a clean checkout with Fil-C installed at `/opt/fil/bin/filcc`.

```console
make -j4 safety-validation
VERIFY_CROSS=1 make -j4 safety-validation
```

The second command adds Linux AArch64 execution under QEMU, Windows x86-64 execution under Wine, and QEMU vector probes. The report directory under `build/verification.*/` records the commit, source manifests, environment, commands, and results. A missing or skipped required check leaves qualification incomplete. [Validation guide](https://github.com/Slighting4275/MemSafeC/blob/4a7ec73e36b46e404a2f17000a01dd4375c279f7/docs/SAFETY_VALIDATION.md)

## Measured development results

The nine gates passed on a physical Linux x86-64 host for the development commit below. Cross-target execution used QEMU and Wine. [Source commit](https://github.com/Slighting4275/MemSafeC/commit/4a7ec73e36b46e404a2f17000a01dd4375c279f7)

| Evidence | Result |
| --- | --- |
| Core 1 reference comparison | 256 Linux executions and 64 additional QEMU/Wine executions |
| Core 2 integer and control subset | 144 comparisons, including 27 expected traps |
| Core 3 initialized record, slice, and cleanup trace | 12 comparisons, including 6 expected traps |
| Bounded ownership and arena model | 944 reachable states and 20,768 transitions |
| Bounded sequentially consistent mutex model | 17 states and 34 scheduler attempts |
| Core 1 refinement certificates | Two derivations accepted and seven invalid records or mutations rejected |

The Core 1 verifier checks equivalence for the submitted terms under their stated premises, including constant folding, lazy branch selection, and a fixed-array bounds-check removal. The production bridge observes one typed AST and the corresponding LIR trap counts. Whole compiler-stage proofs, real synchronization semantics, independent external review, and same-commit physical execution on Linux AArch64, Windows x86-64, and both macOS architectures remain open. Full release qualification is pending. [Reference semantics](https://github.com/Slighting4275/MemSafeC/blob/4a7ec73e36b46e404a2f17000a01dd4375c279f7/docs/SEMANTICS.md) · [Refinement boundaries](https://github.com/Slighting4275/MemSafeC/blob/4a7ec73e36b46e404a2f17000a01dd4375c279f7/docs/COMPILER_REFINEMENT.md) · [Independent review guide](https://github.com/Slighting4275/MemSafeC/blob/4a7ec73e36b46e404a2f17000a01dd4375c279f7/docs/INDEPENDENT_REVIEW.md)
