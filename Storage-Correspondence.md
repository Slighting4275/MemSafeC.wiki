# How GD9 tracks destructor reads and writes

A destructor can read or write through reference fields after the last ordinary statement in a scope. GD9 follows one such cleanup from its source declarations to the reference holders used by the borrow checker. A holder is the compiler's identity for a storage location containing a reference. [GD9 source](https://github.com/Slighting4275/MemSafeC/blob/756decb0767d89801df4d8f1201cb57bd66bc240/verification/gd9.sc)

## Follow the cleanup

In the example, the local integer values are initially x = 3, y = 5 and z = 7. The job's nested `data.target` field points to x or y, depending on `choose`. The nested `data.value` field points to z. When the job leaves scope, its destructor checks `enabled`. If enabled, it reads z and writes 7 to the selected integer.

| Cleanup path | Value returned by `run` |
|---|---:|
| Disabled | 35 |
| Enabled, x selected | 75 |
| Enabled, y selected | 37 |

The standalone checker derives the two holder identities from the named field paths and checks the compiler's origin sets and implicit cleanup observations. For `data.target`, the set contains both possible destinations because the same cleanup block is reached from both arms. Each concrete execution writes only one cell. [Certificate format and assumptions](https://github.com/Slighting4275/MemSafeC/blob/ca7294b05b621ec3a725a6465ede7a320171dfd5/docs/GD9_STORAGE.md)

## Replay the checks

Use the project’s pinned Fil-C 0.687 installation and run this command from the source checkout.

```sh
make -j6 verify-gd9 verify-gd9-solver verify-filc-policy
```

The run checks the 662-byte certificate, exercises 1,324 mutation and truncation refusals, and compares 25 generated-C executions and eight paths across the two native LIR phases. [Machine-readable results](https://github.com/Slighting4275/MemSafeC/blob/ca7294b05b621ec3a725a6465ede7a320171dfd5/docs/verification/gd9/results.json)

## Borrow solver measurements

The solver skips transfers with unchanged incoming states and loan ancestry. It uses a loan-root index to discard conflict queries that cannot match. The 128-holder benchmark used one warm-up and nine alternating measured pairs.

| CPU | GD8 median CPU time | GD9 median CPU time |
|---|---:|---:|
| 3 | 2,267.532 ms | 108.200 ms |
| 7 | 2,249.158 ms | 126.987 ms |

The 1,024-holder workload still took 1,026 sweeps. It skipped 1,027 transfers, and only 1,032 of 5,272,602 conflict queries needed the full fold. Peak RSS increased in the paired runs. [CPU 3 samples](https://github.com/Slighting4275/MemSafeC/blob/ca7294b05b621ec3a725a6465ede7a320171dfd5/docs/verification/gd9/scale3.tsv) · [CPU 7 samples](https://github.com/Slighting4275/MemSafeC/blob/ca7294b05b621ec3a725a6465ede7a320171dfd5/docs/verification/gd9/scale7.tsv)

## Qualification

All nine local gates passed on implementation `756decb`, with zero omitted cases. All 576 GD8 diagnostic decisions and 2,928 historical code-generation comparisons matched. MSC-024 remains partial. Same-source physical execution on Linux AArch64, Windows x86-64 and both macOS architectures is still required, along with independent external review. [Gate report](https://github.com/Slighting4275/MemSafeC/blob/ca7294b05b621ec3a725a6465ede7a320171dfd5/docs/verification/gd9/gates.json)

A separate admitted destructor case copies a sibling **reference** into surviving storage. Both backends produced the expected values in the tested paths. The GD9 production borrowing analysis missed the new origins on later reads. The experimental replay recorded the required weak updates. GD10 derives those updates automatically for the guarded copy and preserves the original GD9 observation as historical evidence. [Supplemental finding](https://github.com/Slighting4275/MemSafeC/blob/ca7294b05b621ec3a725a6465ede7a320171dfd5/docs/GD9_STORAGE.md#failing-extension-to-a-surviving-reference-write) · [GD10 correction](Destructor-Reference-Substitution)
