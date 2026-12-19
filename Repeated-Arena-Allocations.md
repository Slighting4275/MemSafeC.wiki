# Repeated arena allocations (GD16)

Can the compiler forget an old reference when a loop writes a new one? The answer depends on which object the write reaches. Even if every iteration calls `arena_alloc` at the same line, the objects can be live at the same time.

## Follow the first object

In [the regression program](https://github.com/Slighting4275/MemSafeC/blob/3bb8d5d1cffce1034953da41ab4fafc65240ee08/verification/gd16.sc), each object has two fields. One points to `x` (7) and its sibling points to `y` (9). The loop saves the first object in `first`. After three allocations, `first->ref` must still lead to 7.

| After allocation | Newest object | Older objects | Where `first` points after the iteration |
| --- | --- | --- | --- |
| 1 | A | None | A |
| 2 | B | A | A |
| 3 | C | A and B | A |

A **holder** is a location that stores a reference. Its **origin** tells the analysis where the reference came from. The compiler can group several older holders in one entry. Two names for A still reach one object, while one entry for A and B can represent two objects.

A **strong update** replaces the previous set of origins. In this model, the compiler can do that for an exact field of the newest object when it is the only possible target. A write to the older group may leave another object untouched. A **weak update** keeps the previous origins and adds the new ones so a later read can still find them.

## Why the exit code missed the bug

GD15 moved the previous object into the older group during region analysis. Borrow analysis missed the corresponding transfer. The load could still find the same origin through the newest object because every iteration stored `&x`. That hid the missing information in the older group.

| Origins observed at the load | GD15 | GD16 |
| --- | ---: | ---: |
| Older group | 0 | 1 |
| Newest object | 1 | 1 |
| Combined result | 1 | 1 |

GD16 transfers the previous loan origins and invalidation status field by field before clearing the entries for fresh storage. The [production observer](https://github.com/Slighting4275/MemSafeC/blob/3bb8d5d1cffce1034953da41ab4fafc65240ee08/verification/gd16_events.c) checks the older group directly.

## Replay the checks

From the repository root with Fil-C 0.687 installed, run

```sh
make -j6 verify-filc-policy verify-gd16
build/tests/gd16_check build/tests/gd16.cert
sha256sum build/tests/gd16.cert
```

The checker should print `GD16 occurrence induction and demand transpose 56 bytes 112 refusals`. The certificate SHA-256 is `7969f19ef9f4d9a77a41cd59cc33f9e15f4e19e66fa503202f1da0981a52f25a`. The native example exits successfully without printing anything because `main` subtracts 7 from the result.

The proof checks that the modeled transfers preserve surviving origins for arbitrarily many iterations. It also checks which earlier values a later read needs. The general proof still has to cover how the compiler represents every relevant call, return and cleanup effect before authorizing a release.

[Proof rules](https://github.com/Slighting4275/MemSafeC/blob/3bb8d5d1cffce1034953da41ab4fafc65240ee08/docs/verification/gd16/rules.md) · [Qualification results](https://github.com/Slighting4275/MemSafeC/blob/3bb8d5d1cffce1034953da41ab4fafc65240ee08/docs/verification/gd16/report.md) · [GD15 storage and stream proofs](Storage-and-Stream-Proofs)
