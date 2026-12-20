# Private bindgen lexer and storage (MSC-024 GD26)

GD26 follows the private bindgen interner through all six initializer orders and root lexing under documented source and host assumptions. It checks token-vector replacement, both dynamic T2 entry paths and lexical failure cleanup. Production growth guards cover raw tokens, preprocessing tokens and file records. The parser now counts repeated long specifiers with size_t.

Run `make -j6 verify-bindgen-route` with the pinned Fil-C 0.687 toolchain. The checker reports open obligations for recursive expansion, intervening writes and final symbol use. Both Class 5 components retain their original contracts.

All nine local qualification gates passed for the GD26 implementation. Physical target qualification and independent external assessment remain pending.

[Qualification report](https://github.com/Slighting4275/MemSafeC/blob/main/docs/verification/gd26/report.md) · [Replay instructions](https://github.com/Slighting4275/MemSafeC/blob/main/docs/verification/gd26/review.md)
