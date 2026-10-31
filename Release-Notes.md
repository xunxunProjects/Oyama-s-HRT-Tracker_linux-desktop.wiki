# Release notes

## v0.5.0 — 2026-11-01

The first release with an encrypted vault. This is a breaking storage and
workflow change: read the upgrade section before opening an older database.

### Highlights

- **Application-layer encrypted vault.** Health records are encrypted before
  they reach libpq and stored as ciphertext in `vault_records`. The database
  keeps only the row UUID in clear text.
- **Argon2id and AEAD.** The recovery phrase derives a KEK with Argon2id13
  (`opslimit = 3`, `memlimit = 64 MiB`). The KEK wraps a random 32-byte DEK.
  Records use AES-256-GCM when the CPU supports it, otherwise
  XChaCha20-Poly1305. Row UUIDs and the format version are bound into the AAD.
- **Paper recovery phrase.** Setup shows seven EFF long-list words once and
  asks for three positions to be written back. There is no recovery service and
  no phrase stored on disk, in argv, in logs, or in the clipboard.
- **Legacy migration.** A managed plaintext cluster can be imported into a new
  encrypted cluster with canonical SHA-256 verification, atomic directory
  promotion, resume after interruption, and an explicit plaintext-sibling
  warning. The old directory is not erased by the application.
- **Encrypted backups by default.** `backup export` writes the `OYAMAEBK` v1
  envelope. The upstream-compatible plaintext JSON is available only with
  `--plaintext`. Wrong phrases and tampered files are rejected before any
  database write.
- **CLI and UI vault lifecycle.** `vault status`, `vault setup`,
  `vault unlock-check`, and `vault change-phrase` are available. The desktop
  app gates all data behind setup/unlock, locks after 15 minutes of inactivity,
  and locks on quit.
- **Strict storage layer.** Typed repositories scan encrypted records, decode
  them in memory, filter, and sort. Old plaintext repository classes were
  removed from the application.

### Breaking changes

- **A 0.1.x plaintext database must be migrated.** The application detects
  legacy rows before applying the vault migration and refuses to write a mixed
  database. Use `db migrate-vault` for a managed cluster, or export with the
  old binary and import with `--plaintext` for an external server.
- **Data commands require an unlocked vault.** CLI commands such as
  `settings set` and `doses add` now need the vault phrase, normally through
  `--phrase-stdin`.
- **`backup export` is encrypted by default.** Scripts that expect plaintext
  must pass `--plaintext` and accept the warning.
- **A lost phrase means lost data.** Setup creates the only copy you will get.
  There is no reset, recovery key, or vendor escrow.

### Verification

| Check | Result |
| --- | --- |
| Linux release build, full CTest | 31/31 passed |
| Linux ASan/UBSan build, full CTest | 31/31 passed |
| OpenBSD 8.0 release build, full CTest | 31/31 passed |
| Manual offscreen `--self-test` | exit 0 on Linux, FreeBSD, and OpenBSD |
| PK comparison against upstream | 36 scenarios, 413,323 fields, max relative error ~1.1e-15 |

The suite covers crypto round-trips and tamper cases, record CRUD and
transactions, strict codecs, repositories, legacy import and promotion,
encrypted backups, CLI, QML gating, the migration worker, and AppController
lifecycle scenarios.

### Requirements

- Linux x86-64, FreeBSD 15.x, or OpenBSD 8.0 on x86-64
- CMake 3.21+, C99 and C++20 compilers
- libpq 14+
- libsodium 1.0.18+
- nlohmann/json 3.11+ (source builds)
- PostgreSQL server 14+
- Qt 6.4+ for the desktop shell (optional; the CLI and core build without it)
- Bash 4+ for the integration test scripts

Linux is distributed as an AppImage. It bundles Qt/QML, libpq, libsodium,
harfbuzz, and freetype; the host must provide glibc >= 2.35, libstdc++ >=
3.4.30, X11/EGL/OpenGL, and fontconfig. FreeBSD and OpenBSD are dynamically
linked tarballs: install matching Qt, libpq, and libsodium runtime packages and
check with `ldd`.

### Download and verification

Release page:
<https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop/releases/tag/v0.5.0>

The release provides the Linux AppImage, FreeBSD and OpenBSD tarballs, the
source archive, `BUILD-INFO.txt`, `SHA512SUMS`, `public.asc`, and a detached
`.sig` file for each artifact.

```sh
gpg --import public.asc
gpg --verify SHA512SUMS.sig SHA512SUMS
sha512sum -c SHA512SUMS
```

Signing key fingerprint:
`D8673DAE5E8222E597564DC20BAE60175E7820DB`
(`xunxunProjects (GPG signing key for xunxunProjects) <project@mahiro.uk>`).

### Known limitations

- The application protects data at rest. It cannot protect a running process
  from the same OS user, a cold-boot or DMA attacker, or a compromised kernel,
  PostgreSQL server, or desktop session.
- An independent third-party security audit has not been performed.
- The UI covers the vault gate, Overview, Add dose, History, and Settings.
  Labs, Plan, Supplies, Forecast, packaging, and full upstream UI parity are
  future work.
- `shred` and file deletion are best-effort. Use full-disk encryption and
  destroy the old medium when the threat model requires it.
- Qt layout and typography vary with the platform theme and available fonts.

### Upgrade from 0.1.x

1. Stop the old application.
2. Back up the existing database and record the old binary version.
3. For a managed cluster, run `oyama-hrt-cli db migrate-vault --yes --phrase-stdin`
   and write down the seven-word phrase. For an external cluster, export with
   the old binary and import with `backup import --plaintext`.
4. Confirm the reported counts and SHA-256 verification.
5. Start the 0.5.0 app, unlock the vault, and keep the phrase offline.
6. Delete the old plaintext directory only after confirming the new vault. Do
   not assume deletion is secure erasure.

### Links

- [Release v0.5.0](https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop/releases/tag/v0.5.0)
- Repository: <https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop>
- Wiki: <https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop/wiki>
- Security policy: [`SECURITY.md`](https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop/blob/main/SECURITY.md)
- Design: [`2026-10-31-encrypted-vault-design.md`](https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop/blob/main/docs/superpowers/specs/2026-10-31-encrypted-vault-design.md)
- Upstream model: <https://github.com/Laozhong-2020/HRT-Tracker>

## v0.1.0 — 2026-10-30

The first complete desktop-interface milestone: warm sidebar layout, four UI
languages (English, Simplified Chinese, Russian, Persian with RTL), bundled
Inter and Vazirmatn fonts, the local C99 E2 curve, localized status keys,
accessibility basics, and UI smoke tests. It used a plaintext local PostgreSQL
schema; 0.5.0 supersedes that storage model.
