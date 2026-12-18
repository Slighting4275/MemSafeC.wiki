# Deferred reads and frontend simulation

On main, unreleased. Both backends now compile this [constant-return example](https://github.com/Slighting4275/MemSafeC/blob/main/verification/deferred_return.sc) with strict warnings enabled.

```c
int main(void) {
    int x = 3;
    defer { sc_print_i64(x); }
    {
        int x = 4;
        return 0;
    }
}
```

The program prints **3** and exits with status **0**. The deferred read belongs to the outer declaration. The inner declaration gets a distinct generated name and can go unused. Fil-C previously rejected that generated C. The emitter now applies `[[maybe_unused]]` to declarations renamed for deferred binding, including loop initializers. Initializers and destruction still run. Unrelated unused variables still trigger the warning.

See [Jumps and cleanup](Statement-Semantics) for a version that changes the outer value after registration and returns the inner value.

## Reproduce the checks

From a source checkout with Fil-C installed, run

```console
make verify-frontend-certificates
make verify-frontend-simulation
```

The first command checks the induction certificate and production source predicates. The second also compares selected checked-source paths with the compiler’s safety MIR and runs backend examples. Safety MIR records observations such as storage accesses and cleanup. The native and generated C23 backends separately lower checked source.

## What the evidence establishes

The checker verifies that selected expression and statement steps compose across arbitrary finite prefixes, including loop back edges. Each step must start where the previous step ended, with one consistent execution history. The proof depends on a related starting state and correct primitive transitions. Establishing those premises for every production input remains open.

| Evidence | Result for implementation `1e39f51` |
|---|---|
| Induction certificate | 70 constructors across 14 relations, 22 malformed certificates rejected |
| Independent execution | 24 paths, 2,475 ordered MIR events, 1,240 binding comparisons |
| Altered declaration identities | All 24 mutations rejected |
| Historical decisions | 136 accepted and 133 rejected, unchanged |
| Local validation | Nine gates passed, zero cases omitted |

Full release qualification still needs physical target evidence for the same revision.

[Mathematical specification](https://github.com/Slighting4275/MemSafeC/blob/main/docs/FRONTEND_SIMULATION.md) · [Assumptions](https://github.com/Slighting4275/MemSafeC/blob/main/docs/verification/simulation-assumptions.tsv) · [Validation and replay](https://github.com/Slighting4275/MemSafeC/blob/main/docs/verification/1e39f51.md)
