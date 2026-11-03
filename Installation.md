# Installation

This page describes the prebuilt 0.6.0 archives for Linux, FreeBSD, and
OpenBSD. To build from source instead, see [Building](Building). For package
names and runtime libraries, see [Dependencies](Dependencies).

> **Do not contact the developer for support. Read the man pages, the
> documentation in `docs/`, and the GitHub wiki first; only open a GitHub issue
> if those do not answer your question.** See [Support](Support).

## What 0.6.0 ships

The release contains **nine platform archives** and one source tarball:

| Platform | Architecture | Archive pattern |
| --- | --- | --- |
| Linux | x86-64 / amd64 | `oyama-hrt-tracker-0.6.0-linux-amd64-<profile>.tar.gz` |
| FreeBSD | amd64 | `oyama-hrt-tracker-0.6.0-freebsd-amd64-<profile>.tar.gz` |
| OpenBSD | amd64 | `oyama-hrt-tracker-0.6.0-openbsd-amd64-<profile>.tar.gz` |

`<profile>` is `off`, `standard`, or `full`. `standard` is the default and the
right choice for most users.

NetBSD is **not built for 0.6.0**. See [NetBSD](NetBSD) for the reason and the
source-build path.

Download from the
[0.6.0 release page](https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop/releases/tag/v0.6.0).
The release also publishes:

- `oyama-hrt-tracker-0.6.0.tar.gz` — the source tree used to build every binary.
- `SHA512SUMS` — ten SHA-512 entries: nine archives and the source tarball.
- Inside the bundle, `sigs/` — per-file ASCII-armoured detached signatures
  mirroring the release tree.
- `oyama-hrt-tracker-0.6.0-release.tar.gz` — a single bundle containing the
  complete release directory, including `README.md`, `VERIFYING.md`,
  `NOTICE-NetBSD.md`, and `RELEASE-NOTES-0.6.0.md`.
- `VERIFYING.md`, `NOTICE-NetBSD.md`, and `RELEASE-NOTES-0.6.0.md` are also
  attached as individual release assets.

Do not install a binary that you have not verified. The exact commands are in
[Verification](Verification).

## What is inside an archive

Every archive is flat: extracting it creates the files directly in the current
directory. `off` and `standard` contain:

```text
oyama-hrt-cli
oyama-hrt-app
oyama-hrt-cli.1
oyama-hrt-app.1
```

`full` contains the same four files plus:

```text
oyama-keyd
```

`oyama-keyd` is the reference key-guest daemon. It is only present in `full`.
A normal desktop installation does not need to run it; the Xen deployment in
`deploy/xen/` is optional and only relevant if you are building that topology.

## Install a release archive

1. Download the archive for your platform and profile.
2. Verify it as described in [Verification](Verification).
3. Extract it in an empty directory:

   ```sh
   mkdir oyama-0.6.0
   cd oyama-0.6.0
   tar xzf ../oyama-hrt-tracker-0.6.0-linux-amd64-standard.tar.gz
   ```

4. Install the binaries and manual pages:

   ```sh
   sudo install -m 0755 oyama-hrt-cli /usr/local/bin/
   sudo install -m 0755 oyama-hrt-app /usr/local/bin/
   sudo install -m 0644 oyama-hrt-cli.1 oyama-hrt-app.1 /usr/local/share/man/man1/
   ```

5. For a `full` archive only, install the key daemon if you are deploying the
   reference key-guest topology:

   ```sh
   sudo install -m 0755 oyama-keyd /usr/local/bin/
   ```

6. Confirm the binary and profile:

   ```sh
   oyama-hrt-cli version --verbose
   ```

   Expected first line: `oyama-hrt-cli 0.6.0`. The second line reports
   `security-profile: off`, `standard`, or `full` and must match the archive you
   installed.

If you install to a different prefix, adjust `PATH` and `MANPATH`, or run the
binaries directly from the extracted directory.

## Runtime requirements

The binaries are native builds and are **not interchangeable** between Linux,
FreeBSD, and OpenBSD. Each platform needs its own matching runtime packages.

- **Linux:** glibc, Qt runtime libraries, libpq 14+, and a local PostgreSQL
  server.
- **FreeBSD:** Qt 6, libpq, PostgreSQL, and an X11 session for the desktop
  shell.
- **OpenBSD:** Qt 6, libpq, and PostgreSQL from the native package set.

The Qt shell needs Qt 6.4+ with Core, Qml, Quick, and QuickControls2. A Qt
5.15.2 compatibility build is possible from source but is not the default.
PostgreSQL server 14+ is required for the database and for the integration
tests. `initdb`, `pg_ctl`, and `postgres` must be on `PATH` or supplied with
`--pg-bin-dir` if you use an application-managed cluster.

The exact package names and platform notes are in [Dependencies](Dependencies).

## First run

The desktop application reads the same configuration as the CLI. Configure the
database first:

```sh
# Interactive: choose an existing local server or a managed cluster.
oyama-hrt-cli db setup
```

For scripts, select a backend explicitly:

```sh
# Existing local PostgreSQL server.
oyama-hrt-cli --socket-dir /run/postgresql db setup --existing --yes

# Application-managed cluster.
oyama-hrt-cli db setup --managed --yes
```

Then create the encrypted vault:

```sh
oyama-hrt-cli vault setup
```

The interactive setup generates a 24-word BIP39 recovery phrase, prints it
once, and asks you to re-enter three positions. Write it on paper and keep it
offline. There is no password reset, recovery key, escrow, or back door.

Start the application:

```sh
oyama-hrt-app
```

If the vault does not exist yet, the application shows the vault setup gate.
If the database is not configured, it asks you to run `oyama-hrt-cli db setup`.

## Choosing a profile

| Profile | Use it when |
| --- | --- |
| `off` | You are debugging or testing and accept that optional hardening is absent. |
| `standard` | Normal personal use. This is the default. |
| `full` | You want the panic lock, capture guard, and `oyama-keyd` reference deployment. |

`full` includes best-effort features, not guarantees. Read [Security](Security)
before relying on them.

## Upgrading from 0.5.x

1. Export an encrypted backup with the old binary and confirm that the phrase
   opens it.
2. Install the 0.6.0 archive for the same platform and profile.
3. Run `oyama-hrt-cli version --verbose` and confirm `0.6.0` plus the expected
   profile.
4. Open the application and unlock with the existing phrase.

Existing vaults keep their original recovery phrase. The BIP39 change applies
to new vaults; `vault change-phrase` may upgrade a vault, but no migration is
forced. There is no storage-format break in 0.6.0.

## Uninstall

Remove the installed binaries and manual pages. The database and configuration
are separate:

- configuration: `$XDG_CONFIG_HOME/oyama-hrt/config`, default
  `~/.config/oyama-hrt/config`;
- managed cluster: `$XDG_DATA_HOME/oyama-hrt/pgdata`, default
  `~/.local/share/oyama-hrt/pgdata`.

Deleting those directories destroys the local data. It is not guaranteed
erasure on SSDs, copy-on-write filesystems, snapshots, or backups. Keep the
recovery phrase only if you still have an encrypted backup you may need.

## Related pages

- [Verification](Verification)
- [Building](Building)
- [Dependencies](Dependencies)
- [Usage](Usage)
- [Troubleshooting](Troubleshooting)
- [NetBSD](NetBSD)
