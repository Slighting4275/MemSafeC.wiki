# How MemSafeC checks branch decisions and cleanup

[GD4 condition witnesses](Condition-Witnesses) extend these checks to repeated evaluations of the same source expression and a loop whose optimized test changes position.

GD3 is available on `verification/msc024-cross-projection`. The examples below use implementation `3a43d8e`. Run the checks from the source repository with Fil-C 0.687 at `/opt/fil/bin/filcc`.

```console
make verify-filc-policy verify-gd3
```

To replay the predicate certificate without regenerating it, keep the source, generated C and certificate together and run this command from the same checkout.

```console
./build/tests/gd3_check verification/gd3.sc build/tests/gd3.c build/tests/gd3.cert
```

## Why the index prints first

In [the assignment example](https://github.com/Slighting4275/MemSafeC/blob/6ae392c370884e0ec7b8537989375e814a1e0a6a/verification/gd3_order.sc), `mark(a,b)` prints `a` and returns `b`.

```c
a[(size_t)((struct Id){mark(1,0)}).v]=mark(2,3);
sc_print_i64(a[0]);
```

The initializer prints 1 and selects element zero. The right-hand side prints 2 and supplies 3. Reading the element prints 3. Native code and generated C now print `123`. The earlier output `213` exposed a missed call inside the initializer.

## What a branch check establishes

GD2 independently reads source bytes and follows concrete paths. GD3 asks a different question. For a function that returns 17 or 29 depending on a comparison, does each projection select the right result for every pair of arguments?

The [twelve functions](https://github.com/Slighting4275/MemSafeC/blob/6ae392c370884e0ec7b8537989375e814a1e0a6a/verification/gd3.sc) cover six operators for each of two types. Consider the all-ones word and zero. As signed 64-bit values, −1 is less than zero. As unsigned values, the all-ones word is greater. Signed and unsigned order can agree on less, equal or greater, or disagree in either strict direction. These five cases cover every pair.

The checker follows each case through original and optimized native LIR, giving 12 × 5 × 2 = 120 paths. It also parses the emitted C condition. Safety MIR records the reads and labeled successors but omits the comparison itself. Its edge interpretation still relies on the checked syntax. Mixed types, floating point, loops and arbitrary executable behavior fall outside this result.

## Why cleanup needs the path

Suppose the left branch moves object A and the right branch moves B. At the join, either object may still be live. Only one survives on each path. Treating both as live would allow a second destruction of the moved object.

GD3 checks the production joins and cleanup guards for all 15 nonempty sets of the four possible two-object states. The result assumes each runtime flag reflects its own object. A separate four-block example checks that a child reborrow has no remaining demand before a parent write. Arbitrary nested moves and loop-carried loans remain open.

## Reading the results

All nine local gates passed with zero omissions. Physical qualification remains pending. The separate legacy suites still return nonzero for unsupported foreign ABI checks and saved replay failures. See the [qualification report](https://github.com/Slighting4275/MemSafeC/blob/6ae392c370884e0ec7b8537989375e814a1e0a6a/docs/verification/3a43d8e.md), [proof assumptions](https://github.com/Slighting4275/MemSafeC/blob/6ae392c370884e0ec7b8537989375e814a1e0a6a/docs/CROSS_PROJECTION.md) and [safety verification](Safety-Verification).
