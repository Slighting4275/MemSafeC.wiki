# Safety Model

Memory safety for every accepted program is a release requirement. MemSafeC must prove memory access safe at compile time, check it before access at runtime, or reject the program. The rule covers both backends and library and FFI boundaries. This page describes the checked-source policy in v20.0.0.

## Checked source and foreign boundaries

MemSafeC rejects `__unsafe` blocks, declarations, and macro expansions (`SC0241`) and disables `--link-obj` (`SC0008`). Pass the checked source modules together when you build. FFI annotations document an interface. The checker rejects calls to foreign functions and attempts to take their addresses (`SC0226`). [Migrating to v20.0.0](Migrating-to-v20)

Use lexical arenas for checked allocation. Byte I/O and memory built-ins require proven extents. For byte-slice arguments written as `&view[i]`, both backends also check the starting index and remaining byte count before `sc_memcpy`, `sc_memset`, `sc_memcmp`, `sc_write_stdout`, and `sc_read_fd`. `sc_pack` uses this checked path for its output. [Diagnostics and verified edits](Diagnostics)

## Ownership & Deterministic Destruction
- `T *_Owned` transfers ownership on move; use-after-move (`SC0302`) and uninitialized reads (`SC0301`) are rejected at compile time.
- `_Take(place)` moves a nullable `_Owned` pointer out of its slot and replaces it with `nullptr`.
- `[[sc::drop(fn)]]` runs `fn(p)` then frees `p`; `[[sc::drop_ptr(fn)]]` consumes opaque handles directly with no `free(p)`.
- `defer` statements execute in LIFO order on every scope exit and `return`.
- A `goto` that crosses an owned declaration in a scope that survives the jump is rejected (`SC0221`). A jump out of an owned scope runs its cleanup.

## Polonius Borrow Checking & Lexical Arenas
- `const T *` = shared immutable borrow; `T *` = exclusive mutable borrow (emits `restrict` unless interior-mutable).
- Forward Polonius NLL tracks abstract loan sets with field-level path splitting (`&pt.x` disjoint from `&pt.y`), implicit reborrowing, two-phase borrows, and dangling-return rejection (`SC0401`, `SC0402`).
- `arena A { ... }` and `arena_alloc(A, T)` provide bulk cleanup at scope exit with compile-time escape rejection (`SC0403`).
- `[[sc::cell]]` marks interior-mutable structs (transitively blocking `restrict`/`noalias` emission and marking the type non-`Sync`).

M12 tracks the backing storage of slices, pointer aliases, and nested fields across calls. Resetting or freeing an arena invalidates references to its current allocations. [M12 rules and arena example](M12-Lifetime-and-Escape-Hardening)

## Spatial, Null, Sum-Type, Arithmetic & Concurrency Safety
- First-class slices (`T[_Slice]`, `const T[_Slice]`, `s[lo..hi]`) + symmetric `[[sc::counted_by]]`/`[[sc::sized_by]]` field locks (`SC0503`).
- VRP eliminates runtime bounds traps on proven-safe constant and symbolic loop indices (`0 <= i < s.len`).
- Non-null pointers by default; `_Nullable` requires narrowing (`SC0501`).
- C-ABI tagged unions (`[[sc::tagged_by]]` + `[[sc::when]]`) require tag narrowing (`SC0504`) and atomic whole-value variant updates (`SC0502`, `SC0305`).
- Signed arithmetic wraps by default. Checked arithmetic traps cover division by zero and invalid shift widths. `sc_bit_cast` supports equal-size scalar types for which every bit pattern is valid. Aggregate bit casts and static initializers that use bit casts are rejected (`SC0209`).
- `const` globals require `Sync` (`SC0702`); `[[sc::guarded_by(mtx)]]` requires `[[sc::requires_lock(mtx)]]` (`SC0703`).

## ISO C23 coverage

Both backends support `alignof(type)` and `_Alignof(type)` in static assertions, bitfield widths, and static integer initializers. Fixed arrays accept checked integer constant bounds such as `2 * alignof(uint64_t)`. The resolved length determines layout and bounds checks.

`_Generic` selects by type at compile time. Only the selected expression has runtime effects. In a `case` label, it must be an integer constant expression. Switches reject duplicate values after conversion to the promoted controlling type. Tagged-union narrowing comes from a matching label, and a nonempty case needs `[[fallthrough]];` to continue to the next label.

