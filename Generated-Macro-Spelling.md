# How a pasted identifier survives scanner cleanup

All three calls below produce `widz`. Only one asks `M` to read a pasted name from its argument cache after the temporary scanner has gone away.

```c
#define M(a) a
#define K(x) x ## z
```

Consider each call separately with those definitions.

| Call | What enters M's cache | Where `widz` comes from |
| --- | --- | --- |
| `M(widz)` | The lexical name `widz` | The registered source file already contains the name. |
| `M(K)(wid)` | The name `K` | After M returns, rescanning brings K together with `(wid)`. K pastes the name then. |
| `M(K(wid))` | The generated name `widz` | K pastes the name while M is waiting for its argument to finish expanding. |

## Follow the last call

1. M collects the tokens of `K(wid)`. It lends its child the output descriptor for the expanded argument. The [GD41 walkthrough](Recursive-Argument-Ownership) explains how the caller recovers that descriptor.
2. In K's definition, `x` sits next to `##`, so K takes the raw `wid`. The [paste operation](https://github.com/Slighting4275/MemSafeC/blob/main/src/front/pp.c#L313) checks the combined length, copies `wid` and `z` in order and appends a zero byte.
3. A temporary source manager copies the input. The scanner recognizes one identifier followed by end of input. The [interner](https://github.com/Slighting4275/MemSafeC/blob/main/src/common/intern.c) reuses an exact match or stores a new copy in its arena. A second lookup using the paste buffer finds the same symbol.
4. The generated token records the symbol. The preprocessor frees the paste buffer, destroys the temporary source manager and releases the scanner's token vector. The arena still owns the spelling.
5. The child returns the generated token through M's cache. M copies the token, retires its private argument storage and emits the result. A later spelling read needs a current lookup and permission to read the live bytes.

## Why matching bytes are insufficient

The interner can move its table while preserving what each issued symbol means. That guarantee lasts within the same live interner and arena. It gives the reader no right to follow an old address.

The [replay instructions](https://github.com/Slighting4275/MemSafeC/blob/main/docs/verification/gd42/preflight.md#diagnostic-controls) change just the claimed owner on line 115 of the proof input. The symbol and bytes still match. The checker accepts the live arena owner and rejects the retired scanner copy at `survivor.owner`.

## Scope and verification

The [GD42 proof](https://github.com/Slighting4275/MemSafeC/blob/main/docs/verification/gd42/proof.md) covers a restricted family of identifier pastes under identity macros through the outer emission. It assumes successful service calls and the documented host bounds. Parts of the correspondence with C and the argument for all suspended callers still rely on written reasoning.

[Original obligation 03a](https://github.com/Slighting4275/MemSafeC/blob/main/docs/verification/gd42/acceptance.md#exact-remaining-inference) remains open. For example, when the first argument is stringified, the general proof must still show that a second argument collected earlier stays readable through both passes. GD42 discharged no original production premise.

The [qualification record](https://github.com/Slighting4275/MemSafeC/blob/main/docs/verification/gd42/validation.md) covers 27 mandatory gate runs across three builds and seven separate safety checks. All passed. Four physical target qualifications and independent external assessment remain outstanding.
