# Interner probe loop (GD23)

GD23 establishes a machine-checked theorem for the production probe loop in `sc_intern_n`. Given live, initialized bucket and entry storage with the specified identifier relationships and a vacancy, the loop returns the first matching ID or stops at the first empty bucket in probe order. Independent replay checks both bucket reads, entry selection, short-circuit comparisons, wraparound, termination and preservation of shared storage.

The interner stores and returns the full `size_t` key length. Selected preprocessing checks cover token spelling and storage provenance under explicit conditions. Both incoming paths still need caller proofs, and primitive h retains five open obligations.

Run `make -j6 verify-production-component` with Fil-C 0.687. All nine local qualification gates passed on `39ac11d671011a3d0a390456f02efd99018a68cf`. Four matching physical target records and independent external assessment remain outstanding.

[Qualification report](https://github.com/Slighting4275/MemSafeC/blob/main/docs/verification/gd23/report.md) · [Independent replay](https://github.com/Slighting4275/MemSafeC/blob/main/docs/verification/gd23/review.md)
