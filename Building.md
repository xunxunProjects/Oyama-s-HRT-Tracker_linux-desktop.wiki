# Building from source

These instructions build Oyama's HRT Tracker 0.6.0 on Linux, FreeBSD, or
OpenBSD. Build natively on the target platform; a Linux binary is not evidence
that a BSD build works. NetBSD is not shipped for 0.6.0 but the source tree
still supports it; see [NetBSD](NetBSD).

> **Do not contact the developer for support. Read the man pages, the
> documentation in `docs/`, and the GitHub wiki first; only open a GitHub issue
> if those do not answer your question.** See [Support](Support).

## Requirements

| Dependency | Version | Purpose |
| --- | --- | --- |
| CMake | 3.21+ | Configure and build |
| Ninja | current release | Recommended generator |
| C compiler | C99 | Pharmacokinetic core |
| C++ compiler | C++11-compatible sources; default build requests C++20 | Desktop app and storage |
| PostgreSQL | 14+ (server and libpq) | Database and integration tests |
| libsodium | 1.0.18+ | Vault cryptography |
| nlohmann/json | 3.11+ | Storage and backup JSON |
| Qt | 6.4+ with Core, Qml, Quick, QuickControls2 | Desktop shell (optional) |

The default CMake configuration sets `CMAKE_CXX_STANDARD` to 20 and keeps a
C++11 compatibility layer under `include/oyama/compat/`. The tree also builds a
C++11 compile check (`storage_cxx11_compile`) and `compat_test`; 0.6.0 describes
C++11 as its compatibility baseline. Qt 5.15.2 is an optional compatibility
build, not the default.

Package names for each platform are in [Dependencies](Dependencies). If Qt is
missing, the desktop shell is skipped automatically.

## Quick build

```sh
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build -j2
ctest --test-dir build --output-on-failure
```

Install the CLI, application, manual pages, and migrations:

```sh
sudo cmake --install build --prefix /usr/local
```

Run the desktop application:

```sh
./build/oyama-hrt-app
```

The CLI uses the database configured by `oyama-hrt-cli db setup`. See
[Usage](Usage) for first-run setup.

## Real CMake options

| Option | Values | Default | Effect |
| --- | --- | --- | --- |
| `OYAMA_SECURITY_PROFILE` | `off`, `standard`, `full` | `standard` | Selects optional hardening modules |
| `OYAMA_BUILD_QT_SHELL` | `ON`, `OFF` | `ON` | Build the Qt/QML desktop shell |
| `OYAMA_QT_MAJOR` | `6`, `5` | `6` | Qt 6.4+ default or Qt 5.15.2 compatibility |
| `OYAMA_THIRD_PARTY` | `system`, `vendored` | `system` | Use system packages or the pinned vendored prefix |
| `OYAMA_BUILD_COMPARE_TOOLS` | `ON`, `OFF` | `ON` | Build the upstream comparison dumper; in this tree the full-profile `oyama-keyd` target is defined in the same block |
| `CMAKE_BUILD_TYPE` | `Debug`, `Release`, etc. | empty | Build type |
| `CMAKE_INSTALL_PREFIX` | path | platform default | Install prefix |

Examples:

```sh
# CLI and storage only; no Qt dependency.
cmake -S . -B build-cli -G Ninja \
  -DOYAMA_BUILD_QT_SHELL=OFF \
  -DCMAKE_BUILD_TYPE=Release
cmake --build build-cli

# Full security profile with the Qt shell.
cmake -S . -B build-full -G Ninja \
  -DOYAMA_SECURITY_PROFILE=full \
  -DCMAKE_BUILD_TYPE=Release
cmake --build build-full

# Qt 5.15.2 compatibility build.
cmake -S . -B build-qt5 -G Ninja \
  -DOYAMA_QT_MAJOR=5 \
  -DCMAKE_BUILD_TYPE=Release
cmake --build build-qt5
```

Do not pass `OYAMA_SECURITY_MODE` directly. It is derived from
`OYAMA_SECURITY_PROFILE`; `off` sets it to `OFF`, and `standard`/`full` set it
to `ON`. A stale cache entry is ignored.

