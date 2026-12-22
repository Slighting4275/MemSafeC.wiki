# Bindgen argument retirement (GD40)

GD40 checks how the preprocessor frees a macro's argument storage while keeping a later invocation available on the same rescan stack.

```c
#define M(a) a
#define K(x) x ## z
M(K)(wid)
```

The inner expansion puts `K` into the cache for `a`. A copy enters the replacement sequence before cleanup. The verifier distinguishes the cache slot from the source allocation that owns the spelling. It checks that the cache free leaves the copied token's spelling and hide history accessible, that the pending `(wid)` survives, and that the resumed invocation reaches the first paste operands.

The proof also covers an admitted family of nonvariadic unused arguments, including nested delimiters and multiple argument records. The general retirement rule requires disposal authority and complete coverage of the references the continuation can still use. A further child expansion through an embedded output descriptor remains open. GD40 discharged zero premises at their original universal scope.

Run `make -j6 verify-gd40` with pinned Fil-C after reading the storage policy and replay instructions. All 27 required gates passed across the exact implementation and two independent source extractions. The separate safety plan passed seven checks. Full platform qualification remains open.

- [Proof scope and unresolved inference](https://github.com/Slighting4275/MemSafeC/blob/main/docs/verification/gd40/report.md)
- [Replay instructions](https://github.com/Slighting4275/MemSafeC/blob/main/docs/verification/gd40/acceptance.md)
- [Qualification](https://github.com/Slighting4275/MemSafeC/blob/main/docs/verification/gd40/validation.md)
