# References across arena reset and free (GD12)

An arena reset retires its current allocations. A reference copied into a struct field still depends on the allocation it points to. If a later read uses that retired storage, MemSafeC reports `SC0406`. In the GD12 example, cleanup finishes using the arena reference before reset, and the post-reset read reaches live storage. [MSC-024 dashboard](https://github.com/Slighting4275/MemSafeC/blob/ff851997014bef895082f2309b0eee18987ece29/docs/GD12_AUTHORITY.md)

## Follow one iteration

1. Allocate an integer in arena `a` and store the reference in `h.x`. Store a reference to the local `z` in `h.y`.
2. Leave the inner block. Its deferred operation and the `Watch` destructor both read the arena integer.
3. Assign `h.x = h.y` and reset the arena. The next read through `h.x` uses the live local `z`.

Each iteration prints the arena value twice and then prints `9`. The three-iteration fixture produces `119229339`. The generated-C observer checks allocation identity, initialization, and release order. Native LIR replay checks the selected arguments and terminal paths on five target configurations. [Cleanup loop](https://github.com/Slighting4275/MemSafeC/blob/d0323a4704a78bd6c6f1247bd2cd4093375ce5a5/verification/gd12.sc) · [Validation report](https://github.com/Slighting4275/MemSafeC/blob/ff851997014bef895082f2309b0eee18987ece29/docs/verification/gd12/report.md)

## A failed write can leave visible bytes

The GD12 Linux probe wrote seven bytes to a fresh file under a limit applied only to the child process. GD13 corrected the three-byte result so both backends return 3. [GD13 results](Partial-Writes-and-Cleanup)

| File size limit | Native Linux | Generated C | Resulting file |
|---:|---|---|---|
| 0 bytes | Failure | Failure | Empty |
| 3 bytes | Short count of 3 | Flush failure | `ABC` |
| 7 bytes | Count of 7 | Count of 7 | `ABCDEFG` |

A flush failure can follow observable progress. The generated-C close helper clears the stream slot whether close succeeds or reports an error. This rules out an immediate second close on that slot before it is reused. [Stream contracts](https://github.com/Slighting4275/MemSafeC/blob/ff851997014bef895082f2309b0eee18987ece29/docs/GD12_AUTHORITY.md#partial-effects-and-continuation) · [Failure matrix](https://github.com/Slighting4275/MemSafeC/blob/ff851997014bef895082f2309b0eee18987ece29/docs/verification/gd12/failures.tsv)

## Replay and qualification

From the source checkout, run the focused targets with Fil-C 0.687.

```sh
make -j6 verify-filc-policy verify-gd12
```

The independent checker agrees with 512 reset and free decisions, including 214 required `SC0406` rejections. The 120,345-byte certificate replay rejected 2,153 mutations and truncations. GD12 also widens the bitset word-count calculation, covering all unsigned 32-bit widths without wraparound in the rounding step. [Checker](https://github.com/Slighting4275/MemSafeC/blob/d0323a4704a78bd6c6f1247bd2cd4093375ce5a5/verification/gd12_check.c) · [Certificate and replay](https://github.com/Slighting4275/MemSafeC/blob/ff851997014bef895082f2309b0eee18987ece29/docs/GD12_AUTHORITY.md#certificate-and-replay)

All nine local gates passed with zero omissions on implementation `d0323a4`. MSC-024 remains partial. Linux x86-64 ran physically, Linux AArch64 ran under QEMU, Windows x86-64 ran under Wine, and both macOS targets were cross-built. General lowered release authority, remaining runtime contracts, same-source physical runs on four targets, and independent external review are open. [Gate report](https://github.com/Slighting4275/MemSafeC/blob/ff851997014bef895082f2309b0eee18987ece29/docs/verification/gd12/gates.json) · [Completion matrix](https://github.com/Slighting4275/MemSafeC/blob/ff851997014bef895082f2309b0eee18987ece29/docs/verification/gd12/completion.tsv)
