# Installation

This page describes version `0.5.0` of the Linux/BSD desktop application.

## Release archive

A release archive contains:

```text
bin/oyama-hrt-app
bin/oyama-hrt-cli
bin/freebsd/oyama-hrt-app
bin/freebsd/oyama-hrt-cli
share/oyama-hrt/migrations/
SHA512SUMS
MD5SUMS
```

The Linux and FreeBSD builds are separate dynamic executables. They are not
AppImage bundles and cannot be moved between the two operating systems.

Verify the checksums before running a downloaded binary:

```sh
sha512sum -c SHA512SUMS
md5sum -c MD5SUMS
chmod +x bin/oyama-hrt-app bin/oyama-hrt-cli
```

### Runtime dependencies

Linux:

- x86_64 Linux with glibc;
- Qt 6.4 or newer: Core, Qml, Quick, QuickControls2, Network, OpenGL;
- libpq 14 or newer;
- libsodium;
- PostgreSQL server 14 or newer for a managed cluster.

FreeBSD:

- FreeBSD 15.x on x86_64;
- Qt 6.4 or newer, including the QML/Quick runtime;
- libpq 14 or newer;
- libsodium;
- PostgreSQL server 14 or newer;
- `plasma6-kwin-x11` for a Plasma X11 session.

Check missing shared libraries with `ldd ./bin/oyama-hrt-app` (or
`ldd ./bin/freebsd/oyama-hrt-app`).

## Migration files

The application searches for migrations in this order:

1. `OYAMA_MIGRATIONS_DIR`;
2. the source-tree path recorded at build time;
3. `share/oyama-hrt/migrations` under the install prefix;
4. `storage/migrations` relative to the current directory.

For a release archive, set it explicitly:

```sh
export OYAMA_MIGRATIONS_DIR="$PWD/share/oyama-hrt/migrations"
```

## First run

1. Initialise the database:

```sh
./bin/oyama-hrt-cli db setup
```

The setup wizard offers an existing local PostgreSQL server or an
application-managed cluster. The application connects only through a Unix
socket, opens no TCP port, and does not store a database password.

2. Start the application:

```sh
./bin/oyama-hrt-app
```

3. On the vault setup screen, write down the seven-word recovery phrase. It is
   displayed once. The application asks you to confirm three randomly chosen
   words and to acknowledge that there is no recovery service.

The phrase is the only way to decrypt the vault. Do not store it in a shell
history, an environment variable, a screenshot, or a password manager unless
you have made a deliberate, offline decision to do so. There is no escrow and
no back door.

Common checks:

```sh
./bin/oyama-hrt-cli db cluster-status
./bin/oyama-hrt-cli db ping
./bin/oyama-hrt-cli db status
./bin/oyama-hrt-cli vault status
```

## Configuration

The configuration file is:

```text
$XDG_CONFIG_HOME/oyama-hrt/config
```

If `XDG_CONFIG_HOME` is unset, the default is
`~/.config/oyama-hrt/config`, mode `0600`. The managed data directory is
`$XDG_DATA_HOME/oyama-hrt/pgdata`, mode `0700`, and the socket directory is
under `$XDG_RUNTIME_DIR/oyama-hrt` when available.

The managed cluster keeps running when the application exits. Stop it with:

```sh
./bin/oyama-hrt-cli db stop
```

## Upgrading from a plaintext release

The first managed start detects legacy plaintext data before applying the vault
schema. If the data is in a managed cluster, the application asks for a new
recovery phrase and migrates it into an encrypted target. The old directory is
kept as `<data_dir>-plaintext-<UTC timestamp>` after verification.

If the backend is an existing server, automatic migration is refused. Export
the old JSON with the previous binary and import it into a new vault:

```sh
./bin/oyama-hrt-cli backup import old.json --plaintext --phrase-stdin
```

Deleting the old plaintext directory is not guaranteed erasure on SSDs,
copy-on-write filesystems, snapshots, RAID, or backups. Full-disk encryption
and destruction of the old medium are the only reliable remedies.

## FreeBSD notes

FreeBSD 15.x with Qt 6.4+ has been built and tested. Plasma X11 needs
`plasma6-kwin-x11`; `plasma6-kwin` alone provides only a Wayland compositor.
For Chinese text, install `noto-sc` (Noto Sans CJK SC). The bundled Inter and
Vazirmatn fonts cover English, Russian, and Persian.

Wayland support depends on the Qt and compositor versions; X11 is the
recommended FreeBSD session for this release.