`struct Tag;` and `union Tag;` declare incomplete record types. A file-scope struct can be completed later. A block-scope declaration introduces its own opaque tag. Borrowed pointers may name an incomplete type. Member access, `sizeof`, arrays of that type, and arena allocation require a complete definition.

Function-like macros support variadic arguments, `__VA_OPT__`, `#` stringification, and `##` token pasting. Macro calls can supply expressions to `#if` and `#elif` and header names to `#include`. The expanded tokens go through the same safety checks as the rest of the source.

```c
#define ENTRY_CASE(n) _Generic((n), int: (n), default: 0)

struct Entry;
static int entry_id(const struct Entry *entry);

struct Entry { int id; };
static int entry_id(const struct Entry *entry) { return entry->id; }

int main(void) {
    struct Entry entry = { 7 };
    switch (entry_id(&entry)) {
        case ENTRY_CASE(7): return 0;
        default: return 1;
    }
}
```

Save this as `entry.sc` and run `safec23 build --backend=filcc entry.sc -o entry` or use `--backend=native`. The program exits with status zero. [Dialect coverage](https://github.com/Slighting4275/MemSafeC/blob/main/docs/SPEC.md#q2--dialect-surface--safec23h) · [Preprocessor rules](https://github.com/Slighting4275/MemSafeC/blob/main/docs/SPEC.md#q3--preprocessor--system-headers)

## Verification

GitHub Actions runs `make safety-validation` on Linux for pull requests and pushes to `main`. The workflow saves the source manifest, environment, and gate results as Markdown and JSON. Tag packaging depends on the Linux gate and both macOS smoke jobs. [Linux safety workflow](https://github.com/Slighting4275/MemSafeC/actions/workflows/safety.yml)

`make safety-test` covers rejected programs, retained bounds traps, the `sc_pack` round trip, and focused generated cases. The Fil-C-only plan adds reference interpreters, bounded models, and proof certificate checks. The legacy `make test` matrix retains historical external-compiler comparisons. [Safety verification and measured results](Safety-Verification)

`make fuzz-runtime` defaults to 132 generated slice, arena, and ownership cases on Fil-C and optimized native. The control-flow suite adds tagged-union dispatch and fallthrough, arena resets on one branch, conditional moves and drops, and loops that shorten a slice after a guard. Each control-flow case has to match the expected output, bounds trap, or compiler diagnostic in Fil-C, optimized native, and native with retained bounds checks.

To build a native reference executable from the example above, run the following command. It uses scalar loop lowering and keeps per-access bounds checks even where range analysis proves an access safe. The usual ownership and borrowing checks still apply. [Safety verification rules](https://github.com/Slighting4275/MemSafeC/blob/main/docs/SPEC.md#hard-engineering-rules)

```sh
safec23 build --backend=native --retain-bounds-checks entry.sc -o entry-reference
```

A mismatch saves the source files, results, and replay command in `build/runtime-fuzz.*`. Replay a control-flow case from the source checkout by passing its seed and case number.

```sh
make fuzz-runtime SC_RUNTIME_FUZZ_SUITE=control-flow SC_RUNTIME_FUZZ_SEED=42 SC_RUNTIME_FUZZ_COUNT=1 SC_RUNTIME_FUZZ_START=17
```

### Arena lifetime fuzzing

The lifetime suite models the arena generation that backs each borrow. It generates two-file programs that carry a slice across a call by return or by conditional out-parameter write, including through a nested field. A helper can install a borrow before reset and leave it untouched on a later branch. That stale case must report `SC0406` before execution. Its paired case refreshes the borrow on every reset path and must produce the predicted output on Fil-C, optimized native, and native with retained bounds checks. [Safety verification rules](https://github.com/Slighting4275/MemSafeC/blob/main/docs/SPEC.md#hard-engineering-rules)

`make safety-test` runs 16 pairs. To replay both members of an out-parameter pair, use seed 42, start at case 18, and run two cases.

```sh
make fuzz-runtime SC_RUNTIME_FUZZ_SUITE=lifetime SC_RUNTIME_FUZZ_SEED=42 SC_RUNTIME_FUZZ_COUNT=2 SC_RUNTIME_FUZZ_START=18
```
