# Migrating to MemSafeC v20.0.0

MemSafeC v20.0.0 requires checked source. Move code out of `__unsafe` blocks and port helpers previously supplied through `--link-obj` to Safe C23. Pass the caller and helper source files to the same compiler command. Use a lexical arena for temporary storage. [Checked source and foreign boundaries](Safety-Model#checked-source-and-foreign-boundaries)

The runnable example allocates a scratch record inside an arena, passes a read-only borrow to a checked helper in another source file, and prints the integer result after the arena closes. A compiler rebuilt from the published archive ran the example with Fil-C and native x86-64 Linux. Both builds printed `42` and exited successfully. [Example files and build commands on GitHub](https://github.com/Slighting4275/MemSafeC/blob/main/docs/MIGRATE-v20.0.0.md) · [Example files and build commands on GitLab](https://gitlab.com/Slighting4275/MemSafeC/-/blob/main/docs/MIGRATE-v20.0.0.md)

Both release pages provide the same source archive and SHA-256 checksum file. [GitHub release](https://github.com/Slighting4275/MemSafeC/releases/tag/v20.0.0) · [GitLab release](https://gitlab.com/Slighting4275/MemSafeC/-/releases/v20.0.0)
