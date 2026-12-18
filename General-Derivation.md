# Assignment order and scalar initialization

These changes are on `main` and remain unreleased. Run `make verify-general-derivation` from the repository root with Fil-C installed at `/opt/fil/bin/filcc`.

## Why the example prints 123456789

In the [assignment example](https://github.com/Slighting4275/MemSafeC/blob/main/verification/general_order.sc), `mark(a, b)` prints `a` and returns `b`. Consider the first assignment.

```c
int a[2] = {1, 2};
a[(size_t)(mark(1, 0) + 1)] = mark(2, 3);
sc_print_i64(a[1]);
```

The index call prints `1` and returns zero. Adding one selects `a[1]`. The value call prints `2` and returns three. Reading the updated element prints `3`.

| Destination | What runs | Output |
|---|---|---|
| Arithmetic index | Compute the index, store three, read the element | `123` |
| Field of an indexed struct | Select the cell, store six, read its field | `456` |
| Conditional index | Evaluate only the selected arm, store nine, read the element | `789` |

The parent printed `213546879`. Both native and generated C23 now print `123456789`. The [earlier direct and cast subscript example](Primitive-Refinement) still prints `123456`.

## Which variable is initialized?

In the [recursive example](https://github.com/Slighting4275/MemSafeC/blob/main/verification/general_recursive.sc), `shadow(1, 3)` registers a deferred update using the parameter `n`. Recursion returns three. An inner block declares another `n` and adds it to `x`, bringing `x` to four. The return captures four before the deferred update runs, so the program prints `4`.

A name alone cannot distinguish those two declarations. The GD1 checker matches each declaration to a particular safety-MIR local. It checks the scope and cleanup stacks on both successors of a branch and when a loop returns to its condition. It then asks both production move analyses whether each active local is initialized.

This matters at a join. If only one branch declared a local, the compiler can lose the fact that it was initialized when the two branches merge. The checker records that local leaving scope before following the jump to the join.

## Reading the results

The focused target checks 546 points in nine function graphs and 55 more in the recursive example. The graph checks cover finite walks through the admitted control flow. The assignment example above is a separate backend regression. Its field and index operations are outside the scalar proof.

Calls count as single steps. A separate model checks ownership, a parent loan and one reborrow, and arena invalidation. General aliasing, destructor effects and recursive function summaries still need production correspondence proofs.

[Supported syntax](https://github.com/Slighting4275/MemSafeC/blob/main/docs/verification/general-admission.tsv) · [Proof and assumptions](https://github.com/Slighting4275/MemSafeC/blob/main/docs/GENERAL_DERIVATION.md) · [Measured results](https://github.com/Slighting4275/MemSafeC/blob/main/docs/verification/0b9c208.md) · [Safety verification](Safety-Verification)
