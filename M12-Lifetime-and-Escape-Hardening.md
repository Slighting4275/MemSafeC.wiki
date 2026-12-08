# M12 Lifetime and Escape Hardening

M12 is available on `main` and awaiting release review. v11.0.0 remains the current release. The freeze on new `sc_*` built-ins and intrinsics remains active. [M12 specification](https://github.com/Slighting4275/MemSafeC/blob/c6b64fbd29c2feb8fe946f40a13ce7b6de1b349f/docs/SPEC.md#410-m12--compile-time-lifetime--escape-hardening)

## Backing storage and calls

- **Regions and slices.** The checker follows backing storage through slice creation, sub-slicing, pointer aliases, and assignments. It distinguishes static storage, individual arenas, caller-supplied parameters, and lexical locals. An overwrite replaces the previous provenance. Branches and loops combine the origins that can reach a use.
- **Structs.** Struct initialization, field writes, and copies preserve the provenance of each reference-bearing field. The checker applies the escape rules to every field when returning or storing the struct. Extracting a single field uses that field’s provenance.
- **Calls.** Summaries account for recursive calls and function bodies supplied in separate files. At a call, the compiler substitutes the actual arguments’ lifetimes into returned values, struct fields, and out-parameter writes. A conditional write preserves the previous value on paths that skip it. Without a body, the compiler conservatively accounts for possible aliases and writes using the declaration and its lifetime qualifiers.

## Reset and free a lexical arena

`arena reset A;` invalidates references to the current allocations and keeps `A` open. `arena free A;` also closes the arena until the next entry into its block. Both operate on the nearest enclosing arena with that name. Calling code can overwrite an invalidated variable or field with a fresh reference before reading it.

```c
int value_after_reset(void) {
    int result = 0;
    arena Scratch {
        int *value = arena_alloc(Scratch, int);
        *value = 7;
        arena reset Scratch;
        value = arena_alloc(Scratch, int);
        *value = 42;
        result = *value;
        arena free Scratch;
    }
    return result;
}
```

Check the example with `./build/safec23 check example.sc`. Reading `*value` after the reset and before the new assignment produces `SC0406`. [Diagnostic codes](Diagnostics)

| Code | Lifetime violation |
|---|---|
| `SC0402` | Returning a reference to the current function’s stack storage |
| `SC0403` | Escaping a lexical arena or naming an arena outside its scope |
| `SC0405` | Storing a reference in a destination that can outlive its backing storage |
| `SC0406` | Using a reference invalidated by a reset or free |
| `SC0407` | Allocating, resetting, or freeing a binding that was already freed |

## M12d verification

The gate ran at `c6b64fb`. Full `make test` passed through M12c, including Backend A under `-Wall -Wextra -Werror`, DWARF, `.eh_frame`, and GDB checks, QEMU AArch64, Wine Win64, and Mach-O SHA-256 signature verification. Both `sc_inspect` matrices passed 135/135. The x86-64 GDB tests passed through QEMU because the host blocked native ptrace. M12c included 28 exact-span compile-fail cases, four compile-pass cases, and 12 executions across six configurations.

All 18 native comparisons matched v11.0.0 (`d4d54af`) byte-for-byte in `.text` and `.eh_frame` across SSE2, AVX2, and AArch64 NEON, with and without `-g`. Backend A’s emitted benchmark C and compiled `.text` also matched v11.0.0 byte-for-byte.

Two blocks of seven sequential `SC_BENCH_AVX2=1 make bench` runs on logical CPU 1 verified checksum exit `76` on every execution. The table gives medians and paired ratios against Plain C `-O3`, calculated from reported ns/op.

| Configuration | First wall time | First ns/op | First ratio | Repeat wall time | Repeat ns/op | Repeat ratio |
|---|---:|---:|---:|---:|---:|---:|
| Plain C `-O3` | 5.93 ms | 0.1157 | 1.0000× | 5.94 ms | 0.1161 | 1.0000× |
| Backend A `-O3` | 5.99 ms | 0.1170 | 1.0026× | 5.85 ms | 0.1142 | 0.9974× |
| `verify-filc` | 44.04 ms | 0.8601 | 7.4415× | 43.06 ms | 0.8411 | 7.3587× |
| Native x86-64 SSE2 | 8.14 ms | 0.1590 | 1.3373× | 7.68 ms | 0.1500 | 1.3213× |
| Native x86-64 AVX2 | 3.71 ms | 0.0726 | 0.6229× | 3.60 ms | 0.0704 | 0.6160× |

SSE2 and AVX2 met their 1.50× and 1.00× limits in both blocks. Backend A exceeded its 1.00× limit in the first block and met it on repeat.

The seed-0 Fil-C suite completed 10,020 mutations and 20 corpus seeds on each target with zero compiler or harness traps, crashes, or Fil-C panics. All 304 checked inputs per target reached machine encoding. Calls resolved in 197 cases initially and in all 107 remaining cases on replay, for 321/321 external-dependency cases overall.
