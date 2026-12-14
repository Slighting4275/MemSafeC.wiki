# Compiler Architecture

MemSafeC (`safec23`) is structured as strictly decoupled passes written in ISO C23 and compiled with Fil-C (`filcc -std=c23 -Wall -Wextra -Werror`):

1. **Common Infrastructure (`src/common/`):** Bump arena allocator, FNV-1a string interner, source span manager, Rust-style diagnostic renderer, multi-word bitsets, Union-Find, and `TargetInfo`.
2. **Frontend (`src/front/`):** C23 + Safe C23 lexer, standalone C23 preprocessor (`pp.c`), and recursive-descent parser producing arena-allocated AST nodes (`<'a>` lifetime syntax restricted strictly to declaration/type positions).
3. **Semantic Analysis (`src/sema/`):** Target-driven struct layout engine (`layout.c`, computing interior/tail/recursive padding) and type/safe-mode checker (`typeck.c`).
4. **CFG MIR (`src/mir/`):** Lowering to basic blocks with field-level `ScMirPlace` disjointness, strict left-to-right call evaluation, two-phase borrows, path-sensitive null/tag assumptions, and deterministic drop insertion.
5. **Static Safety Engine (`src/check/`):**
   - `moveck.c`: Kildall fixed-point definite initialization and move/drop checking
   - `borrowck.c`: Rule-based forward **Polonius** NLL borrow checker + arena region containment
   - `flowck.c`: Path-sensitive `_Nullable` and tagged-union active-tag narrowing
   - `vrp.c`: Constant-interval & symbolic loop bounds-check eliminator
   - `threadck.c`: Structural `Send`/`Sync` and `[[sc::guarded_by]]` lock checking
6. **Dual Backends:**
   - **Backend A (`src/codegen/emit_c23.c`):** Optimizing C23 emitter (`restrict` on exclusive mutable borrows, never on `[[sc::cell]]`, VRP-elided indexing, deterministic drop glue, `-fwrapv`) + `verify-filc` differential testing.
   - **Backend B (`src/backend/`):** Native LIR uses cost-bounded inlining, loop optimization, SIMD lowering, and loop-weighted register allocation with CFG liveness. Direct x86-64 and AArch64 encoders feed the built-in ELF64, PE32+, and Mach-O 64 linkers. [M10 native optimization](M10-Native-Optimization)
7. **Tools (`src/tools/bindgen.c`):** `safec23 bindgen` draft FFI contract stub generator.

## Shared lowering decisions on `main`

- `src/sema/checks.c` defines the guarded byte-slice call sequence used by both backends. Each argument is evaluated once in source order. The index is checked before forming its pointer, and the remaining extent is checked before dispatch. The C emitter keeps temporary array storage alive through the call by putting evaluation and dispatch in one full expression.
- An analyzed subscript keeps its access kind when a bounds check is elided. For checked `argv`, this preserves the read-only string result.
- `src/sema/ctype.c` applies one conversion rule for nominal C types and machine types. This keeps a conditional with two `float` arms in binary32 and gives native lowering the type it needs to round integer operands in mixed expressions.
- Semantic checking resolves the field or element for each brace-initializer item. MIR, C emission, and native lowering consume that destination. The exit plan also supplies drop and flag decisions for scope exits and overwrites. Backend A releases owned heap storage, and native runs destructors.
- The region checker summarizes cross-file call effects. A caller applies reads, writes, and returned arena provenance against its call-entry state.

## Test plan

`tests/test_plan.c` selects the steps for `make safety-test`, `make test`, `make pre-tag`, and `make fuzz`. Build the workflow runner with `make safety-test`, then use `build/tests/filcc_workflows suite list safety` to print the safety steps. Cross-target workflows share launcher policy. Failed assertions identify each exit status, stdout, or stderr mismatch and print a shell-quoted replay command. The runner reports known Wine socket diagnostics separately from program stderr.

Run `make codegen-identity IDENTITY_BASELINE_REV=1e45e6c` to build a baseline in an isolated directory and compare it with the working compiler. The log records both commit IDs and marks working-tree changes. The baseline build accepts compiler wrappers through `FILCC`. For a saved compiler binary, use `IDENTITY_BASELINE`.
