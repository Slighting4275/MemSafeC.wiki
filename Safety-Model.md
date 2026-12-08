# Safety Model

MemSafeC defaults to **Safe Mode** across every translation unit, with Rust-style narrow `__unsafe { ... }` blocks as the sole escape hatch (ownership and borrow checking continue running on safe locals even inside `__unsafe`).

## Ownership & Deterministic Destruction
- `T *_Owned` transfers ownership on move; use-after-move (`SC0302`) and uninitialized reads (`SC0301`) are rejected at compile time.
- `_Take(place)` atomically moves an `_Owned` pointer out of a slot and replaces it with `nullptr`.
- `[[sc::drop(fn)]]` runs `fn(p)` then frees `p`; `[[sc::drop_ptr(fn)]]` consumes opaque handles directly with no `free(p)`.
- `defer` statements execute in LIFO order on every scope exit and `return`.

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
- Wrapping signed arithmetic (`-fwrapv`), div-by-zero / shift-width traps, and target-aware zero-padding `sc_bit_cast` (`SC0209`).
- `const` globals require `Sync` (`SC0702`); `[[sc::guarded_by(mtx)]]` requires `[[sc::requires_lock(mtx)]]` (`SC0703`).
