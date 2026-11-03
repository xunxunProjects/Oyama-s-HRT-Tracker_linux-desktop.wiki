# CLI reference

This page documents the `oyama-hrt-cli` binary shipped with 0.6.0. It is
derived from `man/oyama-hrt-cli.1` and `cli/main.cpp`. The installed manual page
is authoritative for the build you have:

```sh
man oyama-hrt-cli
```

> **Do not contact the developer for support. Read the man pages, the
> documentation in `docs/`, and the GitHub wiki first; only open a GitHub issue
> if those do not answer your question.** See [Support](Support).

## Pronunciation of the command line

```text
oyama-hrt-cli [GLOBAL OPTIONS] COMMAND [ARGS...]
```

Global options must come **before** the command. Some subcommands also accept
their own `--phrase-stdin`, but the portable form is to put it before the
command:

```sh
oyama-hrt-cli --phrase-stdin settings show
```

The recovery phrase is read from one line on standard input. It is never
accepted as a command-line argument, written to configuration, or placed in the
process argv.

## Global options

| Option | Meaning |
| --- | --- |
| `--socket-dir DIR` | PostgreSQL Unix socket directory |
| `--dbname NAME` | Database name (default `oyama_hrt`) |
| `--user NAME` | Database role (default: current system user) |
| `--port PORT` | PostgreSQL port (default `5432`) |
| `--migrations DIR` | Migration directory |
| `--data-dir DIR` | Managed cluster data directory |
| `--pg-bin-dir DIR` | Directory containing `initdb`, `pg_ctl`, and `postgres` |
| `--phrase-stdin` | Read the vault phrase from one stdin line |
| `--backup-phrase-stdin` | Read a separate backup phrase from one stdin line |
| `--help`, `-h` | Print usage |

`--socket-dir`, `--dbname`, `--user`, and `--port` override the saved
configuration. The configuration is written by `db setup` at
`$XDG_CONFIG_HOME/oyama-hrt/config` (default `~/.config/oyama-hrt/config`,
mode 0600).

## Commands at a glance

| Command | Purpose |
| --- | --- |
| `version [--verbose]` | Print the version and, optionally, the security profile |
| `vault status` | Show `uninitialized`, `locked`, or `unlocked` |
| `vault setup` | Create a vault and a 24-word BIP39 phrase |
| `vault unlock-check` | Verify that a phrase unlocks the vault |
| `vault change-phrase` | Re-wrap the data key with a new phrase |
| `db setup` | Select an existing server or create a managed cluster |
| `db start` / `db stop` | Start or stop the managed cluster |
| `db cluster-status` | Show backend, paths, and state |
| `db ping` | Print database, user, and server version |
| `db init` | Create the database and apply migrations |
| `db migrate` | Apply pending migrations |
| `db migrate-vault` | Import a legacy plaintext managed cluster |
| `db status` | Show migration versions and checksum state |
| `settings show` / `settings set` | Read or update vault settings |
| `doses list` / `doses add` / `doses remove` | Manage dose events |
| `backup export` / `preview` / `import` | Manage encrypted or plaintext backups |

## version

```sh
oyama-hrt-cli version
# oyama-hrt-cli 0.6.0

oyama-hrt-cli version --verbose
# oyama-hrt-cli 0.6.0
# security-profile: standard
```

The profile line is `off`, `standard`, or `full`.

## vault

```sh
oyama-hrt-cli vault status
oyama-hrt-cli vault setup
oyama-hrt-cli vault setup --phrase-stdin
oyama-hrt-cli vault setup --kdf-ops 3 --kdf-mem 67108864
oyama-hrt-cli vault unlock-check --phrase-stdin
oyama-hrt-cli vault change-phrase --phrase-stdin --new-phrase-stdin
```

- `vault status` prints one of `uninitialized`, `locked`, or `unlocked`.
- `vault setup` without `--phrase-stdin` generates a 24-word BIP39 phrase,
  prints it once, and asks for three word positions. The challenge must match
  before the vault is created.
- `vault setup --phrase-stdin` reads a supplied phrase from stdin. It is for
  provisioning and tests; normal users should use the generator.
- `--kdf-ops` and `--kdf-mem` must be supplied together.
- `vault unlock-check --phrase-stdin` reads the phrase and exits non-zero if it
  cannot unlock the vault.
- `vault change-phrase` reads the old phrase first and the new phrase second,
  one line each. It re-wraps the data encryption key; existing records are not
  re-encrypted.

## db

```sh
oyama-hrt-cli db setup
oyama-hrt-cli --socket-dir /run/postgresql db setup --existing --yes
oyama-hrt-cli db setup --managed --yes
oyama-hrt-cli db start
oyama-hrt-cli db stop
oyama-hrt-cli db cluster-status
oyama-hrt-cli db ping
oyama-hrt-cli db init
oyama-hrt-cli db migrate
oyama-hrt-cli db migrate-vault --yes --phrase-stdin
oyama-hrt-cli db status
```

