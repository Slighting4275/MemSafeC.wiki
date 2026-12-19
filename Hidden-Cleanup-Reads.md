# Why cleanup keeps a borrow live

A deferred operation runs when its scope exits. A destructor can also read a reference at that point. Both can keep a borrow live after the last ordinary statement that mentions it.

## Read the diagnostic

In the [deferred example](https://github.com/Slighting4275/MemSafeC/blob/3e597ce20e7b4ed702a6bd8cab1e2ded0f875f88/verification/gd8_defer.sc), the program registers a print before it writes through the parent pointer.

```c
int x = 1;
int *p = &x;
const int *q = &*p;
defer { sc_print_i64(*q); }
*p = 9;
return 0;
```

The print still needs `q` when the function returns. The compiler points to `*q` in the deferred expression and marks `*p = 9` with “parent borrow written here”. The write invalidates the borrow before the print executes.

If the print should see the original value, finish cleanup in an inner scope before the write.

```c
int x = 1;
int *p = &x;
{
    const int *q = &*p;
    defer { sc_print_i64(*q); }
}
*p = 9;
return 0;
```

The [destructor example](https://github.com/Slighting4275/MemSafeC/blob/3e597ce20e7b4ed702a6bd8cab1e2ded0f875f88/verification/gd8_conflict.sc) stores the reference in a `Watch`. Its destructor calls `observe`, which reads through that field. The same ordering rule applies even though there is no explicit print in `main`.

## Follow the update through the loop

The [accepted loop](https://github.com/Slighting4275/MemSafeC/blob/3e597ce20e7b4ed702a6bd8cab1e2ded0f875f88/verification/gd8.sc) keeps references in three cells. Each assignment changes one concrete cell. What can the compiler safely forget?

| Write | Information the analysis needs afterward |
|---|---|
| `h.one.ref = &*p` | This identifies one complete field. The new origin can replace the old one. |
| `h.many[n & 1].ref = h.one.ref` | The two array elements share one analysis slot. The other element can still hold an older reference. |
| `dst->ref = &y` | Depending on the branch, the target is `h.one` or `h.many[1]`. Keep earlier possibilities for the cell that might have escaped the write. |

The first assignment permits a **strong update**. The other two need **weak updates** in this representation. Keeping an extra possibility can cause a conservative rejection. Losing the only record of a live reference could allow a conflicting write.

Within each iteration, the scratch watcher reads before arena release. On leaving the loop body, the deferred print reads the single field and the guard reads the first array element. After the loop, the second element is read before the parent write.

## Check the examples

From the repository root with Fil-C 0.687, run the following commands. The last two intentionally return status 1 with `SC0401`.

```text
make -j6 release verify-gd8
build/safec23 check verification/gd8.sc
build/safec23 check verification/gd8_conflict.sc
build/safec23 check verification/gd8_defer.sc
```

The [checker](https://github.com/Slighting4275/MemSafeC/blob/3e597ce20e7b4ed702a6bd8cab1e2ded0f875f88/docs/ALIAS_SENSITIVE_DEMAND.md) works backward from possible reads and compares the required bindings with the forward solver at 229 boundaries. The argument covers finite prefixes of this loop under the documented mapping between source fields and solver slots. Arbitrary computed destinations and destructor writes remain open.

The [measurements](https://github.com/Slighting4275/MemSafeC/blob/3e597ce20e7b4ed702a6bd8cab1e2ded0f875f88/docs/verification/d307b29.md) cover performance and memory separately. At 128 loop-carried holders the solver benchmark ran about 70 times faster on both measured CPUs. Peak process memory increased. The 1,024-holder run still took about an hour of CPU time.

[When can a parent write again?](Loan-Multiplicity) · [Safety verification](Safety-Verification)
