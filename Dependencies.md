# Dependencies

This page lists the build and runtime dependencies for 0.6.0. Package names
change between releases; verify them with the platform's package manager. The
commands below are known-good starting points, not a guarantee for every
repository snapshot.

> **Do not contact the developer for support. Read the man pages, the
> documentation in `docs/`, and the GitHub wiki first; only open a GitHub issue
> if those do not answer your question.** See [Support](Support).

## Common requirements

| Dependency | Version | Purpose |
| --- | --- | --- |
| CMake | 3.21+ | Configure and build |
| Ninja | current release | Default Makefile generator |
| C compiler | C99 | PK core and security modules |
| C++ compiler | C++11-compatible; default build requests C++20 | Desktop app and storage |
| PostgreSQL | 14+ | Database server and libpq |
| libsodium | 1.0.18+ | Vault encryption (Argon2id, AES-GCM, XChaCha20-Poly1305) |
| nlohmann/json | 3.11+ | Storage and backup JSON parsing |
| Bash | 4+ | Integration test scripts only |
| Qt | 6.4+ | Core, Qml, Quick, QuickControls2 |

`initdb`, `pg_ctl`, and `postgres` are needed for the application-managed local
cluster and for integration tests. If they are not on `PATH`, pass the server
binary directory explicitly:

```sh
make test PG_BINDIR=/usr/local/pgsql/bin
```

If Qt is missing, the desktop shell is skipped automatically. To build only the
CLI and storage:

```sh
cmake -S . -B build -DOYAMA_BUILD_QT_SHELL=OFF
```

The source keeps a C++11 compatibility baseline and a C++11 compile check. The
default CMake configuration requests C++20.

## Package names

### Gentoo

```sh
sudo emerge --ask dev-build/cmake dev-build/ninja dev-db/postgresql \
  dev-qt/qtbase:6 dev-qt/qtdeclarative:6
```

### Arch Linux

```sh
sudo pacman -S --needed cmake ninja postgresql postgresql-libs \
  qt6-base qt6-declarative
```

### Debian / Ubuntu

```sh
sudo apt install cmake ninja-build build-essential libpq-dev \
  libsodium-dev nlohmann-json3-dev postgresql \
  qt6-base-dev qt6-declarative-dev
```

### FreeBSD

```sh
sudo pkg install cmake ninja git-lite libsodium nlohmann-json \
  postgresql18-client postgresql18-server \
  qt6-base qt6-declarative noto-sc bash
```

`noto-sc` provides the Simplified Chinese UI font. A Plasma X11 session also
needs `plasma6-kwin-x11`; `plasma6-kwin` alone provides only the Wayland
compositor on FreeBSD.

### OpenBSD

```sh
doas pkg_add cmake ninja libsodium nlohmann-json \
  postgresql-client postgresql-server \
  qt6-qtbase qt6-qtdeclarative noto-cjk bash
```

OpenBSD package names vary by release and repository. Build natively on an
OpenBSD host or VM; do not run PostgreSQL test clusters as root.

`pkg_add` accepts package names, not ports paths. Use `pkg_add nlohmann-json`,
not `pkg_add textproc/nlohmann-json`.

OpenBSD's base clang does not add `/usr/local/include` to the header search
path. The project adds it in its OpenBSD CMake block, so the command above works
as written. If you configure an older checkout and see `nlohmann/json.hpp` not
found, add `-DCMAKE_CXX_FLAGS="-I/usr/local/include"`.

### NetBSD

NetBSD is not built for 0.6.0, but the source tree still supports it. See
[NetBSD](NetBSD) for the current notice and source-build steps.

```sh
su -
export PKG_PATH=https://cdn.NetBSD.org/pub/pkgsrc/packages/NetBSD/x86_64/11.0_2026Q3/All
pkg_add cmake ninja-build pkgconf libsodium nlohmann-json \
  postgresql18-client postgresql18-server \
  qt6-qtbase qt6-qtdeclarative noto-cjk-fonts bash
```

The pkgsrc repository path is release-specific. The example is for NetBSD 11.0;
use the matching `11.0_YYYYQn` directory for another release. NetBSD package
archives use `.tgz` names but are XZ-compressed.

Do not build or test as root: `initdb` refuses to run with root privileges. The
integration suite starts several PostgreSQL clusters at once. Raise the SysV
semaphore limits before running `make test`, and persist them in
`/etc/sysctl.conf` if the VM will run the suite repeatedly:

```sh
sysctl -w kern.ipc.semmni=128
sysctl -w kern.ipc.semmns=1024
sysctl -w kern.ipc.semmnu=256
```

## Pinned versions for vendored builds

`third_party/versions.cmake` pins the large dependencies by version and
SHA-256:

| Dependency | Version |
| --- | --- |
| Qt 6 | 6.4.3 |
| Qt 5 | 5.15.2 (KDE patch collection) |
| PostgreSQL | 14.18 |
| libsodium | 1.0.20 |
| nlohmann/json | 3.11.3 |
| Xen | 4.17.5 |

Build them with:

```sh
scripts/bootstrap-third-party.sh
scripts/bootstrap-third-party.sh --offline
scripts/verify-third-party.sh
cmake -S . -B build-vendored -G Ninja \
  -DOYAMA_THIRD_PARTY=vendored \
  -DCMAKE_BUILD_TYPE=Release
```

The vendored prefix is `third_party/prefix` and is not committed. The default
`OYAMA_THIRD_PARTY=system` uses distribution packages. The bootstrap script
never runs `sudo`, never installs into `/usr`, and never contacts the network
after the download step. `--with-xen` adds Xen for the `full` profile.

## Runtime requirements

- **Linux:** glibc, Qt runtime libraries, libpq 14+, and a local PostgreSQL
  server.
- **FreeBSD:** FreeBSD 15.x, Qt 6, libpq, PostgreSQL, and an X11 window manager
  for the desktop shell.
- **OpenBSD:** Qt 6, libpq, and PostgreSQL from the native package set.
- **NetBSD:** NetBSD 11.0, Qt 6, libpq 14+, PostgreSQL 18 server and client from
  pkgsrc, and an X11 window manager for the desktop shell (source build only for
  0.6.0).

The application is local-only: no account system, telemetry, or cloud sync. The
managed cluster listens only on a Unix socket and does not open a TCP port.

## Migration lookup

Migrations are located in this order:

1. `OYAMA_MIGRATIONS_DIR`
2. the source-tree path recorded at build time
3. `share/oyama-hrt/migrations` under the install prefix
4. `storage/migrations` relative to the current directory

For a relocatable release directory:

```sh
export OYAMA_MIGRATIONS_DIR="$PWD/share/oyama-hrt/migrations"
```

## Related pages

- [Building](Building)
- [Installation](Installation)
- [NetBSD](NetBSD)
- [Testing](Testing)
