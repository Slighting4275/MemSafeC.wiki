# Cleanup after replacing an owned field (GD14)

Why does the first iteration print `199`? The first digit comes from the old value. The second shows a change that its destructor made through a pointer. The third comes from the replacement when it leaves scope. [Read the example](https://github.com/Slighting4275/MemSafeC/blob/e224e806f74d716dee3760a4bf3093906c710e20/verification/gd14.sc)

## Follow the assignment

In the first iteration, `p` points to an arena integer containing `1`. Both `box.watch.ref` and `cell.ref` point to that integer. The old watch also points to `cell`. The assignment replaces the watch through a pointer to the box.

```c
dest->watch = (struct Watch){&outside, nullptr};
sc_print_i64(*cell.ref);
```

1. The compiler records whether the old watch needs cleanup and saves its references. The replacement points to `outside`, which contains `9`.
2. After the store, the old watch’s destructor reads `1` and redirects `cell.ref` to `cell.other`, which points to `outside`.
3. The explicit print now reads `9`. At scope exit, the replacement’s destructor prints another `9`. Its target is null, so it performs no further update.

The arena resets after cleanup. The next two iterations start with `2` and `3`, producing `299` and `399`. The complete output is `199299399` without a trailing newline.

## Replay the checks

From the repository root with Fil-C 0.687 installed at `/opt/fil/bin/filcc`, run

```sh
make -j6 verify-filc-policy verify-gd14
./build/tests/gd14.native
./build/tests/gd14_check build/tests/gd14.cert
```

The native example prints the nine digits. The standalone checker verifies a 209-byte trace from generated C and rejects 418 altered or truncated inputs. The frontend check examines the saved references, store and cleanup order for five target configurations. [Trace checker](https://github.com/Slighting4275/MemSafeC/blob/e224e806f74d716dee3760a4bf3093906c710e20/verification/gd14_check.c) · [Event checker](https://github.com/Slighting4275/MemSafeC/blob/e224e806f74d716dee3760a4bf3093906c710e20/verification/gd14_events.c)

## What the checks establish

The transfer proof assumes the compiler includes every possible destination and preserves references held by other live activations. Establishing those assumptions for all callers and every release remains open. All nine local gates passed on `24d21b4`. Physical qualification and independent assessment are pending. [Model and assumptions](https://github.com/Slighting4275/MemSafeC/blob/e224e806f74d716dee3760a4bf3093906c710e20/docs/verification/gd14/model.md) · [Results](https://github.com/Slighting4275/MemSafeC/blob/e224e806f74d716dee3760a4bf3093906c710e20/docs/verification/gd14/report.md) · [Safety verification](Safety-Verification)
