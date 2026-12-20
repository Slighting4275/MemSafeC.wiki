# Frontend scope entry (GD20)

The compiler allocates a new scope record for the function root, block, for and switch entry sites. A successful entry links the child to its parent, increments depth and emits no observable event. GD20 checks preservation for represented allocation histories whose writes respect the storage boundaries. Universal qualification still requires deriving those boundaries for every production caller and indirect write.

The MIR lowerer checks function-table allocation before it publishes the table and count. The focused fault regression checks that a failed allocation cannot publish a nonempty table.

Run the focused replay with Fil-C 0.687 at `/opt/fil/bin/filcc`.

```sh
make -j6 verify-filc-policy verify-universal-scope-entry
```

The replay checks the conditional certificate. All nine local gates passed on implementation `2539d762ceffa9d5cb52bd2f4a0aeae6199db79d`. Same-source physical qualification and independent external assessment remain open.

[GD20 qualification report](https://github.com/Slighting4275/MemSafeC/blob/main/docs/verification/gd20/report.md)

GD21 extends these checks with typed storage and tag publication. [Typed storage and allocation provenance](Storage-Provenance)
