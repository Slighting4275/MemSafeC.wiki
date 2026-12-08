# Diagnostic Code Catalog (`SC0001`–`SC0999`)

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
