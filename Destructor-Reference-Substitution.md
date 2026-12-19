# References copied during destruction (GD10)

A destructor can install a reference into another object that outlives the destructor. GD10 tracks this effect in borrowing analysis and rejects conflicting writes before the surviving reference's next use. The implementation also extends allocation failure checks and skips repeated predecessor joins.

## Follow the guarded copy

The [GD10 example](https://github.com/Slighting4275/MemSafeC/blob/25a7274c2890bb1093db9baa0a8c2937920929fc/verification/gd10_case.sc) defines two cells, each with two reference fields, and a guard that runs this destructor at scope exit.

```c
void commit(struct Job *j) {
    if (j->enabled) {
        j->target->ref = j->target->other;
    }
}
```

The chosen cell can keep its original reference or acquire the reference held in its other field. The program then reads both cells. GD9 identified the storage mutation but missed the possible newly installed origins in the borrow solver. GD10 derives the source and destination holder relationship from the projected copy and conservatively retains the old origin where the write may be skipped.

| Surviving reference | GD9 mask | Required mask | GD10 mask |
|---|---:|---:|---:|
| a.ref | 1 | 3 | 3 |
| b.ref | 4 | 12 | 12 |
| a.other | 2 | 2 | 2 |
| b.other | 8 | 8 | 8 |

Each set bit represents a possible loan formation site. Both execution backends produce `35753537`, the four results across the choice and enabled flags. The post-cleanup conflict regression now reports two `SC0401` diagnostics. In the loop variant, the guard can install a reference to surviving outer storage, and a separate arena allocation is released on each iteration. Both backends print `337` for the tested zero, one and four iterations. [Loop source](https://github.com/Slighting4275/MemSafeC/blob/25a7274c2890bb1093db9baa0a8c2937920929fc/verification/gd10_loop.sc) · [Mathematical scope](https://github.com/Slighting4275/MemSafeC/blob/15e53f57a046261196d229ae878c655edea37d02/docs/GD10_REFERENCE.md)

## Verify and replay

Build MemSafeC with Fil-C 0.687 and run the focused targets from the source repository.

```sh
make -j6 verify-gd10 verify-gd9-solver verify-filc-policy
```

The standalone 330-byte certificate reconstructs the closed source subject and checks the four control-flow paths, holder observations and service records. It rejects 661 mutations, truncations and trailing-data cases. The update argument checks 252 admissible coordinate valuations and the finite-set union step. A separate comparison covers 4,096 predecessor graphs with implicit transfers and 131,072 endpoint holder checks. The general production correspondence still depends on compatible layouts, correct caller region origins and stable pointer projections. [Certificate checker](https://github.com/Slighting4275/MemSafeC/blob/25a7274c2890bb1093db9baa0a8c2937920929fc/verification/gd10_check.c) · [Results](https://github.com/Slighting4275/MemSafeC/blob/15e53f57a046261196d229ae878c655edea37d02/docs/verification/gd10/results.json)

## Runtime service checks

Controlled failure probes use the actual arena and page runtime headers. Header allocation, backing allocation, alignment and overflow failures are observed with an empty or existing allocation chain. The tests check that terminal failures occur before an invalid replacement chain is published. The success case checks aligned, zero-initialized claims and release counts. Supplemental generated-C and native LIR interpreters extend failure and loop path evidence. Operating-system service behavior and complete lowered caller preconditions remain open. [Runtime service matrix](https://github.com/Slighting4275/MemSafeC/blob/15e53f57a046261196d229ae878c655edea37d02/docs/verification/gd10/runtime.tsv)

## Borrowing performance

GD10 skips a predecessor join when its output has already been consumed and remains unchanged. The 1,024-holder example still requires 1,026 rounds because origins advance across one field per loop iteration. Predecessor joins fell from 4,104 to 3,077.

| CPU | GD9 CPU time (ms) | GD10 CPU time (ms) | Reduction |
|---|---:|---:|---:|
| 3 | 5,803.860 | 5,506.514 | 5.1% |
| 7 | 8,478.314 | 8,098.785 | 4.5% |

These are paired confirmation measurements on the same host. Peak RSS varies, and the measurements establish no consistent memory reduction. [Full benchmark and memory report](https://github.com/Slighting4275/MemSafeC/blob/15e53f57a046261196d229ae878c655edea37d02/docs/verification/gd10/report.md#performance)

## Qualification status

The validated implementation is `25a7274c2890bb1093db9baa0a8c2937920929fc`. All nine local gates passed with zero omissions. All 321 saved decisions, 576 GD8 diagnostic classifications and 2,928 historical code-generation comparisons matched. Ten of 28 safety invariants remain partial, including MSC-024. Two independent source distributions matched, and the extracted review replay passed. Host executable byte variation remains documented.

Linux x86-64 ran physically, Linux AArch64 under QEMU and Windows x86-64 under Wine. Both macOS configurations were cross-built. Same-source physical observations on the other four targets, broader runtime failure correspondence and independent external review remain required. [Validation record](https://github.com/Slighting4275/MemSafeC/blob/15e53f57a046261196d229ae878c655edea37d02/docs/verification/gd10/report.md) · [Completion matrix](https://github.com/Slighting4275/MemSafeC/blob/15e53f57a046261196d229ae878c655edea37d02/docs/verification/gd10/completion.tsv)
