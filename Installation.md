# Installation

This page describes version `0.5.0` of the Linux/BSD desktop application.

## Release downloads

The release page is:

<https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop/releases/tag/v0.5.0>

It provides:

```text
oyama-hrt-tracker-0.5.0-linux-x86_64.AppImage
oyama-hrt-tracker-0.5.0-freebsd-amd64.tar.gz
oyama-hrt-tracker-0.5.0-openbsd-amd64.tar.gz
oyama-hrt-0.5.0-src.tar.gz
BUILD-INFO.txt
SHA512SUMS
public.asc
*.sig
```

The FreeBSD and OpenBSD archives contain a platform directory with:

```text
bin/oyama-hrt-app
bin/oyama-hrt-cli
share/oyama-hrt/migrations/
LICENSE
README.md
SECURITY.md
THIRD_PARTY_NOTICES.md
ldd.txt
runtime.txt
```

Linux is distributed as an AppImage. FreeBSD and OpenBSD are dynamically
linked tarballs and cannot be moved between operating systems.

## Verify the download

Download `public.asc`, `SHA512SUMS`, `SHA512SUMS.sig`, and the artifacts you
want into one directory. Then verify the checksum manifest and its signature:

```sh
gpg --import public.asc
gpg --verify SHA512SUMS.sig SHA512SUMS
sha512sum -c SHA512SUMS     # Linux
sha512 -c SHA512SUMS        # FreeBSD / OpenBSD
```

Signing key fingerprint:

```text
D8673DAE5E8222E597564DC20BAE60175E7820DB
xunxunProjects (GPG signing key for xunxunProjects) <project@mahiro.uk>
```

The individual artifacts also have detached PGP signatures, for example:

```sh
gpg --verify oyama-hrt-tracker-0.5.0-linux-x86_64.AppImage.sig \
  oyama-hrt-tracker-0.5.0-linux-x86_64.AppImage
```

`SHA512SUMS` covers the release artifacts, not `public.asc` or the `.sig`
files themselves.

## Runtime dependencies

### Linux AppImage

- x86_64 Linux with glibc 2.35 or newer and libstdc++ 3.4.30 or newer;
- X11/EGL/OpenGL and fontconfig from the host;
- PostgreSQL server 14 or newer for a managed cluster.

The AppImage bundles Qt 6, the QML modules, libpq, libsodium, harfbuzz, and
freetype. Make it executable and run it:

```sh
chmod +x oyama-hrt-tracker-0.5.0-linux-x86_64.AppImage
./oyama-hrt-tracker-0.5.0-linux-x86_64.AppImage
```

The AppImage also dispatches CLI commands through `--cli`:

```sh
./oyama-hrt-tracker-0.5.0-linux-x86_64.AppImage --cli version
```

### FreeBSD

- FreeBSD 15.x on x86_64;
- Qt 6.4 or newer, including the QML/Quick runtime;
- libpq 14 or newer;
- libsodium 1.0.18 or newer;
- PostgreSQL server 14 or newer;
- `plasma6-kwin-x11` for a Plasma X11 session;
- `noto-sc` for Simplified Chinese text.

### OpenBSD

- OpenBSD 8.0 on x86_64;
- Qt 6.4 or newer, including the QML/Quick runtime;
- libpq 14 or newer;
- libsodium 1.0.18 or newer;
- PostgreSQL server 14 or newer;
- `noto-cjk` for Chinese text;
- XFCE is the tested OpenBSD desktop session.

Check missing shared libraries with `ldd ./bin/oyama-hrt-app` after extracting
the FreeBSD or OpenBSD archive.

## Extract a BSD package

```sh
tar -xzf oyama-hrt-tracker-0.5.0-freebsd-amd64.tar.gz
cd freebsd
```

or, on OpenBSD:

```sh
tar -xzf oyama-hrt-tracker-0.5.0-openbsd-amd64.tar.gz
cd openbsd
```

Set the migration directory for a tarball run:

```sh
export OYAMA_MIGRATIONS_DIR="$PWD/share/oyama-hrt/migrations"
```

The AppImage sets its own migration directory automatically.

## Migration files

The application searches for migrations in this order:

1. `OYAMA_MIGRATIONS_DIR`;
2. the source-tree path recorded at build time;
3. `share/oyama-hrt/migrations` under the install prefix;
4. `storage/migrations` relative to the current directory.

## First run

1. Initialise the database:

```sh
./bin/oyama-hrt-cli db setup
```

For the AppImage:

```sh
./oyama-hrt-tracker-0.5.0-linux-x86_64.AppImage --cli db setup
```

The setup wizard offers an existing local PostgreSQL server or an
application-managed cluster. The application connects only through a Unix
socket, opens no TCP port, and does not store a database password.

2. Start the application:

```sh
./bin/oyama-hrt-app
```

or run the AppImage directly.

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

For the AppImage, add `--cli` before the subcommand.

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

## BSD notes

FreeBSD 15.x with Qt 6.4+ has been built and tested. Plasma X11 needs
`plasma6-kwin-x11`; `plasma6-kwin` alone provides only a Wayland compositor.
For Chinese text, install `noto-sc`. The bundled Inter and Vazirmatn fonts cover
English, Russian, and Persian.

OpenBSD 8.0 with Qt 6.11 has been built and tested with 31/31 CTest passing.
XFCE is the tested session; install `noto-cjk` for Chinese text. The OpenBSD
package uses the system Qt, libpq, and libsodium libraries.

Wayland support depends on the Qt and compositor versions; X11 is the
recommended BSD session for this release.
