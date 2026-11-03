# Troubleshooting

> ## Read this before asking anyone
>
> **Do not contact the developer for support. Read the man pages, the
> documentation in `docs/`, and the GitHub wiki first; only open a GitHub issue
> if those do not answer your question.**
>
> The developer does not provide individual support, private troubleshooting,
> or data recovery. Start with `man oyama-hrt-cli`, `man oyama-hrt-app`, the
> [repository docs](https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop/tree/main/docs),
> this page, and [FAQ](FAQ). Only then open a GitHub issue with the information
> listed in [Support](Support). Security vulnerabilities go through
> [Security Reporting](Security-Reporting), never a public issue.

## First checks

```sh
oyama-hrt-cli version --verbose
oyama-hrt-cli db cluster-status
oyama-hrt-cli db ping
oyama-hrt-cli db status
```

The first command must report `oyama-hrt-cli 0.6.0` and your profile. If it
reports a different version, you are running a different binary or an old
install. Use `command -v oyama-hrt-cli` and `command -v oyama-hrt-app` to see
which files are being executed.

## The application says it has no database

Symptom: the shell loads but asks you to run `oyama-hrt-cli db setup`.

Cause: no configuration was found at
`$XDG_CONFIG_HOME/oyama-hrt/config` (default `~/.config/oyama-hrt/config`), or
the configured backend cannot be reached.

Fix:

```sh
oyama-hrt-cli db setup
```

Use `--existing` for a server you already run, or `--managed` for an
application-managed cluster. Check the result with `db cluster-status`.

## `no local PostgreSQL socket was found`

The CLI could not find a local server socket and the PostgreSQL server tools
were not available.

- If you already run PostgreSQL, pass the socket directory explicitly:
  `oyama-hrt-cli --socket-dir /run/postgresql db setup --existing`.
- If you want a managed cluster, install the PostgreSQL server package so that
  `initdb`, `pg_ctl`, and `postgres` are on `PATH`, or pass
  `--pg-bin-dir /path/to/postgres/bin`.
- The application never installs PostgreSQL packages automatically.

## `PostgreSQL server tools were not found`

`initdb`, `pg_ctl`, or `postgres` is missing from `PATH`. Install the server
package, or pass the binary directory:

```sh
oyama-hrt-cli --pg-bin-dir /usr/local/pgsql/bin db setup --managed --yes
```

Set `PG_BINDIR` as an alternative for tests and managed-cluster commands.

## The managed cluster will not start

```sh
oyama-hrt-cli db cluster-status
oyama-hrt-cli db stop
oyama-hrt-cli db start
```

Check that the data directory and socket directory are writable by your user.
The managed cluster lives under `$XDG_DATA_HOME/oyama-hrt/pgdata` (default
`~/.local/share/oyama-hrt/pgdata`) and listens on
`$XDG_RUNTIME_DIR/oyama-hrt` (fallback `$XDG_DATA_HOME/oyama-hrt/run`). It uses
peer authentication and does not open TCP.

Do not run the cluster or the tests as root; `initdb` refuses root.

## `vault is not initialized`

The database exists but no vault has been created. Run:

```sh
oyama-hrt-cli vault setup
```

Write down the 24-word phrase. There is no recovery service.

## `vault is locked; pass --phrase-stdin`

The command needs the vault phrase. Put the global option **before** the
command:

```sh
oyama-hrt-cli --phrase-stdin settings show
```

For interactive use:

```sh
read -r -s -p 'Vault phrase: ' VAULT_PHRASE; echo
printf '%s\n' "$VAULT_PHRASE" | oyama-hrt-cli --phrase-stdin settings show
unset VAULT_PHRASE
```

A phrase passed after `settings` or `doses` is not a global option and will be
rejected as an unknown option. `db migrate-vault`, `vault`, and `backup`
subcommands accept some phrase options after the subcommand, but the portable
form is before the command.

## The phrase is rejected

- Check word order, spelling, and whitespace. The parser normalizes whitespace
  and lowercases ASCII before validation.
