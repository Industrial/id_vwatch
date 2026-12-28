# Agent instructions

id_vwatch is one small tool in its own repository: a crate (`id_vwatch`, binary
`vwatch`) and a flake (package, overlay, checks). It is part of a set of `id_v*`
tools kept on each other's latest releases by
[equilibrium](https://github.com/Industrial/equilibrium). It was extracted from
nixos-dotfiles `rust/tools/vwatch`, which consumes the tagged release.

## Layout

| Path | What |
|------|------|
| `src/*.vlt` | The Voltaic source, compiled by `build.rs` into `OUT_DIR` |
| `src/lib.rs`, `src/main.rs` | `include!`s of the generated Rust, and the entry point |
| `nix/package.nix` | The package, from `Cargo.lock` alone (no generated Cargo.nix) |
| `devenv.nix` | The development environment; `flake.nix` never imports it |

## Commands

Run everything through devenv; nothing else is assumed on PATH.

```sh
devenv shell -- check       # fmt, clippy -D warnings, tests, cargo package
devenv shell -- check-nix   # alejandra, nix flake check
devenv shell -- coverage    # cargo llvm-cov, then id_vcov report (not a gate yet)
devenv test                 # check and check-nix: the CI gate
```

## Rules

- The binary name (`vwatch`) never changes: hosts, units and scripts call it.
- Source is Voltaic (`.vlt`) on id_effect. Hand-written Rust only in `rust` blocks
  where a system call needs it. No hand-rolled loops, timers or retries around
  effects.
- Voltaic and id_effect are pinned exactly (`=x.y.z`).
- `Cargo.lock` is committed and is what Nix builds from. Never hand-edit it.
- Commits are conventional (`feat:`, `fix:`, `chore:` …): equilibrium picks the
  next release version from them.

## Releases

A tag `vX.Y.Z` is a release. `publish.yml` checks the tag against Cargo.toml's
version, creates the GitHub Release, attaches the binary, .crate, SBOM and build
provenance, and publishes to crates.io. Tags are not signed. Flake consumers pin
the tag (`github:Industrial/id_vwatch/vX.Y.Z`), and equilibrium moves that pin.
