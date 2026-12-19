# Partial writes and cleanup before release (GD13)

GD13 corrects a discrepancy between native Linux and generated C when a file-size limit interrupts a write. It also follows the destructor that reads arena storage before the arena resets. [GD13 verification scope](https://github.com/Slighting4275/MemSafeC/blob/f383d0375dd5ee2ca7c7a8e8f229ebcfebfd0e72/docs/GD13_RELEASE.md)

## Read the short-write result

The regression asks each backend to write seven bytes to a fresh file. A file-size limit applies only to the child process.

| File-size limit | First write result on both backends | File contents |
|---:|---|---|
| 0 bytes | Error | Empty |
| 3 bytes | Short count of 3 | `ABC` |
| 7 bytes | Count of 7 | `ABCDEFG` |

At three bytes in GD12, both backends left `ABC` in the file. Native Linux returned 3 and generated C reported a flush error. GD13 configures newly opened output streams as unbuffered, so the generated-C write can report the completed prefix. Subsequent writes at the limit fail, and the regression checks that writes to the closed descriptor fail. The Linux x86-64 checks ran on a physical host. Linux AArch64 native checks ran under QEMU. [Regression source](https://github.com/Slighting4275/MemSafeC/blob/81eda1e2a130acadc335196e3f8c888ded41f508/verification/gd13_stream.sc) · [Measured observations](https://github.com/Slighting4275/MemSafeC/blob/f383d0375dd5ee2ca7c7a8e8f229ebcfebfd0e72/docs/verification/gd13/report.md#execution-and-qualification)

If stream configuration fails, the generated-C runtime closes the acquired stream and leaves its slot empty. Opening the file may already have created or truncated it. A negative result can therefore follow an external change. [Service postconditions](https://github.com/Slighting4275/MemSafeC/blob/f383d0375dd5ee2ca7c7a8e8f229ebcfebfd0e72/docs/GD13_RELEASE.md#stream-postconditions)

## Follow the destructor before reset

The cleanup loop stores an arena-backed reference in a field of a `Watch`. A deferred read and the destructor both read the current arena allocation. The loop then replaces `h.x` with a reference to an enclosing local before reset. Three iterations produce `119229339`. GD13 follows the original destructor call in native LIR and the inlined loads after optimization, checking the selected arena arguments on both projections. [Cleanup source](https://github.com/Slighting4275/MemSafeC/blob/81eda1e2a130acadc335196e3f8c888ded41f508/verification/gd12.sc) · [GD12 walkthrough](Arena-Release-Authority) · [Destructor evidence](https://github.com/Slighting4275/MemSafeC/blob/f383d0375dd5ee2ca7c7a8e8f229ebcfebfd0e72/docs/GD13_RELEASE.md#executed-destructor)

## Replay and qualification

Use Fil-C 0.687 from the source checkout.

```sh
make -j6 verify-filc-policy verify-gd13
build/tests/gd13_check build/tests/gd13.cert --mutations
```

The 318-byte certificate passed replay and rejected 637 malformed inputs. All nine local qualification gates passed with zero omissions on implementation `81eda1e`. The general release-authority proof still depends on complete membership, cleanup and lowering relationships. MSC-024 remains partial. Same-source physical runs on four platforms and independent assessment are pending. [Validation report](https://github.com/Slighting4275/MemSafeC/blob/f383d0375dd5ee2ca7c7a8e8f229ebcfebfd0e72/docs/verification/gd13/report.md) · [Completion matrix](https://github.com/Slighting4275/MemSafeC/blob/f383d0375dd5ee2ca7c7a8e8f229ebcfebfd0e72/docs/verification/gd13/completion.tsv)
