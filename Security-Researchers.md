# Security researchers

This page is a technical orientation for people reviewing Oyama's HRT Tracker
0.6.0. It is not a promise of support. Report findings privately through
[Security Reporting](Security-Reporting); never open a public issue with
exploit details.

> **Do not contact the developer for support. Read the man pages, the
> documentation in `docs/`, and the GitHub wiki first; only open a GitHub issue
> if those do not answer your question.** For vulnerabilities, use the private
> advisory form instead of an issue.

## What to review

| Area | Where to start |
| --- | --- |
| Vault cryptography and ABI | `include/oyama/vault.h`, `vault/src/`, `vault/tests/` |
| BIP39 phrase generation and validation | `include/oyama/bip39.h`, `vault/src/bip39.c` |
| Storage, codecs, repositories | `storage/include/oyama/storage/`, `storage/src/` |
| Backup envelope and merge | `storage/src/backup_crypto.cpp`, `storage/src/backup.cpp` |
| Legacy migration and promotion | `storage/src/legacy_*.cpp`, `cli/main.cpp` |
| CLI phrase and backup handling | `cli/main.cpp`, `cli/process_hardening.cpp` |
| Qt vault gate and controller | `app/src/app_controller.cpp`, `app/qml/VaultGate.qml` |
| Panic lock and memory hygiene | `include/oyama/security/mem.h`, `security/src/mem.c`, `app/src/app_controller.cpp` |
| Capture guard | `security/src/capture.c`, `app/src/capture_guard.cpp` |
| Key protocol and daemon | `include/oyama/security/keyproto.h`, `security/src/keyproto.c`, `keyd/` |
| Xen deployment | `deploy/xen/` |

The design intent is in:

- `docs/superpowers/specs/2026-10-31-encrypted-vault-design.md`
- `docs/superpowers/specs/2026-11-02-security-architecture-design.md`

Design documents describe intent, not proof. Verify the code and the binary you
actually run.

## Cryptographic design in brief

- The vault generates a random data encryption key (DEK).
- A key encryption key (KEK) is derived from the recovery phrase with Argon2id.
- The KEK wraps the DEK; `vault_meta` stores the KDF parameters, salt, AEAD
  algorithm, wrap nonce, and wrapped DEK.
- Each logical record is one authenticated ciphertext in
  `vault_records.blob`. AES-256-GCM is used when the CPU supports it; otherwise
  XChaCha20-Poly1305.
- The record UUID, format version, and algorithm are bound into the AAD.
- Backups use the `OYAMAEBK` v1 envelope: magic, version, algorithm, reserved
  bytes, bounded Argon2id parameters, salt, nonce, ciphertext, and tag. The AAD
  is the full header through the nonce.
- New vaults use a 24-word BIP39 mnemonic (256-bit entropy plus checksum).
  BIP39 PBKDF2 seed derivation is **not** used; Argon2id remains the vault KDF.

Review the KDF bounds, nonce handling, AAD construction, key zeroization,
error paths, and the migration between plaintext and vault storage.

## Build profiles for review

```sh
# Default user build.
cmake -S . -B build-standard -G Ninja \
  -DOYAMA_SECURITY_PROFILE=standard \
  -DCMAKE_BUILD_TYPE=Release

# Full profile: panic lock, capture guard, key daemon.
cmake -S . -B build-full -G Ninja \
  -DOYAMA_SECURITY_PROFILE=full \
  -DCMAKE_BUILD_TYPE=Release

# Debug / no optional hardening.
cmake -S . -B build-off -G Ninja \
  -DOYAMA_SECURITY_PROFILE=off \
  -DCMAKE_BUILD_TYPE=Debug
```

`off` still uses the vault. There is no plaintext storage mode. Compiler
hardening is enabled for `standard` and `full` and disabled for `off`.

Confirm the profile:

```sh
./build-full/oyama-hrt-cli version --verbose
```

## Local lab

Use a throwaway PostgreSQL cluster and synthetic records. The integration tests
already create temporary clusters under `TMPDIR`; see [Testing](Testing).

Suggested setup:

```sh
cmake -S . -B build-asan -G Ninja \
  -DOYAMA_SECURITY_PROFILE=full \
  -DCMAKE_BUILD_TYPE=Debug \
  -DCMAKE_C_FLAGS="-fsanitize=address,undefined" \
  -DCMAKE_CXX_FLAGS="-fsanitize=address,undefined"
cmake --build build-asan
ctest --test-dir build-asan --output-on-failure
```

Do not point a test harness at real health data. Do not run destructive tests
against a database you do not own. Stop at the first proof of impact.

## Specific attack surfaces

- **Phrase input.** The CLI reads phrase lines from stdin, normalizes each
  one, and zeroes its buffers. It never accepts a phrase in argv. Review
  `read_secret_from_stdin`, `SecretString`, and the process hardening path.
- **Backup parsing.** Preview and import bound file size (64 MiB), JSON depth
  (64), record count, extras size, and field ranges. Review the order of
  validation versus database writes.
- **Legacy import.** `db migrate-vault` imports into a sibling cluster,
  compares canonical SHA-256 digests, and promotes only after verification.
  Review failure and resume paths.
- **Vault gate.** The gate is drawn above the shell and the controller refuses
  data operations while locked. Review every QML path that can bypass it.
- **Panic lock.** Review buffer wiping, model clearing, and whether any copy of
  the phrase or DEK survives a lock.
- **Capture guard.** It is a best-effort process watcher. A faster tool, a
  compositor capture, or a privileged process can still capture the screen.
- **Key protocol.** Review the fixed header, endianness, frame limit, operation
  set, and error handling. `oyama-keyd` is a reference implementation, not a
  hardened appliance.
- **Xen deployment.** dom0 can read guest memory. Real dom0 resistance needs
  SEV-SNP/TDX or a separate machine.

## What is not a vulnerability

The following are documented limits, not findings:

- a same-user process reading memory or the PostgreSQL socket while the vault is
  unlocked;
- cold-boot, DMA, or physical attacks on a running machine;
- a compromised kernel, firmware, hypervisor, or PostgreSQL server;
- recovery of a lost phrase or deleted database;
- medical disagreement with the pharmacokinetic model;
- a screenshot that succeeds despite the best-effort capture guard;
- dom0 reading guest memory without confidential computing.

If you believe one of these limits is crossed by a code path, explain the
crossing and the impact.

## Reporting

Include the version and commit, platform, profile, backend, vault state, minimal
synthetic reproduction, impact, and redacted logs. Use the template in
`docs/security/vulnerability-report-template.md`.

Targets: acknowledgement within 7 days, initial assessment within 30 days. A
fix is released with a regression test, and an advisory is published after users
can update.

## Related pages

- [Security Reporting](Security-Reporting)
- [Security](Security)
- [Verification](Verification)
- [Testing](Testing)
- [Architecture](Architecture)
