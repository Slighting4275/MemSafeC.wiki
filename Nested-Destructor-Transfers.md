# Following a reference through nested destructor calls

When a destructor replaces a reference in another object, the borrow checker needs to know where the new reference came from. In GD19, three examples show why checking program output alone can miss a problem.

## Trace one copy

In the [returned-reference example](https://github.com/Slighting4275/MemSafeC/blob/main/verification/gd19_return.sc), the destructor gets a link from the old value and follows it to a cell. Once it checks that the link is present, it runs this assignment.

```c
dest->cell->ref = read_other(dest->cell);
```

The helper returns the reference in the cell’s `other` field. The assignment copies that reference into `ref`. The cell survives cleanup, so later reads of `ref` must account for the origin of `other`.

GD18 printed the expected `199299399` but recorded zero captured transfers for this example. GD19 follows the extra link and records the copy. The verifier inspects the transfer after the temporary region analysis storage has been freed.

## Check it locally

From the project root with Fil-C 0.687 installed at `/opt/fil/bin/filcc`, run the following commands.

```sh
make -j6 verify-filc-policy verify-gd19
./build/tests/gd18_events x86_64-linux-gnu verification/gd19_return.sc
```

The second command reuses the GD18 observer to show one case without interleaved build output. Look for `copy 34 -> 33 of 50` and `captured copies 1 reads 2 returned aliases 1`. The numbers identify the source and destination holders in this fixture.

| Fixture | What changes | Expected copy |
|---|---|---|
| [gd19.sc](https://github.com/Slighting4275/MemSafeC/blob/main/verification/gd19.sc) | A helper writes to the cell | 34 → 33 of 50 |
| [gd19_return.sc](https://github.com/Slighting4275/MemSafeC/blob/main/verification/gd19_return.sc) | The destructor stores the helper’s return value | 34 → 33 of 50 |
| [gd19_outer.sc](https://github.com/Slighting4275/MemSafeC/blob/main/verification/gd19_outer.sc) | Another link leads to the cell | 37 → 36 of 55 |

## What remains open

All nine local gates passed on `18f023e`. The five target configurations check the compiler’s analysis. Physical runs are still pending for Linux AArch64, Windows x86-64 and both macOS architectures.

The two helper laws hold for represented rows. Proving that every caller supplies the right rows still requires complete alias and lifetime coverage. Scope entry also needs a proof that indirect writes preserve the shared arena. No production primitive has universal qualification yet.

[Proof rules](https://github.com/Slighting4275/MemSafeC/blob/main/docs/verification/gd19/rules.md) · [Full results](https://github.com/Slighting4275/MemSafeC/blob/main/docs/verification/gd19/report.md) · [Safety verification](Safety-Verification)
