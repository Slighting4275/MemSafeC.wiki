# How GD4 checks a loop condition

In the [counting loop](https://github.com/Slighting4275/MemSafeC/blob/092f13cd8846a0c5bab77cf495ca18d752922ac8/verification/gd4.sc), the same line makes a different decision on the final visit.

```c
int climb(uint64_t x, uint64_t y) {
    while (x < y) {
        x = x + 1;
    }
    return 17;
}
```

For `climb(1, 4)`, the checker reconstructs these steps.

| Visit | Inputs | Decision | Next step |
|---|---|---|---|
| 0 | 1, 4 | True | Set x to 2 |
| 1 | 2, 4 | True | Set x to 3 |
| 2 | 3, 4 | True | Set x to 4 |
| 3 | 4, 4 | False | Return 17 |

A witness identifies the function call, condition site and visit. Swapping two true visits fails replay because the incoming values and next states differ. The certificate also checks a separate example starting at `(2, 4)`. Only the first call appears in `main`.

## What the checker verifies

The checked frontend produces three separate representations. Each contributes different evidence.

- **Safety MIR** records ordered reads, an initialized result and labeled destinations. Verification-only callbacks connect those records to the comparison that produced them. Replay checks the operand identities and the definite and possible initialization facts.
- **Native LIR** can move the repeated test to the end of the loop body. The checker follows both original and optimized graphs to verify that they test the updated value against the same bound.
- **Generated C23** captures the operands and compares them in a common type. The checker verifies the emitted loop and comparison form.

The table illustrates one call. The induction starts with arbitrary unsigned 64-bit inputs. If x is already at least y, the loop exits immediately. Otherwise x is strictly below the largest unsigned word, so adding one cannot overflow. Both native graphs must carry the new x and unchanged y to the next decision. This establishes the same rule for every finite prefix of this loop.

## Replay locally

Use the MemSafeC source checkout on `verification/msc024-condition-witnesses` with Fil-C 0.687 installed at `/opt/fil/bin/filcc`.

```console
make verify-filc-policy verify-gd4
```

To recheck the existing certificate without regenerating it, run this command from the same checkout.

```console
build/tests/gd4_check verification/gd3.sc build/tests/gd3.c build/tests/gd3.cert verification/gd4.sc build/tests/gd4.c build/tests/gd4.cert
```

The successful GD4 line reports 78,280 bytes, 14 condition origins, seven visits and 28 rejected mutations. The full Make target also checks 384 typed comparisons and the [conditional cleanup example](Cross-Projection). Those additional checks require more than the certificate alone.

## Limits and qualification

The loop has no live loans or pending destructors. The separate cleanup result assumes that each live flag describes the correct object on the selected path. General loops with conditional moves, borrowed values and cleanup still need a combined proof. The current recursive and short-circuit examples check specific executions.

[Safety verification](Safety-Verification) · [Mathematical rules and assumptions](https://github.com/Slighting4275/MemSafeC/blob/092f13cd8846a0c5bab77cf495ca18d752922ac8/docs/CONDITION_WITNESSES.md) · [Qualification and reproduction](https://github.com/Slighting4275/MemSafeC/blob/092f13cd8846a0c5bab77cf495ca18d752922ac8/docs/verification/adac849.md)
