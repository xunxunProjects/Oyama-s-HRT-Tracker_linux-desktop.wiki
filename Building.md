# Building from source

This page describes version `0.5.0`.

## Requirements

- CMake 3.21 or newer;
- Ninja or another CMake generator;
- C99 and C++20 compilers;
- libpq 14 or newer;
- libsodium 1.0.18 or newer;
- nlohmann/json 3.11 or newer;
- PostgreSQL server 14 or newer for the database and integration tests;
- Qt 6.4 or newer: Core, Qml, Quick, QuickControls2;
- Bash 4 or newer for the integration test scripts.

If Qt is absent, the desktop shell is skipped. You can also disable it
explicitly:

```sh
-DOYAMA_BUILD_QT_SHELL=OFF
```

## Linux

```sh
cmake -S . -B build-release -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DOYAMA_BUILD_QT_SHELL=ON

cmake --build build-release -j"$(nproc)"
ctest --test-dir build-release --output-on-failure
```

Install to a custom prefix:

```sh
cmake -S . -B build-release -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DOYAMA_BUILD_QT_SHELL=ON \
  -DCMAKE_INSTALL_PREFIX="$HOME/oyama-hrt-dist"

cmake --build build-release -j"$(nproc)"
cmake --install build-release
```

The installed layout is:

```text
$HOME/oyama-hrt-dist/bin/oyama-hrt-app
$HOME/oyama-hrt-dist/bin/oyama-hrt-cli
$HOME/oyama-hrt-dist/share/oyama-hrt/migrations/
```

## FreeBSD

Tested on FreeBSD 15.1 with Qt 6.11, CMake 3.31, Ninja 1.13, and PostgreSQL 18:

```sh
pkg install cmake ninja git-lite libpq libsodium nlohmann-json \
  postgresql18-server qt6-base qt6-declarative noto-sc bash

cmake -S . -B build -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DOYAMA_BUILD_QT_SHELL=ON
cmake --build build -j2
ctest --test-dir build --output-on-failure
```

Plasma X11 also needs `plasma6-kwin-x11`; `plasma6-kwin` alone provides only a
Wayland compositor.

## OpenBSD

Tested on OpenBSD 8.0 with Qt 6.11, CMake 4.3, Ninja 1.11, and PostgreSQL 18:

```sh
doas pkg_add cmake ninja libsodium nlohmann-json \
  postgresql-client postgresql-server \
  qt6-qtbase qt6-qtdeclarative noto-cjk bash
```

The source tree includes a portable `Makefile` wrapper:

```sh
cd oyama-0.5.0
make            # Release, CMake + Ninja, 2 jobs
make JOBS=4     # use more cores
make test       # build, then run CTest
```

`pkg_add` accepts package names only, not ports paths. The OpenBSD CMake block
adds `/usr/local/include` to the header search path automatically; older source
trees that fail on `nlohmann/json.hpp` need
`-DCMAKE_CXX_FLAGS="-I/usr/local/include"`. Bash is only required for the
integration test scripts.

## PostgreSQL tests

Integration tests start a temporary PostgreSQL cluster. If `initdb` and
`pg_ctl` are not on `PATH`:

```sh
PG_BINDIR=/path/to/postgres/bin \
  ctest --test-dir build --output-on-failure
```

Run a single test:

```sh
PG_BINDIR=/path/to/postgres/bin \
  ctest --test-dir build -R vault_repository_integration \
  --output-on-failure
```

The suite covers vault crypto, record CRUD, setup/unlock, shutdown and tamper
handling, codecs, repositories, legacy migration, promotion, encrypted backups,
CLI, QML, and the application controller. A skipped integration test reports
exit code 77.

## Sanitizers

```sh
cmake -S . -B build-asan -G Ninja \
  -DCMAKE_BUILD_TYPE=Debug \
  -DOYAMA_BUILD_QT_SHELL=ON \
  -DCMAKE_C_FLAGS="-fsanitize=address,undefined -fno-omit-frame-pointer" \
  -DCMAKE_CXX_FLAGS="-fsanitize=address,undefined -fno-omit-frame-pointer" \
  -DCMAKE_EXE_LINKER_FLAGS="-fsanitize=address,undefined"

cmake --build build-asan -j"$(nproc)"
PG_BINDIR=/path/to/postgres/bin \
  ctest --test-dir build-asan --output-on-failure
```

On a headless host, fontconfig can report process-global leaks from
`libfontconfig.so`; use a local LSan suppression if necessary, but do not ignore
reports that contain project frames.

## Qt/QML checks

```sh
QT_QPA_PLATFORM=offscreen QT_QUICK_BACKEND=software \
  ./build-release/oyama-hrt-app --self-test
```

If `qmltestrunner` is available, CMake registers `qml_components`; running
CTest covers it.

## Screenshots

```sh
QT_QPA_PLATFORM=offscreen QT_QUICK_BACKEND=software \
  ./build-release/oyama-hrt-app \
  --screenshot /tmp/overview.png --page overview
```

`--page` accepts `overview`, `add`, `history`, and `settings`.

```sh
./app/tests/capture_ui.sh build-release/oyama-hrt-app
```

The batch output is written to `build-release/screenshots/`.

## Release checklist

- [ ] Full CTest suite passes; integration tests were not skipped silently.
- [ ] ASan/UBSan suite passes, or every project-frame report is explained.
- [ ] `oyama-hrt-app --self-test` exits 0.
- [ ] `qmllint` has no errors; singleton warnings are reviewed.
- [ ] Light and dark themes were sampled in every supported language.
- [ ] Persian RTL layout and glyphs were checked.
- [ ] FreeBSD was rebuilt and tested if the change touches platform code.
- [ ] OpenBSD was rebuilt and tested if the change touches platform code.
- [ ] The Linux AppImage, FreeBSD tarball, and OpenBSD tarball pass their smoke tests.
- [ ] `SHA512SUMS` and the detached PGP signatures are generated after the final binaries are built.
- [ ] `ldd` confirms Qt and libpq are present on the target.