Keep `OYAMA_BUILD_COMPARE_TOOLS=ON` when building the `full` profile. In this
tree the `oyama-keyd` target is defined inside that option's block, so turning
the comparison tools off also omits the key daemon. The release `full` archives
contain `oyama-keyd`.

## Makefile wrapper

The portable top-level `Makefile` wraps the CMake build:

```sh
make                  # configure + Release build, standard profile
make SECURITY=0       # off profile
make test             # build, then run CTest
make test-both        # build and test standard and off
sudo make install     # install under /usr/local
make PREFIX=/opt/oyama-hrt
make package PACKAGE=dist/oyama-hrt-linux-amd64-standard.tar.gz
make clean
```

`make package` stages the install under `DESTDIR` and writes a gzip tarball. It
does not sign the result; the release signing process is separate.

## Vendored third-party build

The default build uses system packages. To build the large dependencies from
the pinned sources instead:

```sh
scripts/bootstrap-third-party.sh           # online; verifies every SHA-256
scripts/bootstrap-third-party.sh --offline # from third_party/cache
scripts/verify-third-party.sh
cmake -S . -B build-vendored -G Ninja \
  -DOYAMA_THIRD_PARTY=vendored \
  -DCMAKE_BUILD_TYPE=Release
cmake --build build-vendored
```

Pinned versions in `third_party/versions.cmake`:

| Dependency | Version |
| --- | --- |
| Qt 6 | 6.4.3 |
| Qt 5 | 5.15.2 (KDE patch collection) |
| PostgreSQL | 14.18 |
| libsodium | 1.0.20 |
| nlohmann/json | 3.11.3 |
| Xen | 4.17.5 |

The vendored prefix is `third_party/prefix` and is not committed.
`OYAMA_THIRD_PARTY=system` remains the default for distribution packaging. The
bootstrap script never runs `sudo`, never installs into `/usr`, and never
contacts the network after the download step. `--with-xen` adds the Xen build
for the `full` profile. The generated CycloneDX SBOM is
`third_party/sbom.json`.

## Migrations and install layout

Migrations are looked up in this order:

1. `OYAMA_MIGRATIONS_DIR`
2. the source-tree path recorded at build time
3. `share/oyama-hrt/migrations` under the install prefix
4. `storage/migrations` relative to the current directory

For a relocated release directory, set the variable explicitly:

```sh
export OYAMA_MIGRATIONS_DIR="$PWD/share/oyama-hrt/migrations"
```

## Platform notes

- **Linux:** the default `standard` build is the ordinary desktop build. Qt 6.4+
  is required for the shell; use `-DOYAMA_BUILD_QT_SHELL=OFF` for a CLI-only
  build.
- **FreeBSD:** install the native Qt 6, libpq, PostgreSQL, libsodium, and
  nlohmann/json packages. A Plasma X11 session also needs `plasma6-kwin-x11`.
- **OpenBSD:** build natively. The CMake OpenBSD block adds
  `/usr/local/include` to the header search path. `pkg_add` accepts package
  names, not ports paths.
- **NetBSD:** package names and semaphore limits are in [NetBSD](NetBSD).

## Verify the build

```sh
./build/oyama-hrt-cli version --verbose
./build/oyama-hrt-cli --help
ctest --test-dir build --output-on-failure
```

`version --verbose` must report `oyama-hrt-cli 0.6.0` and the profile you
selected. If integration tests skip with exit code 77, PostgreSQL server tools
were not found; set `PG_BINDIR` or install the server packages. See
[Testing](Testing).

The Qt shell has a headless smoke check:

```sh
QT_QPA_PLATFORM=offscreen QT_QUICK_BACKEND=software \
  ./build/oyama-hrt-app --self-test
```

## Packaging a release

A release archive is flat and contains `oyama-hrt-cli`, `oyama-hrt-app`,
`oyama-hrt-cli.1`, and `oyama-hrt-app.1`; `full` also contains `oyama-keyd`.
The official release process builds each platform natively, signs every file
with a detached ASCII-armoured signature under `sigs/`, and records ten entries
in `SHA512SUMS`. See [Verification](Verification) for the consumer side.

## Related pages

- [Dependencies](Dependencies)
- [Testing](Testing)
- [Installation](Installation)
- [NetBSD](NetBSD)
- [Developers](Developers)
