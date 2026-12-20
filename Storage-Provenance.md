# Typed storage and allocation provenance (GD21)

GD21 adds checked rules for selected typed storage projections, allocation generations and writes. The frontend guards overflow in interner bucket growth, parser tag counting, declaration-vector growth and translation-unit merging.

The tag-insertion replay checks the temporary gap between incrementing the counter and publishing the new node. It also checks the reverse suffix used to put the tags in declaration order. These checks require live source objects and preservation by intervening operations. The next open interner proof must connect each occupied bucket to an initialized entry in the current allocation and a readable string.

Run the local checks with Fil-C 0.687 at `/opt/fil/bin/filcc`.

```sh
make -j6 verify-filc-policy verify-gd21
```

All nine local qualification gates passed on implementation `44c3dd58241ab9d9ea83fb785510f5b261b845b7`. The 315-byte certificate passed independent conditional replay. All five production obligations for primitive h remain open. Full physical qualification and independent external assessment are pending.

[GD21 qualification report](https://github.com/Slighting4275/MemSafeC/blob/main/docs/verification/gd21/report.md)