`db setup` selects an existing local PostgreSQL server or creates an
application-managed cluster. It also creates the database if needed and applies
all pending migrations. The selected backend is saved to the config file.

`db start` and `db stop` only act on an application-managed cluster. For an
existing system-managed server, use the platform service manager.

`db migrate-vault` only supports an application-managed cluster. It creates a
sibling cluster at `<data_dir>-migrate`, applies the vault schema, imports every
legacy row in one transaction, compares canonical SHA-256 digests, and
promotes the new cluster only after verification. The old plaintext directory
is renamed to `<data_dir>-plaintext-<UTC timestamp>` and its path is printed.
`--purge-old <exact path>` deletes that exact directory after confirmation and
requires `--yes`. Deletion is not guaranteed erasure.

For an existing (non-managed) server, export with the old binary and import the
file:

```sh
oyama-hrt-cli --phrase-stdin backup import old.json --plaintext
```

## settings

```sh
oyama-hrt-cli settings show
oyama-hrt-cli --phrase-stdin settings set --weight 70 --birth-year 1995
```

`settings set` accepts:

| Option | Value |
| --- | --- |
| `--weight KG` | Body weight, 20–400 kg |
| `--birth-year YEAR` | 1900–2200 |
| `--calibration` | `off`, `ekf`, `ou_kalman`, or `mipd` |
| `--history-mode` | `forward` or `retrospective` |
| `--pk-params JSON` or `@FILE` | PK parameter overrides as a JSON object |
| `--pk-params-updated-at MS` | Unix milliseconds |
| `--updated-at MS` | Unix milliseconds |

If `--pk-params` is supplied without `--pk-params-updated-at`, the current time
is used. If `--updated-at` is omitted, the current time is used.

## doses

```sh
oyama-hrt-cli --phrase-stdin doses list --mode transfem
oyama-hrt-cli --phrase-stdin doses add \
  --mode transfem --route oral --ester E2 --dose-mg 2 --time-h 480000
oyama-hrt-cli --phrase-stdin doses remove --id <uuid>
```

`doses add` requires `--mode`, `--route`, `--ester`, `--dose-mg`, and
`--time-h`. Optional fields are `--extras JSON` (or `@FILE`), `--updated-at
MS`, `--created-at MS`, and `--id UUID`.

Known routes: `oral`, `sublingual`, `injection`, `patchApply`, `patchRemove`,
`gel`.

Known esters and drugs: `E2`, `EB`, `EV`, `EC`, `EN`, `EU`, `CPA`, `T`, `TC`,
`TE`, `TU`, `SPIRO`, `BICA`, `MPA`, `LEUP`, `TRIP`, `RLX`.

`--time-h` is the model time in hours, not a wall-clock timestamp. The desktop
application converts its dates to this value.

## backup

```sh
oyama-hrt-cli --phrase-stdin backup export ~/backup.oyamaebk
oyama-hrt-cli --phrase-stdin backup export --plaintext ~/backup.json
oyama-hrt-cli --phrase-stdin backup preview ~/backup.oyamaebk
oyama-hrt-cli --phrase-stdin backup import ~/backup.oyamaebk
oyama-hrt-cli --phrase-stdin backup import --dry-run ~/backup.oyamaebk
oyama-hrt-cli --phrase-stdin backup import --plaintext ~/backup.json
```

- Encrypted backups are the default and use the `OYAMAEBK` v1 envelope
  (Argon2id plus AES-256-GCM, or XChaCha20-Poly1305 when AES-GCM is
  unavailable). The file is written with mode 0600.
- `--plaintext` writes or accepts the upstream
  `oyama-hrt-complete-backup` v1 JSON. The CLI warns that the file contains
  health data in clear text.
- `backup preview` and `backup import` auto-detect encrypted files. A missing or
  wrong phrase, or any tampering, is rejected before the database is written.
- `backup import --dry-run` previews without applying.
- `--backup-phrase-stdin` supplies a separate backup phrase. It can appear as a
  global option or after the `backup` subcommand.

Import merge behaviour is described in [Backup Format](Backup-Format).

## Phrase handling

For interactive use, read the phrase without echo and pipe it:

```sh
read -r -s -p 'Vault phrase: ' VAULT_PHRASE; echo
printf '%s\n' "$VAULT_PHRASE" | oyama-hrt-cli --phrase-stdin settings show
unset VAULT_PHRASE
```

Do not put a phrase in a shell argument, a script literal, an environment
variable that persists, a clipboard, or a chat window. The CLI zeroes its own
buffers and disables core dumps before handling vault secrets.

## Exit status

| Status | Meaning |
| --- | --- |
| `0` | Success |
| `1` | Command error, failed verification, import not applied, or missing record |
| `2` | No command supplied; usage printed |

## Related pages

- [Usage](Usage)
- [Installation](Installation)
- [Backup Format](Backup-Format)
- [Troubleshooting](Troubleshooting)
- [Security](Security)
