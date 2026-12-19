# Ren

**Fast, self-contained systems programming language.**

Ren is a statically typed, ahead-of-time compiled, self-hosting systems language built into a single binary with zero external linker or C toolchain dependencies.

- **Website, Docs & Playground:** [https://ren.j5.nz/](https://ren.j5.nz/)
- **Releases, Source Tarballs & Bootstrap Seeds:** [https://ren.j5.nz/releases/](https://ren.j5.nz/releases/)
- **Package Registry:** [https://ren.j5.nz/pkg/](https://ren.j5.nz/pkg/)
- **Interactive Tour:** [https://ren.j5.nz/tour/](https://ren.j5.nz/tour/)
- **Benchmarks & Architecture:** [https://ren.j5.nz/docs/benchmarks/](https://ren.j5.nz/docs/benchmarks/)
- **Author:** [Joshua Scarsbrook](https://j5.nz)
- **License:** [Apache-2.0](LICENSE)

## Highlights

- **Single self-hosting binary:** Self-hosts in under 25 ms with a compiler under 768 KiB.
- **No external linker or C toolchain:** Built-in backends and image emitters for `linux/amd64`, `linux/arm64`, `darwin/arm64`, and `windows/amd64`.
- **Reproducible bootstrapping:** Every release ships complete source tarballs (`ren-vX.Y.Z-src.tar.gz`), `SHA256SUMS.txt`, and a textual LLIR bootstrap seed runnable from C89, Go, Python 3, Node.js, or Rust.
- **Explicit memory & typed errors:** Per-thread slab allocator (`@alloc`/`@free`), `Arena`, `defer`, deterministic `Drop`, statically checked `@noalloc`, and mandatory `T ! E` error handling (`fail`, `?`, `catch`).
- **Compiler-enforced API contracts:** `ren pkg bless` snapshots public signatures, layouts, and hashes to verify compatibility and compute semver bumps mechanically.

## Reporting Issues & Feedback

Use the [GitHub Issues](https://github.com/tinyrange/ren/issues) tab in this repository to report bugs, language/stdlib feedback, documentation issues, or packaging problems.

## License

Copyright 2026 [Joshua Scarsbrook](https://j5.nz). Licensed under the [Apache License, Version 2.0](LICENSE).
