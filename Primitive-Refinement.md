# Assignment order and primitive refinement

On `main`, unreleased. Both the native backend and the generated C23 backend now evaluate a direct call in a scalar assignment’s subscript before the right-hand side. This also applies when the index passes through a cast.

The [extended example](General-Derivation) covers arithmetic and conditional indices and a field of an indexed struct.

## Reading the regression

The helper `mark` prints its first argument and returns its second. These lines come from the [complete example](https://github.com/Slighting4275/MemSafeC/blob/main/verification/primitive_order.sc).

```c
int a[2] = {1, 2};
a[(size_t)mark(1, 0)] = mark(2, 3);
sc_print_i64(a[0]);
a[(size_t)mark(4, 1)] += mark(5, 4);
sc_print_i64(a[1]);
```

| Operation | Output | What happened |
|---|---|---|
| Plain assignment and read | `123` | The index call prints `1` and selects element zero. The value call prints `2` and returns `3`. The read prints the stored value. |
| Compound assignment and read | `456` | The index call prints `4` and selects element one. The value call prints `5` and returns `4`. Adding it to the original `2` gives `6`. |

Earlier builds printed `213456`. The first two digits showed the reversed calls even though the stored values were correct. The compound assignment already ran in the expected order. This fix covers direct calls and casts. Other nested address expressions need separate checks.

## Reproduce the checks

From the repository root with Fil-C installed at `/opt/fil/bin/filcc`, run

```console
make verify-primitive-refinement
```

The target checks both executable backends and replays two kinds of evidence.

- **Transition rules.** Four abstract models track ownership during replacement, arena generations, projection overlap and lexical binding restoration. The checker verifies that each enabled step preserves the model’s invariant.
- **Source and MIR paths.** The checker reconstructs source obligations and checks proposed locations against the compiler’s safety intermediate representation (MIR). Across nine graphs it checks 546 positions and 553 edges, including both branch destinations and loop back edges. A separate case checks the prefix ending at a deferred exit with status `37`.

Checking every edge lets the argument cover any finite walk on those graphs. The 56 concrete executions separately test which paths the generated inputs actually take. General extraction for arbitrary programs and preservation of all ownership, borrowing and lifetime facts together remain open.

[Proof scope](https://github.com/Slighting4275/MemSafeC/blob/main/docs/PRIMITIVE_REFINEMENT.md) · [Assumption ledger](https://github.com/Slighting4275/MemSafeC/blob/main/docs/verification/primitive-ledger.tsv) · [Measured results](https://github.com/Slighting4275/MemSafeC/blob/main/docs/verification/32d71fd.md) · [Safety verification](Safety-Verification)
