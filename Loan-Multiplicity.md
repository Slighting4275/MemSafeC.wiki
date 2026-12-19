# When can a parent write again?

Next, see [why cleanup keeps a borrow live](Hidden-Cleanup-Reads) when the last read happens in a destructor or deferred operation.

In [collect](https://github.com/Slighting4275/MemSafeC/blob/9ef9c0cb9f5095e965870d1e4d0aca4596b52e2d/verification/gd7.sc), the mutable pointer `p` points to `r.tag`. Two fields hold shared references to that integer. Each loop iteration executes these assignments in order.

```c
h.older = h.latest;
h.latest = &*p;
```

A **holder** is a location that carries a reference. A **loan site** is the place in the source where a borrow begins. The same site can create a different loan each time it runs.

| After | `h.older` holds | `h.latest` holds |
|---|---|---|
| Initialization | First initial borrow | Second initial borrow |
| One pass | Second initial borrow | Borrow from pass 1 |
| Two passes | Borrow from pass 1 | Borrow from pass 2 |
| Three passes | Borrow from pass 2 | Borrow from pass 3 |

After two passes, both holders refer to loans from the same site. Finishing the older read still leaves the latest read pending.

## Try the two exit sequences

The compiler accepts this order because the parent write follows both reads.

```c
int a = *h.older;
int b = *h.latest;
*p = a;
return b;
```

The [conflicting version](https://github.com/Slighting4275/MemSafeC/blob/9ef9c0cb9f5095e965870d1e4d0aca4596b52e2d/verification/gd7_conflict.sc) adds a write between the reads. The diagnostic points to the later use and identifies the earlier write that invalidated it.

```c
int a = *h.older;
*p = 2;
int b = *h.latest;  // SC0401
```

From a checkout of the GD7 revision with Fil-C 0.687, run the checks below. The last command intentionally exits with status 1.

```text
make -j6 verify-gd7
build/safec23 check verification/gd7.sc
build/safec23 check verification/gd7_conflict.sc
```

## What the checker establishes

The independent checker works backward from possible reads to find which holders still have a use before replacement. It follows both loop paths, including the edge back to the header. The compiler works forward, carrying origins and invalidations until a reference is used. GD7 compares these results at 116 boundaries for the reviewed program.

The loop also takes and reinstalls one owned heap member on a conditional path. The other member stays in place. Resetting scratch storage leaves the references to the outer tag intact. The checker tracks these changes together across repeated iterations.

The [proof guide](https://github.com/Slighting4275/MemSafeC/blob/9ef9c0cb9f5095e965870d1e4d0aca4596b52e2d/docs/LOAN_MULTIPLICITY.md) describes the assumptions behind the repeated-step argument. General computed destinations, uses hidden inside calls and destructors, and physical allocation behavior remain open. The [validation report](https://github.com/Slighting4275/MemSafeC/blob/9ef9c0cb9f5095e965870d1e4d0aca4596b52e2d/docs/verification/cfbea8e.md) separates those obligations from the measured execution results.

[Ownership across loop iterations](Ownership-Loops) · [Safety verification](Safety-Verification)
