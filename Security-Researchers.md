# Security researchers

This page is for people testing the tracker: code review, cryptographic review,
or a local lab. It says which code to use, what is in scope, and how to test
without touching real data.

## Which version to use

Use the **latest commit on `main`**, not an older release tag. Security fixes
land on `main` first. Record the commit in your report:

```sh
git log -1 --oneline
```

The latest release is `0.5.1` (2026-10-31). It includes the encrypted vault,
encrypted backups, legacy migration, and the final-review fixes listed below.

## Scope

In scope:

- `vault/src/vault_crypto.c`, `vault/src/vault.c`, `include/oyama/vault.h`;
- `storage/src/vault_store.cpp`, `vault_codec.cpp`, the `Vault*` repositories,
  `legacy_migration.cpp`, `legacy_promotion.cpp`, and `backup*.cpp`;
- `cli/main.cpp`, especially phrase input, backup, and `db migrate-vault`;
- `app/src/app_controller.cpp`, `app/src/legacy_migration_worker.cpp`, and the
  QML gate;
- local PostgreSQL configuration, Unix socket permissions, file modes, and
  migration files;
- documentation that could lead a user into an unsafe setup.

Out of scope:

- a malicious same-user process while the vault is unlocked;
- cold boot, memory freezing, DMA, physical access, or a compromised OS;
- a lost phrase or a forgotten phrase;
- medical accuracy or a treatment decision;
- denial of service or load testing against a system you do not own;
- third-party dependencies, distributions, or deployments, except where this
  repository makes the issue reachable.

## Safe local lab

Build a debug tree and use a throwaway database. Never point a scanner at a
system you do not own and never use real health data.

```sh
cmake -S . -B build-local -G Ninja \
  -DCMAKE_BUILD_TYPE=Debug \
  -DOYAMA_BUILD_QT_SHELL=ON
cmake --build build-local -j"$(nproc)"
```

Create a disposable cluster with the test helper:

```sh
PG_BINDIR=/path/to/postgres/bin \
  bash storage/tests/run_with_temp_postgres.sh \
  ./build-local/vault_repository_test
```

For the application:

```sh
export OYAMA_CONFIG_FILE=/tmp/oyama-lab/config
export OYAMA_MIGRATIONS_DIR="$PWD/storage/migrations"

./build-local/oyama-hrt-cli db setup --managed --data-dir /tmp/oyama-lab/pgdata
QT_QPA_PLATFORM=offscreen QT_QUICK_BACKEND=software \
  ./build-local/oyama-hrt-app --self-test
```

Use a test phrase that is not used anywhere else. Delete `/tmp/oyama-lab` when
finished; do not reuse it for real records.

## What to test first

1. **Record authentication.** Flip a byte in `vault_records.blob`, swap two
   rows, or change the row UUID; opening the record must fail with `CORRUPT`.
2. **Phrase handling.** A wrong phrase must fail with `BAD_PASSPHRASE`; setup
   must not write `vault_meta` before the challenge and acknowledgement.
3. **Orphan metadata.** Delete `vault_meta` while `vault_records` has rows;
   setup must refuse rather than bind a new key.
4. **Backup envelope.** Truncate or tamper with an `OYAMAEBK` file, use a wrong
   phrase, and try KDF parameters outside 1–10 ops or 8–256 MiB. All must fail
   before a database write.
5. **Migration state machine.** Simulate a crash between the two promotion
   renames, a leftover `<data_dir>-migrate`, and a `ManualReview` directory
   state. The old cluster must not be modified before promotion.
6. **Lock and idle.** Confirm that lock, quit, and the 15-minute idle timer
   clear decrypted models and refuse data commands.
7. **File modes.** Check `config` (0600), the managed data directory (0700),
   exports (0600), and that logs do not contain phrases or plaintext records.

## Recent security-relevant changes

| Date | Change | Why it matters |
| ---- | ------ | -------------- |
| 2026-10-31 | `b3d6b3b` final-review fixes | Backup `mode` handling, preference timestamps, orphan metadata, repository kind checks, tombstone dedupe, schema-v1 detection, idle reset |
| 2026-10-31 | `a16164c` remove plaintext paths | Old plaintext repositories and backup overloads removed |
| 2026-10-31 | `ca96e33` migration worker | Managed legacy migration with progress, retry, and crash recovery |
| 2026-10-31 | `74e2b16` encrypted backups | `OYAMAEBK` v1, Argon2id, AEAD, bounded headers |
| 2026-10-31 | `e6e1b42` record CRUD | AAD row binding, scan, transactions |

No independent third-party audit has been published. A clean review is not a
claim of exhaustive coverage.

## Rules

- Test only systems you own or have written permission to test.
- Use synthetic records and a throwaway database.
- Do not modify or delete real user data.
- Do not run denial-of-service or high-volume tests.
- Stop at the first proof; do not exfiltrate more data than the report needs.
- Report privately; do not open a public issue with exploit details.

## Reporting

Use the private advisory form:
<https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop/security/advisories/new>.

Include the commit, environment, vault state, prerequisites, evidence, impact,
and a minimal reproduction. See [Security-Reporting](Security-Reporting) for
severity-specific templates and [Security](Security) for the policy and
hardening guidance.

## Related pages

- [Architecture](Architecture) — components and trust boundaries
- [Developers](Developers) — repository map and verification commands
- [Security](Security) — threat model and disclosure policy
- [Security-Reporting](Security-Reporting) — report templates
