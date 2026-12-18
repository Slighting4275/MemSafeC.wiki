# Expression order and cleanup

These changes are on `main` and are unreleased. They apply to both the standalone native backend and the C23 backend built with Fil-C.

For assignments with a call in the subscript, see [which call runs first](Primitive-Refinement).

## Which bounds run first?

Consider this example from the [slice regression](https://github.com/Slighting4275/MemSafeC/blob/main/verification/expression.sc). Each call to `mark` prints its first argument and returns its second.

```c
int a[5] = {11,22,33,44,55};
int[_Slice] s = a[mark(1,1)..mark(2,5)][mark(3,1)..mark(4,3)];
```

Both backends print `1234` while constructing the view. The first range selects indices 1 through 4. The second selects indices 1 and 2 **within that view**, so `s[0]` is 33 and `s[1]` is 44. Neither selection copies the array.

The earlier compiler printed `3412`. This could run an outer bound even when the inner expression terminated the program. The terminal regression now prints only `8` and exits with status 37. Previously it printed `98`.

## What happens during replacement?

In the [owned replacement example](https://github.com/Slighting4275/MemSafeC/blob/main/verification/expression_order.sc), the destination initially holds a token with code 3.

```c
*slot(&t) = make_token(4);
```

1. Construct the new token, printing `1`.
2. Evaluate the destination pointer, printing `2`.
3. Capture the old token, install the new one and destroy the captured token, printing `3`.
4. Read the installed value and then leave the scope. The read and final destructor each print `4`.

The output is `12344`. The fix here concerns the compiler's safety analysis. It now records the two calls in order and tracks the write through the pointer returned by `slot`. Safety MIR can record a use of the old value before the store so the checker knows which storage must stay live. The destructor itself runs after installation.

## Replay the evidence

From a checkout with Fil-C installed at `/opt/fil/bin/filcc`, run

```console
make verify-expression-semantics
```

The independent evaluator runs checked scalar function bodies and compares their required observations with safety MIR. The suite also compares selected program results on both backends. It exercised 62 scalar bodies, 180 calls and 30,940 nested range selections. All 257 historical compiler decisions and diagnostics matched the parent. Six new slice cases passed and six triggered the expected `SC0401` diagnostic.

The range argument assumes a valid backing allocation and layout. General correspondence for overlapping writes, arbitrary destructor effects and every expression path remains open. See the [assumption ledger](https://github.com/Slighting4275/MemSafeC/blob/main/docs/verification/expression-assumptions.tsv), [measurement report](https://github.com/Slighting4275/MemSafeC/blob/main/docs/verification/7bef746.md) and [safety verification status](Safety-Verification).
