# Release notes

## v0.6.0 — 2026-11-03

0.6.0 is a security-focused release. It adds selectable security profiles, pins
the third-party supply chain, hardens vault secrets in memory, and introduces
optional panic-lock, screenshot-guard, and Xen key-isolation features. It also
lowers the compiler baseline to C++11 and adds Qt 5.15.2 compatibility
alongside Qt 6.4+.

[Download v0.6.0](https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop/releases/tag/v0.6.0)

### Downloads

Nine binaries, covering three platforms and three security profiles:

| Platform | `off` | `standard` | `full` |
| --- | --- | --- | --- |
| Linux x86-64 | yes | yes | yes |
| FreeBSD amd64 | yes | yes | yes |
| OpenBSD amd64 | yes | yes | yes |

Every archive contains `oyama-hrt-cli`, `oyama-hrt-app`, `oyama-hrt-cli.1`, and
`oyama-hrt-app.1`. The `full` archives additionally contain `oyama-keyd`.

The release also publishes `oyama-hrt-tracker-0.6.0.tar.gz`, `SHA512SUMS`,
`oyama-hrt-tracker-0.6.0-release.tar.gz`, and individual documentation assets
`VERIFYING.md`, `NOTICE-NetBSD.md`, and `RELEASE-NOTES-0.6.0.md`. The release
bundle contains the complete directory, including `README.md` and the mirrored
`sigs/` tree.

### What changed

#### Supply chain and security profiles — [#25](https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop/pull/25)

- Qt 6.4.3, Qt 5.15.2, PostgreSQL 14.18, libsodium 1.0.20, nlohmann/json
  3.11.3, and Xen 4.17.5 are pinned by version and SHA-256.
- Added `scripts/third-party-info.cmake` and
  `scripts/verify-third-party.sh`.
- Added an offline bootstrap path and CycloneDX SBOM generation.
- Added the `off`, `standard`, and `full` security profiles. `standard` is the
  default, and `oyama-hrt-cli version --verbose` reports the active profile.

#### C++11 baseline and Qt 5.15.2 support — [#26](https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop/pull/26)

- The codebase keeps a C++11 compatibility baseline. A project-internal
  compatibility layer under `include/oyama/compat/` provides `optional`,
  `string_view`, `filesystem`, attributes, `make_unique`, and algorithm
  helpers.
- Qt 6.4 remains the default; Qt 5.15.2 is supported as an alternative with
  `-DOYAMA_QT_MAJOR=5`.
- GNU and Clang builds accept the compatibility layer, including the
  `-Wchanges-meaning` handling used on BSD toolchains.

#### 24-word BIP39 recovery phrases — [#27](https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop/pull/27)

- New vaults generate a 24-word BIP39 mnemonic with 256 bits of entropy.
- Phrases are validated against the BIP39 English wordlist and checksum.
- Argon2id key derivation is unchanged; BIP39's PBKDF2 seed derivation is not
  used.
- Existing vaults keep their original recovery phrase.

#### Panic lock and memory hygiene — [#28](https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop/pull/28)

- `include/oyama/security/{panic,mem,export}.h` and `security/src/mem.c`
  provide secure zeroing, secure allocation, `mlock`, core-dump control, and
  `MADV_DONTDUMP`.
- The `full` profile adds a panic path that wipes recovery-phrase buffers and
  shows a solid gray screen.
- `AppController::panicLock()` and `PanicLockPage.qml` implement the UI path.

#### Screenshot and capture guard — [#29](https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop/pull/29)

- A process watcher polls for known screenshot and capture tools, with
  `OYAMA_CAPTURE_TOOLS` and `OYAMA_CAPTURE_PROC_ROOT` overrides.
- When capture is detected, the `full` profile blacks out the application
  window.
- `CaptureGuard` and `Main.qml`'s `captureOverlay` implement the behavior.
- This is best-effort hardening, not a guarantee against all capture methods.

#### Xen key isolation — [#30](https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop/pull/30)

