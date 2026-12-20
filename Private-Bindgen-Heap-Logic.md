# Memory ownership during token pasting

The GD31 bindgen example uses one macro to declare two functions. The preprocessor has to keep the spelling of each name alive after it frees the temporary buffers used to build it.

```c
#define J(...) __VA_OPT__(wi ## d) ## ge ## t
int J(x)(void);
int J()(void);
```

| Invocation | Inside `__VA_OPT__` | Remaining pastes | Function name |
|---|---|---|---|
| `J(x)` | `wi` and `d` form `wid` | `wid` and `ge` form `widge`, then add `t` | `widget` |
| `J()` | The empty argument leaves a placemarker | The placemarker leaves `ge` unchanged, then add `t` | `get` |

## Why the order matters

The preprocessor compacts a token vector in place. It captures the left operand by value, reads the right operand, then writes the result into the old left slot. After a successful step the unread suffix must still contain exactly the tokens awaiting processing.

At the top of each loop iteration, the input cursor equals the number of output tokens plus twice the number of completed pastes. An ordinary token advances both the cursor and the output length by one. A paste consumes the operator and right operand while replacing an existing output token. That explains the factor of two.

The memory checks distinguish read access, permission to write a range, and authority to free its allocation. If storage moves, the next access needs the current allocation even when the machine address happens to be the same.

## Reproduce the checks

Use the project's pinned Fil-C 0.687 toolchain from a source checkout.

```sh
make verify-filc-policy
make -j6 verify-gd31
```

The independent replay checks 5,306 records across six explicit initializer orders and one unpermuted run. It compares the token sequence, occupied symbol slots, hide-list membership, resumed processing and emitted declarations.

## What remains open

The example exercises both folds. A general proof still needs to show that every recursive caller supplies both live spellings, their hide lists and the same current symbol table at the paste operation in `src/front/pp.c`. Nine caller obligations remain open. All nine local validation gates passed. Four physical target qualifications and an independent assessment remain outstanding.

See also [the preceding recursive frame checks](Private-Bindgen-Recursive-Frames).

[Example header](https://github.com/Slighting4275/MemSafeC/blob/main/verification/gd31/example.h) · [Proof rules](https://github.com/Slighting4275/MemSafeC/blob/main/docs/verification/gd31/rules.md) · [Qualification decisions](https://github.com/Slighting4275/MemSafeC/blob/main/docs/verification/gd31/decisions.md)
