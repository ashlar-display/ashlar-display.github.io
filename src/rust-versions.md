# Supported Rust versions

Every crate in the stack builds on Rust 1.85 or newer (`rust-version` in each
`Cargo.toml`), and CI checks every crate on that version. 1.85 is the first release with
edition 2024, and the floor stays there for as long as it can: HAL and `no_std` users often
build with distro or vendor toolchains that trail stable.

When the minimum version is raised:

- **There is a reason**: a stable language or library feature the code needs, or a
  dependency that needs a newer Rust. A new stable release on its own is not one.
- **The new minimum is a Rust release at least six months old.**
- **It ships in a minor release** (the next `0.y` before 1.0), never in a patch release.
- **Every crate raises together**, so a project using several crates has one toolchain
  floor.
- **The changelog says so**, naming the old and new minimum and the reason.

A raise does not break your build on an older toolchain. Cargo's MSRV-aware resolver
(the default with edition 2024, or `resolver = "3"`) picks the newest release of each
crate that supports your package's `rust-version`, or your toolchain's version when
`rust-version` is not set.