- Added a versioned key protocol (`keyproto.h` / `keyproto.c`) with an `OKEY`
  magic, bounded operations, and a 1 MiB frame limit.
- Added `oyama-keyd`, a reference Unix-socket daemon (`keyd/main.c`,
  `keyd/server.c`) for key operations outside the UI process. The 0.6.0 daemon
  is a reference implementation, not a hardened appliance.
- Added a vchan transport with a socketpair fallback.
- Added a reference deployment under `deploy/xen/` (`oyama-ui.cfg`,
  `oyama-key.cfg`, `vchan-setup.sh`).

### Upgrading

- Existing vaults open with their existing recovery phrase; no migration is
  required for the BIP39 change.
- To use the new hardening, run a `standard` or `full` build. The `full` profile
  is the only one that ships `oyama-keyd`.
- Verify that `oyama-hrt-cli version --verbose` reports `0.6.0` and the expected
  `security-profile`.
- Export an encrypted backup before changing binaries. The vault and backup
  formats are compatible with 0.5.x.

### NetBSD

NetBSD binaries are not part of this release. The developer's NetBSD virtual
machine fell asleep on the floor; it is lying there not answering, and the
developer is gently coaxing it back awake. The source tree still supports
NetBSD. See [NetBSD](NetBSD) and `NOTICE-NetBSD.md`, and build from source if
you need a NetBSD binary.

### Verification

The release is signed with:

```text
xunxunProjects <project@mahiro.uk>
D8673DAE5E8222E597564DC20BAE60175E7820DB
```

`SHA512SUMS` has ten entries: nine archives and the source tarball. Detached,
ASCII-armoured signatures mirror the release tree under `sigs/`.

```sh
gpg --recv-keys D8673DAE5E8222E597564DC20BAE60175E7820DB
sha512sum -c SHA512SUMS
gpg --verify sigs/SHA512SUMS.sig SHA512SUMS
```

See [Verification](Verification) for the full procedure and the release bundle.

### Requirements

- Linux x86-64, FreeBSD amd64, or OpenBSD amd64 for the published binaries.
- CMake 3.21+, C99, and a C++ compiler for source builds. The default build
  requests C++20; 0.6.0 keeps a C++11 compatibility baseline.
- PostgreSQL server 14+ and libpq 14+.
- libsodium 1.0.18+ and nlohmann/json 3.11+.
- Qt 6.4+ for the desktop shell; Qt 5.15.2 is an optional compatibility build.
- NetBSD 11.0 for a NetBSD source build; no 0.6.0 NetBSD binary is published.

### Known limitations

- The UI covers the vault gate, Overview, Add dose, History, and Settings. Labs,
  Plan, Supplies, Forecast, and full upstream UI parity are not implemented.
- Backups are CLI-only in the desktop application.
- The capture guard is best-effort.
- The panic lock cannot erase every copy in swap, hibernation, or other
  processes.
- `oyama-keyd` is a reference implementation; dom0 can read guest memory unless
  confidential computing is active.
- There has been no independent third-party security audit.

## Earlier releases

- **0.5.1 — 2026-11-01:** vault page design alignment, Makefile security switch,
  cross-platform man pages, desktop integration, NetBSD build support, backup
  and CLI secret hardening, OpenBSD support.
- **0.5.0 — 2026-11-01:** first release with the application-layer encrypted
  vault, Argon2id KEK, AES-256-GCM/XChaCha20-Poly1305 records, seven-word
  recovery phrase, legacy migration, and encrypted `OYAMAEBK` backups.
- **0.1.2 — 2026-10-30:** Qt 6.4 support and settings hover state.
- **0.1.1 — 2026-10-30:** desktop UI overhaul with i18n, warm theme, and E2
  chart.
- **0.1.0 — 2026-10-30:** first desktop-interface milestone.

## Related pages

- [Recent Updates](Recent-Updates)
- [Verification](Verification)
- [Installation](Installation)
- [NetBSD](NetBSD)
