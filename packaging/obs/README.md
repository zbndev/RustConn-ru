> Upstream packaging reference only. RustConn-ru does not publish to OBS.
> Its downloadable RPM and DEB files are built by the manual GitHub release
> workflow; see [the fork release procedure](../../docs/CI_BUILD_FLOW.md).

# RustConn OBS Packaging

Build files for the [Open Build Service](https://build.opensuse.org/package/show/home:totoshko88:rustconn/rustconn).

## Supported Distributions

| Distribution | Version | Rust Source |
|-------------|---------|-------------|
| openSUSE Tumbleweed | Rolling | System (devel:languages:rust) |
| openSUSE Slowroll | Rolling | Bundled toolchain |
| openSUSE Leap | 16.0 | devel:languages:rust |
| Fedora | 44 | Bundled toolchain |
| Fedora | 43 | Bundled toolchain |
| Debian | 13 (Trixie) | Bundled toolchain |
| Ubuntu | 26.04 LTS | Bundled toolchain |
| Ubuntu | 24.04 LTS | Bundled toolchain |

Every repository builds for x86_64 only (`_meta`).

This table used to carry GTK4 and libadwaita version columns per distro. They are
gone on purpose. Nothing read them, they needed an edit every time any of these
eight distros moved, and they were wrong: they claimed GTK 4.18 for Fedora 43/44,
Tumbleweed and Ubuntu 26.04, all of which carried 4.20 or 4.22 then — Ubuntu 26.04 was
measured at GTK 4.22.4 with libadwaita 1.9.1 on 2026-09-03. A version number
written down here is a number nobody re-checks, so the build no longer depends on
one: `rustconn.spec` and `debian.rules` ask `pkg-config` at build time.

**MSRV:** 1.95 (Minimum Supported Rust Version)

### Rust Toolchain Strategy

- **openSUSE Tumbleweed and Leap 16.0:** System Rust from `devel:languages:rust` repository (1.95+)
- **openSUSE Slowroll:** Bundled standalone toolchain. The `devel:languages:rust`
  repository it shares with Tumbleweed builds Rust against Factory's glibc, which
  Slowroll, a delayed Factory snapshot, lags behind, so that Rust cannot be installed
  there whenever Factory bumps a glibc symbol version (see the comment above
  `bundled_rust` in `rustconn.spec`)
- **Fedora:** Bundled standalone toolchain (`rust-toolchain.tar.zst`) — system Rust may lag behind MSRV
- **Debian/Ubuntu:** Bundled standalone toolchain — system Rust is too old

The upstream OBS publisher bundles the Rust version pinned in
`rust-toolchain.toml`. Local builds that use the bundled toolchain must supply
that archive themselves; this fork has no OBS publishing script or workflow.

### Feature Flags

`rustconn.spec` and `debian.rules` both pick the version features at build time
with `pkg-config --atleast-version`, highest match first. There is no distro table
to keep in step, and a distro that moves up gets the newer features on its next
rebuild without a commit here.

| Flag | Enabled when |
|------|--------------|
| `adw-1-10` / `adw-1-8` / `adw-1-7` / `adw-1-6` | `libadwaita-1` ≥ 1.10 / 1.8 / 1.7 / 1.6 |
| `gtk-4-24` / `gtk-4-22` / `gtk-4-20` / `gtk-4-18` | `gtk4` ≥ 4.24 / 4.22 / 4.20 / 4.18 |
| `vte-0-84` / `vte-0-78` | `vte-2.91-gtk4` ≥ 0.84 / 0.78 |
| `web-embedded` | `webkitgtk-6.0` present |
| (none of the above) | the workspace floor: GTK 4.14, libadwaita 1.5, VTE 0.76 |

Two traps this arrangement exists to avoid; the second one had already shipped:

- **`--atleast-version`, never a glob over `--modversion`.** A `case` pattern of
  `1.8*|1.9*` does not match libadwaita `1.10`, so the first distro to ship 1.10
  would have dropped silently to the 1.5 baseline.
- **In `debian.rules`, nothing but backslash-continued lines may follow the
  comment block in `override_dh_auto_build`.** A comment inside the continuation
  chain ends it, and make gives each chain its own shell, so variables assigned
  before the comment are empty by the time `cargo` runs. That is what happened
  before 0.21.5: every OBS Debian and Ubuntu package was built with no `adw-1-*`
  feature and no `web-embedded`, because one comment sat in the middle of the
  recipe. Only VTE survived, having been detected after the last comment.

To see what a build actually chose, look for the `=== gtk4 … | libadwaita … ===`
line in the OBS build log. `debian.rules` prints each detected version next to the
flag it selected, `rustconn.spec` the three versions followed by the whole
`--features` list. That line is the check that would have caught both traps.

## File Structure

| File | Purpose |
|------|---------|
| `_meta` | OBS project metadata (repositories, architectures) |
| `_service` | Source download service (git tag checkout) |
| `_multibuild` | Defines `standard` and `appimage` flavors. Upstream does not upload this file, so its OBS package builds without flavors |
| `rustconn.spec` | RPM spec for openSUSE / Fedora |
| `rustconn.changes` | RPM changelog (OBS format) |
| `rustconn.dsc` | Debian source control, `3.0 (quilt)` form — **not the file OBS builds from**, see below |
| `debian.dsc` | Debian source control, `1.0` form — **this is the live one** |
| `debian.changelog` | Debian changelog |
| `debian.control` | Debian build/runtime dependencies |
| `debian.copyright` | Debian copyright file |
| `debian.rules` | Debian build rules |
| `AppImageBuilder.yml` | Legacy appimage-builder recipe. No OBS target builds it; the fork's downloadable AppImage is built separately with linuxdeploy |
| `rustconn.rpmlint.toml` | Local rpmlint filters for `rustconn.spec`; not uploaded to OBS |

### Which `.dsc` is live

Upstream OBS builds **`debian.dsc`**. Its publisher rewrites that file's `Version:`, `DEBTRANSFORM-TAR:` and `Files:` fields when preparing the source package. `rustconn.dsc` is a reference kept for version synchronization, not uploaded or built there. Keep their `Build-Depends` identical to each other and to `debian.control`; OBS resolves dependencies from `debian.dsc`, then `dpkg-checkbuilddeps` checks the resulting environment against `debian.control`.

## Build Dependencies

The lists below repeat `BuildRequires` in `rustconn.spec` and `Build-Depends` in
`debian.control`; those two files are the authority.

### RPM (openSUSE)

```
cargo >= 1.95, rust >= 1.95, cargo-packaging    # not on Slowroll (bundled toolchain)
pkgconfig(gtk4) >= 4.14, pkgconfig(vte-2.91-gtk4) >= 0.76, pkgconfig(libadwaita-1) >= 1.5
pkgconfig(webkitgtk-6.0), pkgconfig(javascriptcoregtk-6.0)    # not on Leap 16.0, which has no WebKitGTK 6.0
pkgconfig(dbus-1), pkgconfig(openssl), alsa-devel
desktop-file-utils, zstd, gcc, make, gettext-tools
```

### RPM (Fedora)

```
pkgconfig(gtk4) >= 4.14, pkgconfig(vte-2.91-gtk4) >= 0.76, pkgconfig(libadwaita-1) >= 1.5
pkgconfig(webkitgtk-6.0), pkgconfig(javascriptcoregtk-6.0)
pkgconfig(dbus-1), pkgconfig(openssl), alsa-lib-devel
desktop-file-utils, zstd, gcc, make, gettext-devel
# Rust provided via bundled toolchain (rust-toolchain.tar.zst)
```

### DEB (Debian / Ubuntu)

```
debhelper-compat (= 13)
libgtk-4-dev (>= 4.14), libvte-2.91-gtk4-dev (>= 0.76), libadwaita-1-dev (>= 1.5)
libwebkitgtk-6.0-dev, libdbus-1-dev, libssl-dev, libasound2-dev
pkg-config, zstd, gettext
# Rust provided via bundled toolchain (rust-toolchain.tar.zst)
```

A change to this list goes into `debian.control`, `debian.dsc` and `rustconn.dsc`
alike. OBS installs the build chroot from the `Build-Depends` of `debian.dsc`, and
`dpkg-checkbuilddeps` then checks the chroot against `debian.control`; the comment
above `Build-Depends` in `debian.control` records what each kind of drift did.

## Fork distribution

The fork does not publish to OBS. Its downloadable RPM and DEB packages are
built by the maintainer's manual GitHub release workflow from a reviewed fork
tag; see [the fork release procedure](../../docs/CI_BUILD_FLOW.md).

The upstream OBS files in this directory are retained as packaging references.
Upstream's publishing process supplies `vendor.tar.zst` and
`rust-toolchain.tar.zst`, uploads recipes and source archives, then triggers OBS
builds. Those uploads and builds are not part of this fork's release workflow.
For local reference builds that use the bundled toolchain, provide the archive
from the intended Rust toolchain yourself.

## Installation

See [the fork installation guide](../../docs/INSTALL.md) for installing its
downloadable packages.

### ALSA not found

The `rdp-audio` feature links ALSA through `cpal`. Build dependencies are
`alsa-devel` (openSUSE), `alsa-lib-devel` (Fedora) and `libasound2-dev`
(Debian/Ubuntu), as listed in `rustconn.spec` and `debian.control`.

### GTK4 version mismatch

The package build floors are GTK 4.14, libadwaita 1.5 and VTE 0.76, as listed
in `rustconn.spec` and `debian.control`. Available in openSUSE Tumbleweed,
Slowroll and Leap 16.0, Fedora 43+, Ubuntu 24.04+ and Debian 13+.

### VTE package name differs

- openSUSE: `libvte-2_91-0` / `vte-devel`; `vte-devel` provides
  `pkgconfig(vte-2.91-gtk4)`
- Fedora: `vte291-gtk4` / `vte291-gtk4-devel`
- Debian/Ubuntu: `libvte-2.91-gtk4-0` / `libvte-2.91-gtk4-dev`
