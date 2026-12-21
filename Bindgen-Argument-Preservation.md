# Bindgen argument preservation

## GD39 lexical suffix preservation

GD39 checks a restricted family of object-like forwarding chains, including `M(wid)` where `M` expands to `K`. The pending lexical suffix survives scheduling, cleanup, rescan and collection through the first paste operands. The proof covers an optional first `*` replacement and its applicable vector growth case under the documented host contracts and source interpretations.

Run `make -j6 verify-gd39` with the pinned Fil-C driver. Original obligations 03a, 03b, 03c and 12b remain open, and original production premise elimination remains zero. See the [GD39 assessment](https://github.com/Slighting4275/MemSafeC/blob/main/docs/verification/gd39/report.md) for the exact domain and independent replay.

GD37 checks how an argument token collected by the preprocessor keeps its position while the caller is suspended. In `sc_pp_read_args`, a token popped at `pp.c:425` is appended to the raw argument vector at `445`. The local proof tracks the selected occurrence through later appends, backing replacement and restoration of a read share. Retiring a backing requires separate disposal authority and no remaining interior reference.

The checked result assumes a represented input stack, the specified host allocation behavior and the reviewed source transfer relationships. It does not establish that every production token's spelling bytes and hide chain are live. That missing relationship starts at the input pop and remains necessary for the original 03a theorem, suspended caller obligations 03b and 03c, and operand obligation 12b. No original production premise was eliminated.

Run `make -j6 verify-gd37` using the pinned Fil-C driver to reproduce the local checks. `build/tests/gd37_check --production build/gd37/argument.cert` reports the outstanding production demand with exit 86. The detailed statements, source inventory, proof boundaries and replay instructions are in `docs/verification/gd37/` in the source repository.

The implementation passed all 27 mandatory gate executions across the committed build and two independently extracted builds, plus seven separate safety checks. Four physical target qualifications and independent external assessment remain outstanding. MSC-024 remains open.

## GD38 lexical provenance

GD38 derives source ownership, initialized spelling intervals, lexical ancestry, initial hide and read access for a restricted parameterized production family. It follows the occurrence through collection and the first paste, applying the GD37 storage theorem. The derivation uses the reviewed source and host contracts. Arbitrary preceding expansions and suspended caller relationships remain open, as do original-scope 03a and 12b. No original production premise was eliminated.

Run `make -j6 verify-gd38` with the pinned Fil-C driver. The precise domain, independent replay and remaining inference are documented in `docs/verification/gd38/` in the source repository. The implementation passed 27 mandatory gate executions and seven separate safety checks. Physical target qualification and external assessment remain outstanding.
