# Testing

The 0.6.0 test suite covers the C99 pharmacokinetic core, vault cryptography,
strict codecs, storage repositories, migrations, backup import/export, the CLI,
the Qt shell gate, the application controller, the security modules, and the
supply-chain pins.

> **Do not contact the developer for support. Read the man pages, the
> documentation in `docs/`, and the GitHub wiki first; only open a GitHub issue
> if those do not answer your question.** See [Support](Support).

## Build and run everything

```sh
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug
cmake --build build -j2
ctest --test-dir build --output-on-failure
```

With the Makefile wrapper:

```sh
make test
make test-both       # standard and off profiles
```

Or with a CMake preset:

```sh
cmake --preset linux-debug
cmake --build --preset linux-debug
ctest --preset linux-debug
```

The presets include `linux-debug`, `linux-release`, `linux-cxx11`,
`linux-cxx20`, `linux-qt6-release`, `linux-qt5-release`,
`freebsd-qt6-release`, and `freebsd-qt5-release`.

## PostgreSQL test clusters

Integration tests start throwaway PostgreSQL clusters under `TMPDIR`. They need
`initdb`, `pg_ctl`, and `postgres`. If those are not on `PATH`:

```sh
PG_BINDIR=/path/to/postgres/bin ctest --test-dir build --output-on-failure
```

When the server tools are unavailable, the test scripts exit with code `77`,
which CTest reports as **skipped**, not passed. A skipped integration test is
not evidence that the integration works.

Do not run the test suite as root; `initdb` refuses root.

If a test reports stale state such as `schema_migrations already exists` or
`managed legacy data must start uninitialized`, rerun with a clean `TMPDIR` and
make sure `OYAMA_CONFIG_FILE` is not exported with a stale value. Use
`ctest --test-dir build -V` to see the exact scenario and cluster path.

## Test groups

### Core and model

- `pk_smoke_test` — C99 pharmacokinetic behaviour.
- `oyama_pk_dump` — comparison dumper for the upstream model harness; see
  `tools/compare/README.md`.

### Vault and security

- `vault_crypto_test` — Argon2id, AEAD, wrapping, and tamper cases.
- `vault_codec_test` — strict JSON codecs and record validation.
- `bip39_test` — generation, normalization, checksum, and rejection cases.
- `bip39_vault_integration` — BIP39 phrase through vault setup and unlock.
- `mem_test` — secure zeroing, allocation, `mlock`, and core-dump controls.
- `panic_test` — panic path and buffer wiping.
- `capture_test` — capture detection and environment overrides.
- `keyproto_test` — header encoding, bounds, and frame validation.
- `vchan_test` — vchan/socketpair transport.
- `process_hardening_test` — dumpability and core limits.

### Storage and migrations

- `storage_test` — schema and repository unit tests.
- `storage_integration` — storage against a throwaway PostgreSQL cluster.
- `local_cluster_test` — managed cluster lifecycle.
- `vault_store_integration` — open, setup, unlock, lock, and record CRUD.
- `vault_meta_integration`, `vault_records_integration` — vault tables.
- `vault_repository_integration` — typed repositories against PostgreSQL.
- `legacy_migration_integration` — plaintext import and digest verification.
- `legacy_promotion_integration` — promotion and plaintext-sibling handling.
- `backup_crypto_test` — encrypted envelope and tamper cases.
- `backup_test` — JSON parsing, merge rules, and limits.
- `backup_integration` — backup through PostgreSQL.

### CLI

- `cli_version` — `oyama-hrt-cli version` output.
- `cli_version_profile` — `version --verbose` profile line.
- `cli_integration` — database commands.
- `cli_vault_integration` — vault setup, unlock, and phrase handling.
- `cli_managed_integration` — managed cluster commands.
- `cli_backup_integration` — export, preview, and import.
- `cli_migration_integration` — `db migrate-vault`.

### Qt and application

- `qt_shell_smoke` — headless QML gate check.
- `qt_shell_smoke_<locale>` — locale variants where QML test runner is present.
- `qt_shell_smoke_first_run` — first-run gate.
- `qml_components` — QML component tests when `qmltestrunner` is available.
- `ui_preferences_test` — theme/language preferences.
- `app_controller_test` — settings, dose extras, editing, deletion, and
  migration scenarios against a throwaway cluster.
- `legacy_migration_worker_test` — background migration worker.

### Build and supply chain

- `compat_test` — C++11 compatibility layer.
- `storage_cxx11_compile` — build target (not a CTest test) that compiles the
  storage layer as C++11 with `-pedantic-errors`.
- `supply_chain_hashes` — re-hashes pinned sources; skips when the cache is
  absent.

## Headless Qt check

```sh
QT_QPA_PLATFORM=offscreen QT_QUICK_BACKEND=software \
  ./build/oyama-hrt-app --self-test
```

The self-test boots the offscreen shell and verifies that the vault gate covers
and disables the application shell while the vault is not unlocked. It never
prompts for a phrase.

## Sanitizer build

A separate build directory avoids mixing flags:

```sh
cmake -S . -B build-asan -G Ninja \
  -DOYAMA_SECURITY_PROFILE=full \
  -DCMAKE_BUILD_TYPE=Debug \
  -DCMAKE_C_FLAGS="-fsanitize=address,undefined" \
  -DCMAKE_CXX_FLAGS="-fsanitize=address,undefined"
cmake --build build-asan -j2
ctest --test-dir build-asan --output-on-failure
```

Sanitizer runs are slower and start more PostgreSQL clusters; keep `-j2` unless
the host has enough memory.

## Platform matrix

Build and test natively on Linux, FreeBSD, and OpenBSD. The 0.6.0 release
contains Linux, FreeBSD, and OpenBSD archives. NetBSD is not built for 0.6.0;
see [NetBSD](NetBSD). A Linux result is not evidence for a BSD binary.

## What a passing run means

A passing run means the tests executed on that host, with that compiler, Qt
version, PostgreSQL version, and profile, passed. It does not prove:

- that a different platform builds or runs;
- that a skipped integration test passed;
- that the security model has no flaws;
- that the pharmacokinetic model matches a real patient.

Record the exact command, host, profile, and output when reporting a test result.

## Related pages

- [Building](Building)
- [Developers](Developers)
- [Security Researchers](Security-Researchers)
- [Troubleshooting](Troubleshooting)
