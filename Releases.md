# Releases

Releases are published on the [GitHub releases page](https://github.com/issinoho/veetee/releases).

## Versions

Until 1.0 the minor version follows the milestones: **0.3.0** is milestone M3 (VT420), 0.4.0 will
be M4 (VT510/VT520/VT525), and 1.0.0 is the finished M8. Patch releases (0.3.1, …) fix bugs
between milestones. Changes are listed in
[CHANGELOG.md](https://github.com/issinoho/veetee/blob/main/CHANGELOG.md).

## Downloads

| File | Contents |
|------|----------|
| `veetee_VERSION-1_amd64.deb` | Debian/Ubuntu package: `/usr/bin/veetee`, `/usr/bin/vt-headless`, desktop entry, documentation |
| `veetee-VERSION-x86_64-linux.tar.gz` | `bin/veetee`, `bin/vt-headless`, desktop entry, licences, README, CHANGELOG |
| `SHA256SUMS` | Checksums of the files above |

```sh
sha256sum -c SHA256SUMS --ignore-missing
sudo apt install ./veetee_0.3.0-1_amd64.deb
```

The binaries are built on Ubuntu 24.04 and need GTK 4.12+ and libadwaita 1.5+ at run time.

## Making a release

1. Update `version` in the workspace `Cargo.toml` and the workspace dependency versions.
2. Move the *Unreleased* notes in `CHANGELOG.md` under a heading for the new version.
3. Commit, then tag and push: `git tag -a v0.3.0 -m "veetee 0.3.0" && git push origin v0.3.0`.
4. The **Release** workflow checks that the tag matches the crate version, runs the tests, builds
   the tarball and `.deb` with `cargo xtask dist`, and publishes the GitHub release with the
   changelog section as its notes.

`cargo xtask dist` builds the same files locally under `target/dist/` (the `.deb` needs
`cargo install cargo-deb`).
