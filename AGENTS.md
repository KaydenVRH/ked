# ked

A vim-like TUI editor in Rust (ratatui/crossterm). Its own repo since
2026-12-12, split out of KaydenVRH/Projects with its history; the prebuilt
binaries that were `ked-binaries/` there are `binaries/` here.

## Notifying, committing

The notes for every project in ~/programs — telling the user through kshell
when you are done or stuck, and when to commit and push — are in
`~/programs/AGENTS.md`. They apply here too.

## Build & release procedure

When work is done on ked, ALWAYS finish with:

1. `cargo test` — must be green
2. `cargo build --release` — the user's symlink `~/.local/bin/ked` points at
   `target/release/ked`, so the release build is what they actually run
3. Cross-compile release binaries into `binaries/` (the user wants these
   refreshed whenever ked is rebuilt):

```sh
cargo build --release
cargo zigbuild --release --target x86_64-unknown-linux-musl
cargo zigbuild --release --target aarch64-unknown-linux-musl
cp target/release/ked                              binaries/macos-arm64/ked
cp target/x86_64-unknown-linux-musl/release/ked    binaries/linux-x86_64/ked
cp target/aarch64-unknown-linux-musl/release/ked   binaries/linux-arm64/ked
chmod +x binaries/*/ked
```

- Linux cross-builds use zig + cargo-zigbuild (both installed via
  brew/cargo). musl targets → static binaries that run on any distro.
- If `binaries/README.md` needs changes, update it too.
