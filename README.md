<p align="center">
  <img src="rustconn/assets/icons/hicolor/128x128/apps/io.github.zbndev.RustConnRu.png" width="96" alt="RustConnRu">
</p>
<h1 align="center">RustConnRu</h1>
<p align="center">
  Modern connection manager — SSH, RDP, VNC, SPICE, and more
</p>
<p align="center">
  <a href="https://github.com/zbndev/RustConn-ru/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/zbndev/RustConn-ru/ci.yml?label=CI" alt="CI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0-blue" alt="License"></a>
</p>

---

> [!NOTE]
> Данный форк отличается от [RustConn](https://github.com/totoshko88/RustConn) только наличием русской локализации, которую автор апстрима по религиозным причинам отказывается добавлять.
> Никаких функциональных изменений в код приложения не вносилось.

Russian localization and fork maintenance: zbndev

RustConnRu is a connection manager with Russian localization, forked from RustConn, with a GTK4/libadwaita interface.
It brings SSH, RDP, VNC, SPICE, MOSH, Telnet, WinRM, Serial, Kubernetes, Zero Trust and Web connections under one roof — with embedded Rust clients where possible and seamless integration with external tools where needed.
Runs on Linux (GTK4/libadwaita), macOS, FreeBSD, and Windows via WSLg.

<p align="center">
  <a href="https://youtu.be/2Py0wdKPTrQ"><img src="https://img.youtube.com/vi/2Py0wdKPTrQ/hqdefault.jpg" alt="RustConn demo video on YouTube (recorded with 0.29)" width="640"></a>
</p>

## Screenshots

| | |
|---|---|
| ![RDP, WinRM and a local shell in split view](rustconn/assets/screenshots/split_view_light.png) | ![Welcome page](rustconn/assets/screenshots/welcome_light.png) |
| ![Tab Overview](rustconn/assets/screenshots/tab_overview_light.png) | ![Connection wizard](rustconn/assets/screenshots/connection_wizard_light.png) |
| ![Connection editor](rustconn/assets/screenshots/connection_editor_light.png) | ![Search filtered by protocol](rustconn/assets/screenshots/filters_light.png) |
| ![Split view, dark style](rustconn/assets/screenshots/split_view_dark.png) | ![Interface preferences, dark style](rustconn/assets/screenshots/settings_dark.png) |

The screenshots show an upstream demo lab: Windows Server over RDP and WinRM, Linux over SSH and AWS SSM, and a k3s cluster on KVM.

## Features

### Capabilities

| Category | Details |
|----------|---------|
| **File Transfer** | SFTP in the system file manager (sftp:// URI, D-Bus portal) or in Midnight Commander inside a tab; drag and drop files onto sessions |
| **Organization** | Nested groups (duplicate or move a whole folder), dynamic folders (from a script, or the VMs and containers of a Proxmox VE cluster), tags, templates (including built-in Custom Command templates), custom icons (emoji/GTK), saved searches, environment labels (Production, Staging, Development or custom) that ask before risky actions on Production hosts, a Trash that keeps deleted items until you empty it, connection history & statistics |
| **Monitoring** | Remote host metrics bar (CPU, RAM, disk, network, load, system info) — agentless, per-connection toggle |
| **Import** | Asbru-CM, Remmina, SSH config, Ansible inventory, Royal TS, MobaXterm, SecureCRT (directory import with `rustconn-cli`), PuTTY/KiTTY (.reg), mRemoteNG (confCons.xml), Remote Desktop Manager, RDP files (.rdp), virt-viewer (.vv), libvirt (XML + daemon), CSV, native (.rcn); a review step lists new entries and duplicates before anything is saved |
| **Export** | Asbru-CM, Remmina, SSH config, Ansible inventory, Royal TS, MobaXterm, SecureCRT, CSV, RDP files (.rdp), native (.rcn) — passwords are never exported |
| **Security** | KeePassXC (KDBX), libsecret, macOS Keychain, Bitwarden CLI, 1Password CLI, Passbolt CLI, Pass (passwordstore.org), Proton Pass CLI, script credentials; several backends at once (per connection or group) and existing vault entries as password source; encrypted-file fallback with no keyring required (machine-bound or a portable file for use across machines); hardware-token SSH auth (FIDO2 security keys, PKCS#11 / YubiKey / smart cards); FIDO2 passkey redirection for RDP sessions (external FreeRDP 3 only); optional App Lock, a password for the windows and `rustconn-cli` that can also encrypt the connections and settings on disk |
| **Terminal** | Split view that mixes terminals with embedded RDP sessions (split a whole set of tabs in one step), command snippets, text highlighting rules, session recording, custom terminal themes, tab overview, tab pinning, OSC 133 shell integration (prompt navigation + failed-command marker) |
| **Sharing & Tools** | Read-only session sharing (local link, LAN, or WebTransport in a browser / another RustConn), read-only TFTP server for network gear, remote file editor over SFTP, and script recording from the terminal menu |
| **Session Windows** | Move any session (SSH, Telnet, Serial, Kubernetes, MOSH, Zero Trust, embedded RDP/VNC/Web) to its own window and back with `Ctrl+Shift+M` — per-monitor fullscreen, never reconnects |
| **Automation** | Run Local Script on many hosts at once (bash over SSH, PowerShell over WinRM), expect rules, key sequences, pre/post-connect tasks, elevated credentials (sudo/su injection), output filters (ChromaTerm), cluster & ad-hoc broadcast, session reconnect, Wake-on-LAN; Diagnose Connection checks a connection step by step and ends in a verdict (also `rustconn-cli diagnose`) |
| **Networking** | Jump hosts (bastions) picked per connection, per group, or as a global default — honoured by SSH, SFTP, RDP, VNC, SPICE and WinRM, with multi-hop chains, fallback jump hosts tried in order, and a per-connection Direct override; **Open Browser via Tunnel** — one right-click on an SSH host raises a SOCKS proxy and opens a browser (embedded or external Chromium) routed through it, to reach host-only web UIs; Multipath TCP for mobility & bandwidth aggregation (SSH/RDP/VNC), network-change auto-reconnect, port knocking, fwknop SPA; one-click QUIC (quicssh) ProxyCommand preset for SSH over QUIC (connection migration and UDP NAT traversal; quicssh installed separately) |
| **Workflow** | Smart folders, SSH port forwarding, visual SSH tunnel builder, workspace profiles (save/restore open sessions, including split layout and divider ratio), settings backup/restore, .rdp file association |
| **Cloud Sync** | Synchronize connections via shared cloud directory (Google Drive, Syncthing, Nextcloud, Dropbox); group sync with Master/Import access model; simple sync with UUID-based merge |
| **CLI** | `rustconn-cli` — headless management: list/add/update/delete connections (also in bulk from YAML/JSON), duplicate into numbered ranges, import from every file format above (the libvirt daemon is GUI-only) and export, run local scripts on SSH/WinRM hosts, snippets, groups, templates, clusters, WoL, shell completions, man page, OpenH264 codec download; optional secret and client-launch commands behind features. Changes made with the CLI appear in a running window and are never overwritten by it |
| **Languages** | English, plus translations into Azerbaijani, Belarusian, Czech, Danish, German, Spanish, French, Italian, Georgian, Kazakh, Dutch, Polish, Portuguese, Russian, Slovak, Swedish, Ukrainian, Uzbek, Vietnamese and Simplified Chinese |

### Protocol support

| Protocol | Client | Type |
|----------|--------|------|
| SSH | OpenSSH `ssh` via VTE (port forwarding: -L/-R/-D) | External |
| SFTP | System file manager (sftp:// URI) or Midnight Commander in a tab | External (`mc` bundled in Flatpak) |
| RDP | IronRDP / FreeRDP fallback (bundled in Flatpak) | Embedded + external |
| VNC | vnc-rs / vncviewer fallback | Embedded + external |
| SPICE | remote-viewer / virt-viewer | External |
| Telnet | telnet via VTE | External (bundled in Flatpak) |
| WinRM | [evil-winrm](docs/USER_GUIDE.md#winrm-windows-powershell) via VTE | External |
| Serial | picocom via VTE | External (bundled in Flatpak) |
| Kubernetes | kubectl exec via VTE | External |
| MOSH | mosh via VTE | External |
| Zero Trust | AWS SSM, GCP IAP, Azure Bastion, Azure SSH (AAD), OCI, Cloudflare, Teleport, Tailscale, Boundary, Hoop.dev, or a custom command | External |
| Web | Embedded WebKitGTK 6.0 browser (Linux) / System browser / Custom browser command | Embedded + external |

## Installation


| Method | Command / Link |
|--------|---------------|
| **AppImage** | [Releases](https://github.com/zbndev/RustConn-ru/releases) |
| **Debian/Ubuntu (.deb)** | [Releases](https://github.com/zbndev/RustConn-ru/releases) |
| **Fedora (.rpm)** | [Releases](https://github.com/zbndev/RustConn-ru/releases) |
| **Flatpak file (.flatpak)** | [Releases](https://github.com/zbndev/RustConn-ru/releases) |
| **Arch Linux (AUR)** | `yay -S rustconn-ru` |
| **From source** | Rust 1.95+, GTK4 4.14+ ([build guide](docs/BUILD.md)); use this fork's source |

Use the installation commands included in the fork's release notes. The original
Flathub, Snap, OBS, Homebrew and `rustconn` AUR packages do not contain this fork's
Russian translation. Installed binary names and native configuration paths remain
unchanged; the fork uses `io.github.zbndev.RustConnRu` as its application ID.
Native packages are not intended for parallel installation alongside upstream.

Files attached to a GitHub release carry a signed build-provenance attestation —
verify a download with
`gh attestation verify <file> --repo zbndev/RustConn-ru`
([details](docs/CI_BUILD_FLOW.md#артефакты)).

Keyboard shortcuts are customizable in Settings → Interface → Keyboard Shortcuts; press `Ctrl+?`
in the app for the complete, always-current list.

### Upstream sources (reference)

These channels distribute the original RustConn, not this Russian-localized fork:

| Channel | Where |
|---------|-------|
| GitHub Releases | [totoshko88/RustConn releases](https://github.com/totoshko88/RustConn/releases); the deb, rpm, AppImage and Flatpak files carry a build-provenance attestation |
| Flathub | [`io.github.totoshko88.RustConn`](https://flathub.org/apps/io.github.totoshko88.RustConn) |
| Snap Store | [`rustconn`](https://snapcraft.io/rustconn) |
| openSUSE Build Service | [`home:totoshko88:rustconn`](https://build.opensuse.org/package/show/home:totoshko88:rustconn/rustconn): Debian, Ubuntu, openSUSE and Fedora repositories |
| Homebrew tap | `totoshko88/rustconn` |
| AUR | [`rustconn`](https://aur.archlinux.org/packages/rustconn) (community-maintained) |
| FreeBSD ports | [`net/rustconn`](https://www.freshports.org/net/rustconn/) (community-maintained) |
| Nix flake | `github:totoshko88/RustConn` |

This fork is not affiliated with upstream RustConn. Report fork-specific issues
to [zbndev/RustConn-ru](https://github.com/zbndev/RustConn-ru/issues).
The upstream issue tracker covers the original builds and downstream
distribution packages, not this fork.

## Documentation

| Document | Description |
|----------|-------------|
| [User Guide](docs/USER_GUIDE.md) | Complete usage documentation |
| [Installation](docs/INSTALL.md) | All installation methods and repository setup |
| [Build Guide](docs/BUILD.md) | Building from source, feature flags, per-distro prerequisites |
| [macOS Build](docs/MACOS_BUILD.md) | Building and running on macOS, Homebrew, DMG packaging |
| [Windows / WSL2](docs/WSL.md) | Running RustConn on Windows via WSLg |
| [Upstream Snap](docs/SNAP.md) | Snap interfaces to connect, bundled components and known limits |
| [Bitwarden Setup](docs/BITWARDEN_SETUP.md) | Using the Bitwarden CLI as the secret backend |
| [CLI Reference](docs/CLI_REFERENCE.md) | `rustconn-cli` commands and examples |
| [Architecture](docs/ARCHITECTURE.md) | Crate structure and design decisions |
| [CI & Build Flow](docs/CI_BUILD_FLOW.md) | Manual upstream review, CI checks, four-format builds and draft releases |
| [Zero Trust](docs/ZERO_TRUST.md) | Setup guides for each supported Zero Trust provider |
| [Changelog](CHANGELOG.md) | Release history and notable changes |

## Contributing

[CONTRIBUTING.md](CONTRIBUTING.md) covers development setup, the quality gate,
and the conventions a pull request is checked against. Participation is under the
[Code of Conduct](#code-of-conduct).

- **Bugs and features** — [issue tracker](https://github.com/zbndev/RustConn-ru/issues);
  the forms ask for the version, install method, and desktop, which is usually
  what a diagnosis turns on.
- **Questions** — [Discussions](https://github.com/totoshko88/RustConn/discussions).
- **Code** — see the [Build Guide](docs/BUILD.md) and
  [Architecture](docs/ARCHITECTURE.md) to get started.
- **Translations** — RustConn ships every catalogue listed in
  [`po/LINGUAS`](po/LINGUAS); the `.po` files live in [`po/`](po/). New
  languages and corrections are appreciated; which languages the project
  ships is in [CONTRIBUTING.md](CONTRIBUTING.md#translations).
- **Vulnerabilities** — privately, via
  [Security Advisories](https://github.com/totoshko88/RustConn/security/advisories/new)
  rather than an issue ([SECURITY.md](SECURITY.md)).

## Code of Conduct

RustConn follows the [GNOME Code of Conduct](https://conduct.gnome.org/).
It applies to everyone taking part in the project's issues, pull requests,
discussions and code review. To report a problem, write to the maintainer at
totoshko88@gmail.com or contact the
[GNOME Code of Conduct Committee](https://conduct.gnome.org/reporter-guide/).
See [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) for details.

## License

GPL-3.0-or-later — Made with ❤️

From release 0.24.11, the author's own material carries additional terms under
GPL-3.0 section 7 (author attribution, the origin of modified versions, and the
use of the name), set out in [NOTICE](NOTICE).

The brand icons on the Font Awesome page of the icon picker are from [Font Awesome Free](https://fontawesome.com) 7.3.1, copyright Fonticons, Inc., licensed CC BY 4.0 (see `rustconn/assets/fontawesome/LICENSE.txt`).
