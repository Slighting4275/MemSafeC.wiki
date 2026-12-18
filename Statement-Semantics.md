# Jumps, deferred reads and cleanup

These changes are on main and unreleased.

## Which variable does defer read?

A deferred expression uses the declaration visible when you register it. It reads that variable’s value when the scope exits. Try saving this as `shadow.sc`.

```c
int choose(void) {
    int x = 2;
    defer { sc_print_i64(x); }
    x = 3;
    {
        int x = 4;
        return x;
    }
}

int main(void) {
    sc_print_i64(choose());
    return 0;
}
```

The program prints **34**. The return captures the inner value 4. Before the caller can print it, the deferred expression prints the outer variable’s current value 3.

```console
build/safec23 build --backend=native --no-review shadow.sc -o shadow-native
./shadow-native
build/safec23 build --backend=filcc --no-review shadow.sc -o shadow-filcc
./shadow-filcc
```

If you replace `return x;` with `return 0;`, both backends print **30**. The deferred read prints 3 and the caller prints 0. The [standalone constant-return example](Frontend-Simulation) prints only **3** because it has no caller printing the return value.

## How to fix SC0221

Two blocks can have the same depth and still own different cleanup actions. A jump out of one block cannot enter its sibling. Put a shared exit label after both blocks in their enclosing scope. Keep each owned declaration on every path that needs it. A jump cannot skip or repeat an owned declaration in a scope that stays active.

For each exited scope, deferred operations run first, followed by eligible drops and then any required arena release. Cleanup starts at the innermost scope. Within each category, the most recently registered action runs first.

## Where control resumes

| Transfer | Destination |
|---|---|
| `continue` in a while or do-while loop | The condition |
| `continue` in a for loop | The step, then the condition |
| `continue` in a switch inside a loop | The enclosing loop’s continue target |
| `break` | The nearest enclosing switch or loop exit |
| `[[fallthrough]];` | The next case body, without a new selector match |

For a tagged union, falling through from case A into case B does not prove B is active. Accessing B’s payload there can produce `SC0504`. End case A before B or test the tag again before reading the payload.

## Replay the checks

Run `make verify-statement-semantics` in the source checkout. The independent evaluator compared 64 generated executions with safety MIR and checked the results on both backends. Separate tests exercised nested arena cleanup and a terminal exit. These checks cover selected paths. General statement preservation remains open.

[Validation report](https://github.com/Slighting4275/MemSafeC/blob/main/docs/verification/995428f.md) · [Statement model](https://github.com/Slighting4275/MemSafeC/blob/main/docs/STATEMENT_SEMANTICS.md) · [Safety verification](Safety-Verification)
