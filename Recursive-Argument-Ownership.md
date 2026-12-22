# Recursive argument ownership in bindgen

GD41 studies nested macro expansion at `src/front/pp.c:414`. The child writes through an output descriptor embedded in its parent's argument record. The descriptor can acquire a new backing allocation while its enclosing record must remain live.

The restricted derivation tracks each suspended activation, its distinct descriptor loan, current backing generation, token occurrence and spelling history. A matching return restores the appropriate authority and reconstructs the parent with the actual updated output. The proof covers arbitrary admitted finite chains of the documented unary macro forms under explicit host and service contracts.

For `M(J(u))(wid)` and `M(J(K))(wid)`, the accepted production argument reaches the first paste operands. Both examples produced `widz` in execution. The completed paste and later consumption are outside the proved endpoint.

The general production theorem remains open. In particular, preservation of generated spellings and all surviving references through shared services is still required. No original production premise was eliminated. Nine of twelve original obligations remain open.

The exact implementation passed 27 of 27 mandatory gates across three independent builds and a separate 7 of 7 safety campaign. Four physical target qualifications and independent external assessment remain outstanding.

See the [GD41 assessment](https://github.com/Slighting4275/MemSafeC/blob/main/docs/verification/gd41/report.md), [ownership derivation](https://github.com/Slighting4275/MemSafeC/blob/main/docs/verification/gd41/ownership.md), and [reproduction preflight](https://github.com/Slighting4275/MemSafeC/blob/main/docs/verification/gd41/preflight.md).
