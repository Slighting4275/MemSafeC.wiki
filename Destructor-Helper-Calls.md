# Following a reference through a destructor helper (GD18)

A program can print the right answer while the borrow checker misses a reference. In the [returned-reference example](https://github.com/Slighting4275/MemSafeC/blob/f10dfb1874fba6a112f8da44091f4d81c847ff07/verification/gd18_return.sc), the destructor runs this assignment when its target exists.

```c
dest->ref = read_other(dest);
```

The helper returns `dest->other`. The cell survives the destructor, so a later read of `dest->ref` can observe that reference. A [second example](https://github.com/Slighting4275/MemSafeC/blob/f10dfb1874fba6a112f8da44091f4d81c847ff07/verification/gd18.sc) moves the assignment into another helper.

## What changed

The collector now follows formal inputs back to the arguments supplied at the call, records possible writes and returned references, and revisits calls as the summaries grow. The compiler stores the resulting holder numbers in the caller’s arena. It can free temporary region data before the borrowing pass reads the transfer.

|Observation in each example|GD17|GD18|
|---|---:|---:|
|Captured copies|0|1|
|Cleanup reads|2|2|
|Returned aliases|1|1|
|Printed digits|199299399|199299399|

## Replay the check

From the source checkout with Fil-C 0.687 installed, run

```sh
make -j6 verify-filc-policy verify-gd18
sha256sum build/tests/gd18.cert
```

Look for `captured copies 1 reads 2 returned aliases 1` for each example on five target configurations. The observer traverses the exported records after temporary region storage has been destroyed. The GD18 certificate digest is `1393229a1b8debcee72135f743a514c8095f81b4a7f854c14652d7bf31920c45`.

## What remains open

[GD17](Destructor-Transfer-Checks) established how the helpers process represented rows. GD18 checks more of the path from a helper call to those rows. Deeper projections, aliases and complete cleanup coverage still prevent an end-to-end proof for every caller. The [GD18 report](https://github.com/Slighting4275/MemSafeC/blob/f10dfb1874fba6a112f8da44091f4d81c847ff07/docs/verification/gd18/report.md) separates the nine passing local gates from pending physical qualification and independent assessment.
