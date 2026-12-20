# Indexed interner storage (GD22)

GD22 checks indexed bucket and entry relationships, cyclic probing, rehash, entry replacement and publication through independently replayed Fil-C certificates. The checked history applies to represented transitions with explicit caller, storage preservation and lifetime premises.

The production interner theorem remains open. In particular, preprocessing token origins, intervening indirect writes and consumer lifetimes must be established before the occupied-bucket relationship applies to every production lookup. Primitive h retains five open obligations and has no universal production qualification. Full release qualification also requires physical target evidence and independent external assessment.

Run `make -j6 verify-interner-invariant` with Fil-C 0.687. The two GD22 certificates replayed independently, with 24 and 648 negative derivations refused. All nine local qualification gates passed on implementation `4afc1783831576950d2b76b64552ec6562dbd4ea`.

See the [GD22 qualification report](https://github.com/Slighting4275/MemSafeC/blob/main/docs/verification/gd22/report.md) and [independent replay instructions](https://github.com/Slighting4275/MemSafeC/blob/main/docs/verification/gd22/review.md).

[GD23 interner probe loop](Interner-Probe-Loop) builds on these results with an independent proof of the lookup loop under an explicit storage contract.
