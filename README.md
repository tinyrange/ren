# Ren

**Fast, self-contained systems programming language.**

> **Note on source code & this repository:** Ren does not use GitHub as its primary public source repository. This repository serves as Ren's public **issue tracker** and project landing page. Complete, auditable source releases (`ren-vX.Y.Z-src.tar.gz`), `SHA256SUMS.txt`, and multi-language bootstrap seeds are published directly on the website at **[ren.j5.nz/releases/](https://ren.j5.nz/releases/)** (and `./bootstrap.sh` reproduces both `seed/ren.llir` and the published native binary byte-for-byte). Source for every compiler, backend, platform, and standard library package is also published per-package as immutable SHA-256 content-addressed `.rpkg` archives via `ren pkg pull` at **[ren.j5.nz/pkg/](https://ren.j5.nz/pkg/)**, and any two versions can be audited with `ren pkg diff <pkg@v1> <pkg@v2>` (showing both computed semver/API verdicts and unified source diffs).

Ren is a statically typed, ahead-of-time compiled, self-hosting systems language built into a single binary with zero external linker or C toolchain dependencies.

- **Website, Docs & Playground:** [https://ren.j5.nz/](https://ren.j5.nz/)
- **Source Releases, Binaries & Bootstrap Seeds:** [https://ren.j5.nz/releases/](https://ren.j5.nz/releases/)
- **Building Offline from Source:** [https://ren.j5.nz/docs/building-from-source/](https://ren.j5.nz/docs/building-from-source/)
- **Benchmarks & Architecture:** [https://ren.j5.nz/docs/benchmarks/](https://ren.j5.nz/docs/benchmarks/)
- **Package Registry:** [https://ren.j5.nz/pkg/](https://ren.j5.nz/pkg/)
- **Interactive Tour:** [https://ren.j5.nz/tour/](https://ren.j5.nz/tour/)
- **Author:** [Joshua Scarsbrook](https://j5.nz)
- **License:** [Apache-2.0](LICENSE)

## Highlights

- **Single self-hosting binary:** Single-target `stage2` compiler core is under 768 KiB and self-hosts in under 25 ms; the full multi-target `ren` CLI (~2.9 MiB) bundles all 4 Tier-1 targets, embedded `@std`, in-process JIT, formatter, LSP, test runner, and package manager.
- **No external linker or C toolchain:** Built-in backends and image emitters for `linux/amd64`, `linux/arm64`, `darwin/arm64`, and `windows/amd64`.
- **Reproducible source releases:** Every release ships a self-contained source tarball (`ren-vX.Y.Z-src.tar.gz`) and textual LLIR bootstrap seed runnable from C89, Go, Python 3, Node.js, or Rust.
- **Explicit memory & typed errors:** Per-thread slab allocator (`@alloc`/`@free`), `Arena`, `defer`, deterministic `Drop`, statically checked `@noalloc`, experimental offline verifier (`ren exp verify`), and mandatory `T ! E` error handling (`fail`, `?`, `catch`).
- **Compiler-enforced API contracts:** `ren pkg bless` snapshots public signatures, layouts, and hashes to verify compatibility and compute semver bumps mechanically.

## Reporting Issues & Feedback

Use the [GitHub Issues](https://github.com/tinyrange/ren/issues) tab in this repository to report compiler bugs, language/stdlib feedback, documentation issues, or packaging problems.

## License

Copyright 2026 [Joshua Scarsbrook](https://j5.nz). Licensed under the [Apache License, Version 2.0](LICENSE).
