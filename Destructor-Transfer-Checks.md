# Following a reference through destructor writes (GD17)

A destructor can copy a reference into storage that survives cleanup. If the write might be skipped, a later read could see either the previous reference or the copied one. MemSafeC keeps both possibilities in the borrow checker.

## Why the checker visits a transfer more than once

The [GD17 regression](https://github.com/Slighting4275/MemSafeC/blob/05d984901432265351030d6e1c6d976c98cef2b3/verification/gd17_rows.c) uses four storage locations, called holders. Each holder has a row of bits. A set bit identifies one possible origin of its reference. In the 65-bit case, origins 0 and 64 occupy different machine words.

The checker encounters the copy from holder 1 to holder 2 **before** the copy from holder 0 to holder 1. The test also includes a duplicate copy and a self-copy. Follow the set bits through the scans.

| Holder | Before cleanup | After the first scan | At completion |
|---|---|---|---|
| 0 | 64 | 64 | 64 |
| 1 | 0 | 0, 64 | 0, 64 |
| 2 | Empty | 0 | 0, 64 |
| 3 | Empty | Empty | Empty |

The first scan gives holder 2 origin 0. Only later in that scan does holder 1 acquire origin 64. A second scan carries 64 to holder 2. A final scan confirms that nothing changed. Repeating the analysis does not run the destructor again.

## Which error survives?

The test marks holder 0 invalid at source offset 12. Holder 1 inherits that record. Holder 2 already has a different record at offset 23, so it keeps 23 even after acquiring both origins. Holder 3 remains untouched. The test also checks the saved input state and repeats the transfer to verify that the result stays stable.

## Replay with Fil-C

From the repository root with Fil-C 0.687 installed at `/opt/fil/bin/filcc`, run

```sh
make -j6 verify-filc-policy verify-gd17
sha256sum build/tests/gd17.cert
```

For [the GD17 implementation](https://github.com/Slighting4275/MemSafeC/blob/05d984901432265351030d6e1c6d976c98cef2b3/verification/gd17.mk), expect a 27-byte certificate and 54 rejected variants. The SHA-256 digest is `84d70c30e740ab569911747fdb7fe8ad54e28fb6451784fbd6c4338a1b30548d`. The row test covers widths 0, 1, 63, 64, 65 and 129. The [proof rules](https://github.com/Slighting4275/MemSafeC/blob/05d984901432265351030d6e1c6d976c98cef2b3/docs/verification/gd17/rules.md) explain how induction extends the argument to arbitrary represented widths.

## What remains open

The local proof establishes when a union adds an origin and how a weak assignment propagates the first invalidation record. It starts from the cleanup transfers supplied by the compiler. A missing write in a nested destructor helper could leave a valid row with an incomplete set of origins. Proving that every relevant write reaches the correct caller storage remains part of MSC-024.

See the [GD17 dashboard](https://github.com/Slighting4275/MemSafeC/blob/05d984901432265351030d6e1c6d976c98cef2b3/docs/verification/gd17/report.md), [safety verification](Safety-Verification) and [repeated arena allocations](Repeated-Arena-Allocations).
