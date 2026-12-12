# packaging/

Six delivery channels: Flatpak (local + Flathub), OBS (RPM, Debian, AppImage),
Snap, Nix, Homebrew/macOS, and the Debian tree at the repo root. Root `AGENTS.md`
still applies.

## The one rule that matters most

**Packaging publication is maintainer-only.** Fork workflows run only when
explicitly dispatched; pushing a branch or tag does not publish packages.
Agents may prepare local packaging changes but must not dispatch workflows,
create release tags, or publish artifacts. The fork's release workflow builds a
draft release from a maintainer-created `vX.Y.Z-ru.N` tag; publication remains
the maintainer's separate decision.

## Flathub publication is maintainer-only

This fork does not publish to Flathub. `packaging/flathub/` is a reference-only
local template, not a Flathub submission. The maintainer explicitly permits
mechanical fork branding, application-ID and path updates in this local copy.

Flathub's [generative AI policy](https://docs.flathub.org/docs/for-app-authors/requirements)
still applies to actual Flathub contributions. An agent must not prepare,
submit or automate a Flathub pull request, or write its commit message,
description or replies. Local template edits do not make it eligible for
submission to Flathub.

Use `packaging/flatpak/*.yml` for this fork's downloadable Flatpak builds.
Do not add Flathub publication workflows, tokens or automatic updates.
`scripts/sync-cargo-sources.sh --check` checks the bundled archives and Cargo
sources without writing. Preparing an actual Flathub submission remains a
maintainer task.

## `PKG_FILES` in `scripts/release.sh` is canonical

That array — with its parallel `PKG_PATS` — is the single source of truth for which
files must carry the release version, and it is what actually blocks a release on
drift. When adding or removing a packaging file, edit **there first**, then update
whatever mirrors it.

Note what that gate does and does not do: it greps for one matching line per file.
A file with two version strings passes on the first one, which is why
`rustconn/Cargo.toml` needs *every* sibling path dependency bumped, not just the
first.

## Pairs that drift

- `packaging/flatpak/*.yml` are the active fork manifests;
  `packaging/flathub/*.yml` is reference-only. Keep local application IDs,
  asset paths and bundled dependency versions consistent, without preparing
  or publishing a Flathub submission. `--check` reports drift in module
  archive URLs, SHA-256 checksums and mirrors.
- `cargo-sources.json` exists twice for the same reason. The maintainer
  regenerates both — from `Cargo.lock`, then copied to Flathub — with one command
  so they cannot drift:
  ```bash
  scripts/sync-cargo-sources.sh          # module tarballs + regenerate + copy; --check to verify only
  ```
  It is due straight after any `cargo update`; otherwise the first
  `release.sh --dry-run` fails on stale sources (release.sh section 11b). An
  agent runs only `--check` and reports a drift as a maintainer task.
- `.kiro/powers/rustconn/` and `~/.kiro/powers/installed/rustconn/` are copies of
  each other. The installed one drifts silently.

## Channel facts worth knowing before editing

- `rust-toolchain.toml` is a **rustup** feature. Flatpak/Flathub use the SDK
  extension's cargo and OBS/Debian use the distro cargo, so neither reads it — they
  compile with whatever their base provides. The file itself lists every channel
  and whether it honours the pin; keep that list correct when adding a channel.
- Snap is on `core26` with the `gnome` extension (platform `gnome-core26`, GPU
  `mesa-2604`) and needs Snapcraft >= 9.2, the first release whose `gnome`
  extension accepts core26 (issue #174). It builds the default features plus
  `adw-1-8` and `vte-0-84`, so `web-embedded` is on: WebKitGTK 6.0 comes from the
  platform, and WebKit skips its bubblewrap sandbox inside snaps (issue #244,
  `docs/SNAP.md`).
- OBS needs the version in four places with four different syntaxes:
  `rustconn.spec` (`Version:` plus a `%changelog` entry), `rustconn.dsc` and
  `debian.dsc` (`Version: X.Y.Z-1`, plus tar filenames), and `_service`
  (`<param name="revision">vX.Y.Z</param>`).
- Changelog *content* is written by hand and then propagated into Debian format,
  OBS `.changes` format and a metainfo `<release>` entry. Propagating is mechanical;
  writing it is not, and it is not something to generate from commit subjects.

## Writing the version, not just checking it

```bash
scripts/bump-version.sh X.Y.Z            # dry run, shows the diff
scripts/bump-version.sh X.Y.Z --write    # apply, then self-check (maintainer)
```

The maintainer runs `--write`. An agent uses the dry-run diff to prepare local
packaging changes. The Flathub reference template has no application tag to bump.

It reads `PKG_FILES` out of `release.sh` at runtime rather than keeping a second
copy, writes the workspace `Cargo.toml` and the 19 version-only files (every
`PKG_FILES` entry but the three changelogs below; 22 in all), and then
re-checks its own work with release.sh's patterns. Three files are expected to
still fail afterwards — `debian/changelog`, `packaging/obs/debian.changelog` and
`packaging/obs/rustconn.changes` need a written entry, as do the `%changelog`
section of `rustconn.spec` and the metainfo `<release>`.

Every rule in it is line-anchored, and must stay that way. A global replace of the
version string corrupts real content: `rustconn.spec` records dependency bumps like
`cfg-expr 0.20.8→0.20.9`, and `docs/USER_GUIDE.md` says "Changed in 0.20.9" about
behaviour that changed in that release and always will have.
