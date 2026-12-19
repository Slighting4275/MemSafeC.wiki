# Ownership across loop iterations

For the next example, see [two surviving references from one loop site](Loan-Multiplicity).

Why can one pointer survive an arena reset while another expires? In the [GD6 source](https://github.com/Slighting4275/MemSafeC/blob/5180fe8c2f477f4726bad91fd882fa33c9aa09c7/verification/gd6.sc), `q` points into the arena. The child reference `c` points through its parent `p` to a field of the outer record. Copying the integer from `*q` into `*c` leaves those storage lifetimes separate.

The [GD5 example](https://github.com/Slighting4275/MemSafeC/blob/5180fe8c2f477f4726bad91fd882fa33c9aa09c7/docs/DYNAMIC_OWNERSHIP.md) tracks which version of an owned pair needs cleanup after a move or replacement. GD6 adds a child reference that stays live across iterations and a shorter borrow that travels inside a temporary.

## Follow one call

Consider `carry(0, 4, 3, 2)`. The owner starts with value 9. Each iteration allocates a scratch integer, writes 4 and copies that value into the outer field.

| Starting x | What the program does | Printed digits |
|---|---|---|
| 0 | Transfer the left member, drop the remaining right member, consume owner 9 and install owner 5. Reset the arena and continue. | `1289` |
| 1 | Repeat with owner 5. Reset the arena and break when x reaches 2. | `1285` |
| Exit | Read through the child one last time, write through the parent and drop the final owner. | `5` |

The first two digits in each iteration identify the transferred payload and the remaining member. The `8` comes from `sink`, followed by the value of the owner it consumes. The two owners with value 5 have distinct lifetimes. This call prints `128912855` and returns 2.

## Replay the checks

From the MemSafeC source root with Fil-C 0.687 installed at `/opt/fil/bin/filcc`, run

~~~text
make -j6 verify-gd5 verify-gd6 verify-evidence-preservation
~~~

The full GD6 program makes three calls. Both backends print `912891285512895`. Exit status 3 is the value returned by the third call. The Make target checks that status and should succeed.

## What the result covers

The checker considers seven incoming state classes and 16 assignments to four conditions. For each of those 112 cases it compares the expected events and continuation with safety MIR, both native LIR phases and the supported generated C fragment. Every back edge must produce a state covered by the next iteration. That step supports induction over finite prefixes of this particular loop under the [recorded assumptions](https://github.com/Slighting4275/MemSafeC/blob/5180fe8c2f477f4726bad91fd882fa33c9aa09c7/docs/GENERALIZED_OWNERSHIP.md).

The [owned-pointer example](https://github.com/Slighting4275/MemSafeC/blob/5180fe8c2f477f4726bad91fd882fa33c9aa09c7/verification/gd6_owned.sc) checks a separate case involving `_Take` and reinstallation. General aliasing, multiple surviving descendants from one borrow site and full executable correspondence remain open.

[Validation report](https://github.com/Slighting4275/MemSafeC/blob/5180fe8c2f477f4726bad91fd882fa33c9aa09c7/docs/verification/30021c9.md) · [Safety verification](Safety-Verification) · [Condition witnesses](Condition-Witnesses)
