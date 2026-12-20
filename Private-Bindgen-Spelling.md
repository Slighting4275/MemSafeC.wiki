# Private bindgen spelling and consumption (MSC-024 GD28)

GD28 preserves full preprocessing spelling offsets and lengths beyond 32 bits and changes bindgen pointer type emission to handle long pointer chains without recursive stack exhaustion.

The verifier establishes a local Class 5 result for the byte loop that copies and escapes stringified token text. It checks all 256 byte values under its stated storage and lifetime conditions. The wide regression exercises a token length of 4,294,967,296 bytes. A separate regression compares the full output for a declaration with 500,000 pointer stars.

The complete private bindgen route remains open. In particular, recursive child expansion still needs a proof that its output and parent storage remain valid across success and partial failure. General parsing, last use and teardown also remain open. Universal shared interner sites and primitive h remain unqualified.

All nine local release gates passed. The release decision remains incomplete because four same-source physical qualifications and an independent external assessment are outstanding. The standalone test reported zero failures and four unsupported groups.

See the [GD28 qualification report](https://github.com/Slighting4275/MemSafeC/blob/main/docs/verification/gd28/report.md), [proof rules](https://github.com/Slighting4275/MemSafeC/blob/main/docs/verification/gd28/rules.md), and [replay instructions](https://github.com/Slighting4275/MemSafeC/blob/main/docs/verification/gd28/review.md). Run `make -j6 verify-gd28` for the focused checks. The separate `make verify-gd28-wide` requires more than four GiB of source storage.
