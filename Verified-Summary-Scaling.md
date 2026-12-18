# Recursive borrow analysis

Consider a function that writes through one argument and then reads a reference through another. If both arguments point to the same field, the read can observe the new reference. The compiler must keep that possibility even when the original field binding has already been replaced.

## What changed on main

Previously the compiler repeatedly compared argument storage for each set of possible reference origins. It now prepares a list of related writers from the caller’s entry state. Each writer range contributes at most once per origin set. The analysis revisits pending ranges when it discovers new origins.

Recursive calls can add information between queries. The compiler reuses the storage relationships within a call and reads the current write effects for each query. Unknown backing storage still requires conservative checks.

## Measured impact

Median CPU time over nine interleaved measurements per compiler after warmup, using Fil-C 0.687 on an Intel Core Ultra 9 288V.

| Workload | Previous | Optimized |
|---|---:|---:|
| Four recursive functions, 16 reference-bearing leaves | 102.646 ms | 4.549 ms |
| 50,000 function analyses | 304.924 ms | 306.321 ms |
| 128 leaves with unknown backing storage, synthetic closure benchmark | 15.685 ms | 5.304 ms |

The 22.56× speedup applies to the first row. Peak resident memory across the expanded benchmark matrix increased from 43,024 to 47,556 KiB. The separate function-analysis workload took 0.46% longer.

## Reproduce the checks

From the repository root with Fil-C installed at `/opt/fil/bin/filcc`, run the correctness checks and timing workload separately.

```sh
make verify-summary-equivalence
make benchmark-summary-scaling
```

The first command compares the previous algorithm, an independent model and the optimized implementation. The second times the current checkout. The [paired benchmark matrix](https://github.com/Slighting4275/MemSafeC/blob/main/docs/verification/matrix.tsv) contains the baseline measurements.

## How far the evidence goes

The three implementations agreed on 147,456 origin sets. The parent and candidate also matched on all 189 historical borrowing decisions and diagnostics. The [equivalence argument](https://github.com/Slighting4275/MemSafeC/blob/main/docs/VERIFIED_SCALING.md) explains why the algorithm preserves the represented relationships and which assumptions remain about storage and compiler events.

All nine gates passed for implementation `8bfda55` with zero omissions. Full release qualification remains open pending physical target runs on the same commit. This change is unreleased.

[Validation report](https://github.com/Slighting4275/MemSafeC/blob/main/docs/verification/8bfda55.md) · [Performance and memory](https://github.com/Slighting4275/MemSafeC/blob/main/docs/verification/scaling-performance.md) · [Safety verification](Safety-Verification)
