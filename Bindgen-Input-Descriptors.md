# What bindgen needs after a macro returns

Try this small header from the GD35 regression.

```c
#define D ;
int x D
```

The preprocessor replaces `D` with a semicolon. Bindgen succeeds. The original verification tool nevertheless reported missing state after the macro body was freed. Why could both happen?

## A stack has two parts

The pending tokens live in an array. A separate object, the **descriptor**, holds the array pointer, the number of pending tokens and the capacity. Growing the array can replace its storage while the caller keeps the same descriptor.

After the macro schedules its semicolon and releases its temporary body, the caller checks the stack length and pops the next token. The original observer tracked the array but missed the length field. Its traversal reached all 41 recorded edges. A more thorough walk over those same edges could never have recovered the missing field.

GD35 records the active input descriptor as well. A separate check captures the caller's stack address and follows that object across cleanup and the next pop. The original GD35 correction recorded 42 edges. The later output descriptor correction records 43. A control deliberately omits the descriptor and still keeps the array.

## What the larger examples check

| Example | What the checker follows | Input descriptor coverage |
|---|---|---|
| Successful nested expansion | Two uses of the cached `widget` result and two resumed pops | 8 of 8 cleanup observations |
| Failed paste | A child leaves `start` in a marked cache, then the caller unwinds without reading it again | 7 of 7 cleanup observations |

GD33 followed the order of token occurrences. GD34 checked the order of scanning and scheduling together and tracked which hide-list nodes the preprocessor constructed. GD35 adds the input descriptor checks and follows the operands of both paste loops. In the successful example, `wid` and `ge` first become `widge`. The next paste uses that result and `t` to form `widget`.

## Reproduce the checks

From the source root with the project's pinned Fil-C installation, run

```sh
make -j6 verify-gd35-replay
build/tests/gd35_observe min
build/tests/gd35_replay build/gd35/fold.cert
```

For the negative control, run `build/tests/gd35_control min` separately. Exit 74 means the witness detected the missing input length. The bindgen operation itself still succeeds.

## What remains open

The position proof identifies the compacted left operand and the unread right operand under its stated assumptions. It cannot by itself establish permission to overwrite the left slot or the lifetime of both spellings. The follow-up records the caller’s initially empty output descriptor at cleanup and checks its subsequent append. A missing observation alone does not demonstrate an escaping pointer.

All nine local gates passed on the corrective implementation and in each of two extracted builds. A separate safety validation passed all seven checks. Four physical target checks and independent assessment remain outstanding. This verification change leaves the compiler's behavior unchanged.

See also [Argument publication and recursive calls](Private-Bindgen-Joint-Induction) and [Memory ownership during token pasting](Private-Bindgen-Heap-Logic).

[Qualification report](https://github.com/Slighting4275/MemSafeC/blob/main/docs/verification/gd35/report.md) · [Operand proof](https://github.com/Slighting4275/MemSafeC/blob/main/docs/verification/gd35/operands.md) · [Replay instructions](https://github.com/Slighting4275/MemSafeC/blob/main/docs/verification/gd35/review.md)

## Corrective replay before GD36

The follow-up binds each raw retirement to its earlier live owner, checks current allocation events and graph edges, and tracks the selected token's constructor through copying. Its independent reader accepts the preserved minimal and paired fixtures and rejects all four recovered review discrepancies. The regression checks 15 original negative cases, 14 additional negative cases and two consistent renamings. Eight existing live certificate identities remain unchanged.

The finite replay checks consistency under its stated observer and service assumptions. Physical address attribution, unobserved aliases and general caller permissions remain assumptions. It does not establish the universal production theorem. Nine of the twelve original obligations remain open and the five-obligation cycle remains at zero closed.

The exact corrective commit is `5205c5a8e6f7eac7847f7b138fe93032c5b9051b`. The release reporter records incomplete physical qualification after its nine local gates pass. Clean builds are required when changing transitive observer inputs because some incremental Make dependencies are incomplete.
