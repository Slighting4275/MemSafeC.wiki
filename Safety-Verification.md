# Safety Verification

The Fil-C-only validation plan tracks 28 permanent safety invariants. Ten have explicitly partial coverage. Each entry links to the implementation, existing regressions, mathematical assumptions, and the acceptance criteria that remain. The certificate verifiers are written in strict C23 and built with Fil-C, like the compiler and the other verification tools. [Verification dashboard](https://github.com/Slighting4275/MemSafeC/blob/41dadac2858ff75eaee2e49d4f2ea40c6d0f8b76/docs/VERIFICATION_STATUS.md) · [Partial-invariant results](https://github.com/Slighting4275/MemSafeC/blob/c389bddbc0dc5bc25c02af10cc6af8bc56cdaed3/docs/PARTIAL_INVARIANT_RESULTS.md)

## Reproduce the checks

Run the following from a clean checkout with Fil-C installed at `/opt/fil/bin/filcc`.

```console
make -j4 safety-validation
VERIFY_CROSS=1 make -j4 release-validation
```

The second command adds Linux AArch64 execution under QEMU, Windows x86-64 execution under Wine, and QEMU vector probes. The report directory under `build/verification.*/` records the commit, source manifests, environment, commands, and results. The release command returns a failure status when required qualification evidence is missing, even when every executed gate passes. [Validation guide](https://github.com/Slighting4275/MemSafeC/blob/c389bddbc0dc5bc25c02af10cc6af8bc56cdaed3/docs/SAFETY_VALIDATION.md)

## Measured development results

All nine gates passed with zero omissions for clean commit `c389bdd`. Local execution used physical Linux x86-64 hardware. The source archive reproduced byte for byte and rebuilt with Fil-C. [Source commit](https://github.com/Slighting4275/MemSafeC/commit/c389bddbc0dc5bc25c02af10cc6af8bc56cdaed3) · [Machine-readable report](https://github.com/Slighting4275/MemSafeC/blob/41dadac2858ff75eaee2e49d4f2ea40c6d0f8b76/docs/verification/c389bdd.json)

| Evidence | Result |
| --- | --- |
| Core 1 reference comparison | 256 Linux executions and 64 additional QEMU/Wine executions |
| Core 2 integer and control subset | 144 comparisons, including 27 expected traps |
| Core 3 initialized record, slice, and cleanup trace | 12 comparisons, including 6 expected traps |
| Core 4 ownership and cleanup | Eight local traces and four QEMU/Wine traces matched |
| Bounded ownership and arena model | 944 reachable states and 20,768 transitions |
| Core 5 sequentially consistent mutex model | 67 states, 134 scheduler choices, 30 blocked acquires and four terminal states |
| Fil-C POSIX synchronization probe | Competing try-lock, synchronized handoff and thread-local isolation passed |
| Core 1 fixed-array read theorem | Two symbolic intervals cover all 2³² indices under the model assumptions |
| Core 1 production artifact check | One optimized LIR projection checked against its typed subject. Its native image matched the driver's image byte for byte. |

The fixed-array proof covers the Core 1 read rule for a live, initialized three-element array. Zero whole compiler invariants and zero whole translation stages are machine-proven. MSC-015 remains open after the emitted packed-record probe produced a 16-byte layout where 9 bytes were required. Independent external review and same-commit physical execution on Linux AArch64, Windows x86-64, and both macOS architectures remain pending. Full release qualification is pending. [Fixed-array proof](https://github.com/Slighting4275/MemSafeC/blob/c389bddbc0dc5bc25c02af10cc6af8bc56cdaed3/docs/FIXED_ARRAY_PROOF.md) · [Refinement boundaries](https://github.com/Slighting4275/MemSafeC/blob/c389bddbc0dc5bc25c02af10cc6af8bc56cdaed3/docs/COMPILER_REFINEMENT.md) · [Hardware qualification](https://github.com/Slighting4275/MemSafeC/blob/c389bddbc0dc5bc25c02af10cc6af8bc56cdaed3/docs/HARDWARE_QUALIFICATION.md) · [Independent review guide](https://github.com/Slighting4275/MemSafeC/blob/c389bddbc0dc5bc25c02af10cc6af8bc56cdaed3/docs/INDEPENDENT_REVIEW.md)
