# Recent updates

This page tracks recent user-visible changes. Detailed release notes are in
[Release Notes](Release-Notes); the full history is in
[`CHANGELOG.md`](https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop/blob/main/CHANGELOG.md).

> **Do not contact the developer for support. Read the man pages, the
> documentation in `docs/`, and the GitHub wiki first; only open a GitHub issue
> if those do not answer your question.** See [Support](Support).

## 2026-11-06 — Pharmacokinetic core formulas published

- Added the [Pharmacokinetic Core Formulas](Pharmacokinetic-Core-Formulas) page:
  analytical kernels, route models, unit conversions, AUC, age adjustment,
  grid/sampling, and patch pairing, each written as mathematics and tied to
  `core/src/pk.c`.
- Corrections are now accepted through GitHub issues with the `pk-formula`
  label (see the correction template).

## 2026-11-03 — 0.6.0 released

The security-focused release. Nine platform archives plus a source tarball,
signed with the release key.

**Supply chain and profiles** — [#25](https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop/pull/25)

- Pinned Qt 6.4.3, Qt 5.15.2, PostgreSQL 14.18, libsodium 1.0.20,
  nlohmann/json 3.11.3, and Xen 4.17.5 by version and SHA-256.
- Added offline bootstrap, verification scripts, and a CycloneDX SBOM.
- Added `off`, `standard`, and `full` security profiles.

**C++11 and Qt 5** — [#26](https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop/pull/26)

- Added the compatibility layer under `include/oyama/compat/`.
- Qt 6.4 remains the default; Qt 5.15.2 is optional.

**BIP39 phrases** — [#27](https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop/pull/27)

- New vaults use 24-word BIP39 mnemonics with 256 bits of entropy.
- Existing vaults keep their old phrase.

**Panic lock and memory hygiene** — [#28](https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop/pull/28)

- Secure zeroing, secure allocation, `mlock`, core-dump control, and
  `MADV_DONTDUMP`.
- Full-profile panic path with a solid gray screen.

**Capture guard** — [#29](https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop/pull/29)

- Process watcher for known screenshot tools with environment overrides.
- Full-profile black overlay; best-effort only.

**Xen key isolation** — [#30](https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop/pull/30)

- Versioned `OKEY` key protocol and 1 MiB frame limit.
- Reference `oyama-keyd` Unix-socket daemon and `deploy/xen/` configuration.

**Release engineering**

- Nine archives: Linux, FreeBSD, and OpenBSD amd64, each in `off`, `standard`,
  and `full`.
- `SHA512SUMS` with ten entries and per-file signatures under `sigs/`.
- `oyama-hrt-tracker-0.6.0-release.tar.gz` bundle for flat GitHub downloads.
- `VERIFYING.md` and `NOTICE-NetBSD.md` documentation assets.
- NetBSD is not built for 0.6.0; see [NetBSD](NetBSD).

## 2026-11-01 — 0.5.1

- Aligned vault pages with the PR #10 design system.
- Added a Makefile security-mode switch (`SECURITY=0/1`).
- Added cross-platform man pages.
- Added XFCE/KDE desktop integration.
- Added NetBSD build and packaging support.
- Hardened backup handling and CLI secret exposure.
- Completed OpenBSD build and test support.

## 2026-11-01 — 0.5.0

- First release with the application-layer encrypted vault.
- Argon2id KEK; AES-256-GCM or XChaCha20-Poly1305 records; UUID-bound AAD.
- Seven-word EFF paper recovery phrase (superseded for new vaults by BIP39 in
  0.6.0; existing vaults keep their phrase).
- Legacy plaintext migration with SHA-256 verification and atomic promotion.
- Encrypted `OYAMAEBK` backups by default.
- Vault-gated Qt/QML shell.

## 2026-10-30 — 0.1.x milestones

- 0.1.2: Qt 6.4 support and settings hover state.
- 0.1.1: desktop UI overhaul with i18n, warm theme, and E2 chart.
- 0.1.0: first desktop-interface milestone.

## What to watch

- [Release Notes](Release-Notes) for the complete 0.6.0 change list.
- [Verification](Verification) for checksum and signature commands.
- [NetBSD](NetBSD) for the platform status.
- [Security](Security) for the profile and threat-model details.

## Related pages

- [Release Notes](Release-Notes)
- [Installation](Installation)
- [Security](Security)
