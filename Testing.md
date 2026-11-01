# Testing

This page describes the test suite in version `0.5.1`.

## Build and run

```sh
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug
cmake --build build -j"$(nproc)"
PG_BINDIR=/path/to/postgres/bin ctest --test-dir build --output-on-failure
```

If PostgreSQL server tools are not on `PATH`, integration tests return exit
code 77 (skip). A skipped integration test is not a pass.

## Test binaries

- `pk_smoke_test` — C99 PK model behaviour.
- `storage_test` — storage unit and integration checks.
- `vault_store_test`, `vault_codec_test`, `vault_repository_test` — vault
  crypto, codecs, and repositories.
- `legacy_migration_test`, `legacy_promotion_test` — migration state machine.
- `backup_crypto_test`, `backup_test` — encrypted and plaintext backups.
- `app_controller_test` — Qt controller scenarios.
- `qt_shell_smoke` — headless QML smoke test.

## Headless QML smoke test

```sh
QT_QPA_PLATFORM=offscreen QT_QUICK_BACKEND=software \
  ./build/oyama-hrt-app --self-test
```

## Sanitizers

```sh
cmake -S . -B build-asan -G Ninja -DCMAKE_BUILD_TYPE=Debug \
  -DCMAKE_C_FLAGS="-fsanitize=address,undefined -fno-omit-frame-pointer" \
  -DCMAKE_CXX_FLAGS="-fsanitize=address,undefined -fno-omit-frame-pointer" \
  -DCMAKE_EXE_LINKER_FLAGS="-fsanitize=address,undefined"
cmake --build build-asan -j"$(nproc)"
PG_BINDIR=/path/to/postgres/bin \
  ctest --test-dir build-asan --output-on-failure
```

Fontconfig can report process-global leaks; do not ignore reports that contain
project frames.

## Screenshots

```sh
QT_QPA_PLATFORM=offscreen QT_QUICK_BACKEND=software \
  ./build/oyama-hrt-app --screenshot /tmp/overview.png --page overview
```

`--page` accepts `overview`, `add`, `history`, and `settings`.

## PK comparison

See `tools/compare/README.md`. The last verified run compared 413,323 fields
across 36 scenarios with a maximum relative error of about 1.1e-15.

## Related pages

- [Building](Building)
- [Developers](Developers)
- [Security-Researchers](Security-Researchers)