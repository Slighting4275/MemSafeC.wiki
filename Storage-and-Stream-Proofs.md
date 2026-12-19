# Storage and stream proofs (GD15)

## Why a replacement can leave an old reference live

Imagine two calls to the same function are active at once. Each call holds a reference created at the same line of source code. The compiler may track both references in one analysis entry. Replacing the inner call’s reference leaves the outer call’s reference intact. Its destructor could still read the original storage.

A **weak update** keeps the old possible origins alongside the new ones. A **strong update** discards the old possibilities and needs evidence that no represented reference still depends on them. Counting a single destination entry cannot establish that condition.

GD15 checks the weak-update flag through supported field and array projections and checks how later reads propagate through surviving, removed and incoming references. The [GD14 example](Projected-Overwrite-Cleanup) shows why cleanup must also account for writes by the old value’s destructor.

## Replay the checks

Use the repository root on Linux x86-64 with Fil-C 0.687 installed at `/opt/fil/bin/filcc`. The implementation was validated at [8c61e71](https://github.com/Slighting4275/MemSafeC/blob/8c61e71a1cc3d846ed42f0ceb35e8da1c5795a22/verification/gd15.mk).

```sh
make -j6 verify-filc-policy verify-gd15
build/tests/gd15_check build/tests/gd15.cert
sha256sum build/tests/gd15.cert
```

The standalone checker should print `GD15 projected sibling exclusion 47 bytes 94 refusals`. The expected SHA-256 is `6f23c6524071095c593ebc28187608f29714c460fe62ed607e4a236e194ace63`.

| Question | Focused Make target | What the check establishes |
|---|---|---|
| Can two ordered, disjoint regions share a byte? | `verify-gd15-certificates` | For any bit width, a byte inside the left interval cannot equal a byte at or beyond the right interval’s start. |
| Which helper contracts does cleanup use? | `verify-assumption-discharge` | Checks growth reporting and weak assignment against preprocessed C under the documented row conditions. |
| What happens if one of several references expires? | `verify-loan-multiplicity-proof` | Checks how surviving references, new references and cleanup reads contribute to demand. |
| Can an old stream become live again when its number is reused? | `verify-runtime-failure-theorem` | Checks ownership and retirement across finite sequences of descriptor operations in the sequential generated-C model. |

## What a passing result means

Consider closing descriptor 3 and opening another file that also receives 3. The second open creates a new stream. The old acquisition stays retired even though the same integer is valid again. The proof tracks acquisition identity. It does not guarantee that an application can detect a stale integer or that a failed write left the file unchanged. See [partial writes and cleanup](Partial-Writes-and-Cleanup).

All nine local gates passed. MSC-024 remains partial because the general proof still needs to connect every concrete reference and cleanup observation to the analysis, then connect release decisions to actual runtime arguments and failure outcomes. Physical qualification and independent assessment remain separate.

[Inference rules](https://github.com/Slighting4275/MemSafeC/blob/7c0429cb9a376333146246b56476fc27fb8be1a2/docs/verification/gd15/rules.md) · [Production correspondence](https://github.com/Slighting4275/MemSafeC/blob/7c0429cb9a376333146246b56476fc27fb8be1a2/docs/verification/gd15/correspondence.md) · [Results and remaining work](https://github.com/Slighting4275/MemSafeC/blob/7c0429cb9a376333146246b56476fc27fb8be1a2/docs/verification/gd15/report.md)
