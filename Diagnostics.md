# Diagnostic Code Catalog (`SC0001`–`SC0999`)

## Reviewing memory safety suggestions

Starting in v20.0.0, interactive `build` and `verify-filc` commands can offer edits for supported safety errors. Use **Up** and **Down** to highlight a suggestion and **Enter** to apply it. MemSafeC checks the proposed edit against the whole build before offering it. Applying the edit saves the source, checks it again, and continues the same build.

Choose **Reject suggestions** or press **Escape** to end the build with the source intact. Edit the source by hand, then run a fresh build. Noninteractive commands and `--no-review` use printed diagnostics. Macro expansions and included files need manual edits. [Compiler diagnostic guide](https://github.com/Slighting4275/MemSafeC/blob/main/docs/DIAGNOSTICS.md#reviewing-memory-safety-suggestions)

## Diagnostic codes

| Range | Pass / Subsystem | Examples |
|---|---|---|
| `SC0001`–`SC0099` | CLI / Driver / Preprocessor | Unknown option (`SC0002`), unsupported target (`SC0007`), invalid or incompatible CPU feature option (`SC0012`), unsupported `-g` command or native target (`SC0013`), invalid or duplicate `--fp-reassociate` (`SC0014`), `#include` errors (`SC0025`) |
| `SC0100`–`SC0199` | Lexer & Parser | Unterminated literals, syntax errors |
| `SC0200`–`SC0299` | Type Checker & Safe-Mode Rules | Untagged union (`SC0201`), raw ptr arith (`SC0202`), unsafe libc (`SC0204`), `sc_bit_cast` (`SC0209`), `static_assert` (`SC0220`) |
| `SC0300`–`SC0399` | Move & Definite-Init (`moveck`) | Uninit read (`SC0301`), use-after-move (`SC0302`), partial move from tagged union (`SC0305`) |
| `SC0400`–`SC0499` | Polonius Borrow Checker & Lifetimes (`borrowck`, `regionck`, `typeck`) | Alias/mut conflict (`SC0401`), dangling local return (`SC0402`), lexical arena escape (`SC0403`), explicit lifetime mismatch on return (`SC0404`), store into longer-lived storage (`SC0405`), stale arena reference (`SC0406`), operation on an already freed arena (`SC0407`) |
| `SC0500`–`SC0599` | Flow Safety (`flowck`) | Unnarrowed `_Nullable` deref (`SC0501`), direct tag write (`SC0502`), `counted_by` mutation (`SC0503`), unnarrowed union variant (`SC0504`) |
| `SC0600`–`SC0699` | Spatial & Arithmetic Safety (`vrp`) | Static OOB index (`SC0601`), signed slice/array index (`SC0602`) |
| `SC0700`–`SC0799` | Concurrency (`threadck`) | Non-`Sync` `const` global (`SC0702`), unlocked `[[sc::guarded_by]]` access (`SC0703`) |
| `SC0800`–`SC0899` | Codegen & Native Linkers | Backend/encoder/linker errors (`SC0801`–`SC0803`) |

`SC0405`–`SC0407` were added in v12.0.0. [M12 lifetime rules](M12-Lifetime-and-Escape-Hardening)

`SC0014` was added in v13.0.0. Use `--fp-reassociate` once, without a value, with `build --backend=native`. [M13 FP SIMD and CLI options](M13-Floating-Point-SIMD)

| Diagnostic in v20.0.0 | How to address it |
|---|---|
| `SC0008` unchecked object linking | Build the checked source modules together. |
| `SC0015` retained bounds checks outside a native build | Use `--retain-bounds-checks` with `build --backend=native`. [Native reference builds](Safety-Model#verification) |
| `SC0029` malformed preprocessing input | Check macro parameters and argument counts, token pastes, and conditional expressions. |
| `SC0124` invalid switch or case label | Use an integer constant case value that is unique after conversion. Mark intentional fallthrough from a nonempty case with `[[fallthrough]];`. |
| `SC0219` invalid alignment operand | Use a complete object type in `alignof(type)` or `_Alignof(type)`. Expression operands report `SC0110`. |
| `SC0221` jump crosses owned initialization | Move the label so both paths pass through the declaration, or put the owner in a scope the jump leaves. |
| `SC0225` unproved buffer extent or built-in contract | Call the built-in directly with a proven byte extent or NUL-terminated string, as required by the operation. |
| `SC0226` foreign call or function address | Supply a checked function definition as part of the build. |
| `SC0233` incomplete record | Complete the record before using its layout, or use a borrowed pointer to the opaque type. |
| `SC0241` retired `__unsafe` syntax | Use a checked slice, arena, or other verified operation as appropriate. |
| `SC0242` duplicate `_Generic` association | Keep one entry for each compatible type and at most one `default`. |
| `SC0243` no matching `_Generic` association | Add a compatible type or a `default` arm. |
| `SC0244` invalid `_Generic` association type | Use a complete object type. A pointer to an incomplete type is allowed. |
