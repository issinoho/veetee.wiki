# Releases

Releases are published on the [GitHub releases page](https://github.com/issinoho/veetee/releases).

## Versions

Until 1.0 the minor version follows the newest milestone reached: **0.3.0** is milestone M3
(VT420), **0.4.0** is M4 (VT510/VT520/VT525), **0.6.0** is M6 (keyboard and DEC applications, with
the first M7 fonts and the first Windows build), **0.7.0** is M7 (Set-Up, sound, smooth scroll and
the CRT look), **0.7.1** completes M7 (VT500 menu Set-Up, Display Controls and the remaining
fonts), **0.8.0** is the first release of M8 (saved connections, logs, history search, copy and
paste translation), and 1.0.0 is the finished M8. 0.5 is left for
M5's remaining connections. Patch releases (0.6.1, …) fix bugs between milestones. Changes are
listed in [CHANGELOG.md](https://github.com/issinoho/veetee/blob/main/CHANGELOG.md).

## Downloads

| File | Contents |
|------|----------|
| `veetee_VERSION-1_amd64.deb` | Debian/Ubuntu package: `/usr/bin/veetee`, `/usr/bin/vt-headless`, desktop entry, documentation |
| `veetee-VERSION-x86_64-linux.tar.gz` | `bin/veetee`, `bin/vt-headless`, desktop entry, licences, README, CHANGELOG |
| `veetee-VERSION-x86_64-windows.zip` | `bin\veetee.exe`, `bin\vt-headless.exe`, the GTK 4 and libadwaita runtime, licences, README |
| `SHA256SUMS` | Checksums of the files above |

```sh
sha256sum -c SHA256SUMS --ignore-missing
sudo apt install ./veetee_0.8.0-1_amd64.deb
```

The Linux binaries are built on Ubuntu 24.04 and need GTK 4.12+ and libadwaita 1.5+ at run time.
The Windows zip is built with MSYS2 (UCRT64) and runs on Windows 10 1809 or later; see [[Windows]].

## Making a release

1. Update `version` in the workspace `Cargo.toml` and the workspace dependency versions.
2. Move the *Unreleased* notes in `CHANGELOG.md` under a heading for the new version.
3. Commit, then tag and push: `git tag -a v0.8.0 -m "veetee 0.8.0" && git push origin v0.8.0`.
4. The **Release** workflow runs three jobs:
   - **linux** checks that the tag matches the crate version, runs the tests and builds the
     tarball and `.deb` with `cargo xtask dist`;
   - **windows** builds with MSYS2 and bundles the zip with `packaging/windows/bundle.sh`;
   - **publish**, once both succeed, writes `SHA256SUMS` and publishes the GitHub release with the
     changelog section as its notes.

`cargo xtask dist` builds the Linux files locally under `target/dist/` (the `.deb` needs
`cargo install cargo-deb`); `packaging/windows/bundle.sh` does the same for Windows in an MSYS2
shell.
