# Private bindgen macro expansion (MSC-024 GD27)

What happens if a macro argument expands far enough to produce a token and then fails? The parent has to discard that partial result without letting the next use of the argument read it.

## Why the return value matters

Consider a macro that uses an argument twice.

```c
#define TWICE(x) x x
TWICE(TWICE(q))
```

On success, the argument expands once per invocation. Reusing the inner result gives four copies of `q`. An empty argument can also succeed, so the number of cached tokens cannot distinguish success from failure.

In `sc_pp_expand_arg`, an ordinary child return sets `expanded` even when the child returns false. The ordinary parameter path and the `__VA_OPT__` path both check the return value before reading the cached result.

| Outcome | What the parent may do |
|---|---|
| Completed cache hit | Reuse the result without entering recursion. |
| Recursion denied | Propagate failure without marking a new result. |
| Child succeeds | Leave recursion, mark completion and reload the current result. |
| Child fails | Leave recursion and propagate failure. The marked prefix may be released, but it cannot be reused. |
| Child stops execution | There is no ordinary return or cleanup step to prove. |

## What the checker establishes

GD27 checks this control flow against the production syntax tree. It also maps 101 calls in 22 functions to 76 caller and callee pairs. The result depends on the child returning valid storage for the result and preserving the parent resources it borrows. Proving those conditions for every nested expansion, then following every declaration and type through its last use, remains open.

The compiler's production behavior is unchanged. All nine local gates passed on the GD27 implementation. Four physical target runs and independent external assessment remain outstanding.

## Replay

Use the pinned Fil-C 0.687 toolchain. Run `make -j6 verify-bindgen-route` to replay the [initialization](Private-Bindgen-Initialization), [root lexer](Private-Bindgen-Lexer) and recursive checks together. The final checker output includes `B=open` for the complete private route and `C=open` for universal caller coverage.

[Qualification report](https://github.com/Slighting4275/MemSafeC/blob/main/docs/verification/gd27/report.md) · [Proof rules](https://github.com/Slighting4275/MemSafeC/blob/main/docs/verification/gd27/rules.md) · [Replay instructions](https://github.com/Slighting4275/MemSafeC/blob/main/docs/verification/gd27/review.md)
