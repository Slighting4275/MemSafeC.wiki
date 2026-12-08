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
