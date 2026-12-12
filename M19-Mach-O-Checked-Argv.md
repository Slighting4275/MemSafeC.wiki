# M19 Mach-O checked argv

MemSafeC v19.0.0 adds checked command-line arguments and native file and arena I/O on `aarch64-macos` and `x86_64-macos`. The four shipping tools, `sc_inspect`, `sc_wav`, `sc_img`, and `sc_pack`, use the same Safe C23 sources on both architectures. The built-in and intrinsic freeze continued through this release. [v19.0.0 release notes](https://github.com/Slighting4275/MemSafeC/blob/v19.0.0/docs/RELEASE-v19.0.0.md)

## Building for macOS

From a Linux host with Fil-C and MemSafeC built, use the target triple for the Mac that will run the program. A native build emits an ad-hoc signed Mach-O executable. Add `-g` for a matching DWARF 5 dSYM.

```sh
./build/safec23 build --backend=native --target=aarch64-macos -g -o build/app_arm64 program.sc
./build/safec23 build --backend=native --target=x86_64-macos -g -o build/app_intel program.sc
```

## Verification

The tagged release passed live checks on both Mac architectures. The workflow verifies signatures and debug information and checks valid arguments, bounds traps, file operations, and byte-for-byte CLI output. The checked-build changes on `main` passed the same live smoke matrix. [v19.0.0 smoke run](https://github.com/Slighting4275/MemSafeC/actions/runs/48919087247) · [Checked-build smoke run](https://github.com/Slighting4275/MemSafeC/actions/runs/48950942087)

## Source archive

`make dist DIST_REV=v19.0.0` builds the source archive and its SHA-256 checksum from the tag. Both release hosts provide the canonical archive and checksum. [GitHub release](https://github.com/Slighting4275/MemSafeC/releases/tag/v19.0.0) · [GitLab release](https://gitlab.com/Slighting4275/MemSafeC/-/releases/v19.0.0)