- A new vault phrase is exactly 24 BIP39 words; 12 or 25 words are rejected.
- Existing vaults keep their original phrase. Do not assume an old vault uses
  BIP39.
- There is no phrase reset, hint, lockout bypass, or developer recovery. If the
  phrase is lost, the data is lost.

If you still have an encrypted backup and the phrase that opens it, restore from
that backup rather than repeatedly guessing. If you do not have either, stop and
treat the data as unrecoverable.

## Backup import says the file is not encrypted

Plaintext upstream JSON requires an explicit flag:

```sh
oyama-hrt-cli --phrase-stdin backup import old.json --plaintext
```

Encrypted `OYAMAEBK` files are auto-detected. `--dry-run` previews without
writing. A wrong phrase or tampered file is rejected before the database is
written.

## Backup import is blocked in one category

The merge validates each category independently. A blocked category leaves
local data untouched while other categories may still merge. Read the
`blocked`, `missing`, and `issue` lines in the preview. Quick doses, supplies,
and plan items have no upstream timestamps; an incoming ID that already exists
locally blocks that category rather than overwriting silently.

Run `backup preview` first and keep a fresh encrypted export before importing.

## `db migrate-vault` refuses to run

`db migrate-vault` only supports an application-managed cluster. For an existing
server, export with the old binary and import the JSON:

```sh
oyama-hrt-cli --phrase-stdin backup import old.json --plaintext
```

The command also refuses if the old cluster already contains a vault, if no
legacy plaintext data is found, or if the migration directory state needs
manual inspection. Do not delete anything until you have read the printed path
and warning.

After a successful migration, the old directory is renamed to
`<data_dir>-plaintext-<UTC timestamp>`. It is still plaintext. Deleting it is not
guaranteed erasure on SSDs, copy-on-write filesystems, snapshots, or backups.
`--purge-old <exact path>` requires `--yes` and only deletes that exact path.

## Build fails because Qt is missing

The Qt shell is optional. Build the CLI and storage without it:

```sh
cmake -S . -B build -G Ninja -DOYAMA_BUILD_QT_SHELL=OFF
```

For the shell, install Qt 6.4+ with Core, Qml, Quick, and QuickControls2. See
[Dependencies](Dependencies). A Qt 5.15.2 build requires
`-DOYAMA_QT_MAJOR=5` and the matching Qt 5 development packages.

## OpenBSD cannot find `nlohmann/json.hpp`

The OpenBSD CMake block adds `/usr/local/include` to the header search path.
If you configure an older checkout or a custom build, add:

```sh
-DCMAKE_CXX_FLAGS="-I/usr/local/include"
```

Use `pkg_add nlohmann-json`, not a ports path.

## Integration tests skip

Exit code `77` means the PostgreSQL server tools were unavailable. CTest
reports the test as skipped. Install the server package or set:

```sh
PG_BINDIR=/path/to/postgres/bin ctest --test-dir build --output-on-failure
```

Tests create throwaway clusters under `TMPDIR`. If a test reports stale state
such as `schema_migrations already exists` or `managed legacy data must start
uninitialized`, rerun with a clean `TMPDIR` and make sure `OYAMA_CONFIG_FILE` is
not exported with a stale value. Use `ctest --test-dir build -V` for details.

## NetBSD binaries are missing

NetBSD is not built for 0.6.0. The developer's NetBSD virtual machine fell
asleep on the floor; it is lying there not answering, and the developer is
gently coaxing it back awake. Build from source using [Building](Building), or
see [NetBSD](NetBSD). Do not file a bug asking for a 0.6.0 NetBSD binary; the
omission is intentional and documented.

## Capture guard or panic lock does nothing

Both are `full`-profile features. Check:

```sh
oyama-hrt-cli version --verbose
```

If the profile is `off` or `standard`, those symbols are not in the build. The
capture guard is best-effort and only covers the application window. The panic
lock is a response path, not a screenshot prevention mechanism. See
[Security](Security).

## Where to go next

- [FAQ](FAQ)
- [Support](Support)
- [Security Reporting](Security-Reporting)
- [Installation](Installation)
- [Building](Building)
- [Testing](Testing)
