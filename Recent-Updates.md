# Recent updates

## 0.5.1 patch release

Released 2026-11-01. Patch release over 0.5.0.

| Area | Change |
| --- | --- |
| Desktop | Align vault pages with the PR #10 design system. |
| Build | Add a Makefile security-mode switch (`SECURITY=0/1`). |
| Docs | Add cross-platform man pages. |
| Desktop | Add XFCE/KDE desktop integration. |
| Platform | Add NetBSD build and packaging support. |
| Security | Harden backup handling and CLI secret exposure. |
| Platform | Complete OpenBSD build and test support. |

This page records user-visible changes and security-relevant fixes. It is
updated from merged pull requests and release commits; open pull requests are
called out explicitly and are not treated as shipped until they merge.

## 0.5.1 encrypted vault release train

**Status:** released on 2026-11-01 as
[v0.5.1](https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop/releases/tag/v0.5.1).
It was merged into `main` via
[#16](https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop/pull/16)
on 2026-10-31.

The release provides a Linux AppImage, FreeBSD 15.1 and OpenBSD 8.0 tarballs,
the source archive, `BUILD-INFO.txt`, and `SHA512SUMS`, with detached PGP
signatures and `public.asc`. See [Installation](Installation) for download and
verification commands.

| Area | Change |
| --- | --- |
| Storage | Health records moved to the application-layer encrypted `vault_records` table; the database stores row IDs and ciphertext only. |
| Cryptography | Argon2id13 (`3` ops, `64 MiB`) derives a KEK that wraps a random 32-byte DEK; records use AES-256-GCM or XChaCha20-Poly1305 with UUID-bound AAD. |
| Recovery | Seven-word EFF paper phrase, three-position verification, no recovery service, no clipboard, no phrase on disk. |
| Migration | Managed plaintext clusters import through a verified, atomic promotion; external clusters use the explicit plaintext JSON path. Interrupted promotion resumes from directory state. |
| Backups | `OYAMAEBK` v1 encrypted exports by default; plaintext upstream JSON only with `--plaintext`; wrong phrase/tamper rejected before any database write. |
| CLI | `vault status/setup/unlock-check/change-phrase`, `db migrate-vault`, and unlock-gated data commands. |
| Desktop | Full-window vault gate, setup/unlock/lock pages, 15-minute inactivity lock reset by input, quit lock, and legacy migration progress/retry. |
| Documentation | English README, design notes, security policy, vulnerability-report template, and this wiki. |

### Security fixes in the release

- Encrypted backup headers are bounded before Argon2id to avoid a malicious
  file forcing unbounded CPU or memory use.
- Backup import preserves per-key preference timestamps and custom keys.
- Missing `vault_meta` with existing ciphertext is refused instead of silently
  rebinding the vault to a new key.
- JSON record repositories reject wrong-kind IDs instead of decoding or
  deleting another record type.
- Tombstones are unique per `(kind, record_id)`.
- Legacy detection works against the 0001 schema before 0002 columns exist.
- Interrupted promotion and leftover migration targets are recovered or
  refused before a cluster is started.

### Verification

- Linux release build: `ctest` 31/31 passed.
- Linux ASan/UBSan build: `ctest` 31/31 passed; no project reports.
- OpenBSD 8.0 release build: `ctest` 31/31 passed (156.11 s).
- Manual offscreen `--self-test`: exit 0 on Linux, FreeBSD, and OpenBSD.
- PK comparison: 36 scenarios, 413,323 fields, max relative error ~1.1e-15.

## 0.1.0 desktop UI

Released 2026-10-30. The first complete desktop-interface milestone: warm
sidebar layout, four languages (English, Simplified Chinese, Russian, Persian
with RTL), bundled Inter and Vazirmatn fonts, the local C99 E2 curve, localized
status keys, accessibility basics, and UI smoke tests. Storage was plaintext
PostgreSQL; 0.5.1 replaces it with the encrypted vault.

## How to verify a change

- Merged changes: `git log --oneline --decorate main`.
- Release: check the tag or release page and the commit it points to.
- Security: read the advisory or the linked fix commit; do not rely on this
  page alone for a security decision.
- Open work: use the pull request list and filter by `is:open`.

## Related pages

- [Release-Notes](Release-Notes)
- [Security](Security)
- [Security-Researchers](Security-Researchers)
- [Architecture](Architecture)
