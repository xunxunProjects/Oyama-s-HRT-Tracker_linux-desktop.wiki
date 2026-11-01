# CLI reference

This page describes the command-line interface in version `0.5.1`. The binary is
`oyama-hrt-cli`. Every command that touches vault records needs an unlocked
vault; the phrase is supplied through stdin, never as an argument.

## Global options

| Option | Meaning |
| --- | --- |
| `--socket-dir DIR` | Unix socket directory |
| `--dbname NAME` | database name (default `oyama_hrt`) |
| `--user NAME` | database role (default: current OS user) |
| `--port PORT` | PostgreSQL port (default 5432) |
| `--migrations DIR` | migration directory |
| `--data-dir DIR` | managed cluster data directory |
| `--pg-bin-dir DIR` | directory with `initdb`, `pg_ctl`, `postgres` |
| `--phrase-stdin` | read the vault phrase from one stdin line |
| `--backup-phrase-stdin` | read a separate backup phrase from one stdin line |

## Commands

### `version`

Print the CLI version.

### Vault

- `vault status` — print `uninitialized`, `locked`, or `unlocked`.
- `vault setup [--phrase-stdin] [--kdf-ops N --kdf-mem BYTES]` — create a vault
  and a seven-word recovery phrase. Interactive setup generates the phrase;
  `--phrase-stdin` accepts a supplied phrase for provisioning and tests.
- `vault unlock-check --phrase-stdin` — verify that a phrase unlocks the vault.
- `vault change-phrase --phrase-stdin --new-phrase-stdin` — re-wrap the DEK
  with a new phrase. Records are not re-encrypted.

### Database

- `db setup [--existing|--managed] [--yes] [--force]` — first-run backend
  selection.
- `db start` / `db stop` — manage the application-owned cluster.
- `db cluster-status` — show backend, paths, port, and running state.
- `db ping` — connect and print server details.
- `db init` — create the database if missing and apply migrations.
- `db migrate` — apply pending migrations.
- `db migrate-vault [--yes] [--phrase-stdin] [--purge-old PATH]` — import a
  legacy plaintext managed cluster into a new encrypted target.
- `db status` — show migration versions and checksum state.

### Settings

- `settings show` — print all settings.
- `settings set` — update weight, birth year, calibration, history mode, PK
  parameters, and timestamps.

### Doses

- `doses list --mode transfem|transmasc`
- `doses add --mode ... --route ... --ester ... --dose-mg N --time-h H ...`
- `doses remove --id UUID`

### Backups

- `backup export FILE [--plaintext]`
- `backup preview FILE [--backup-phrase-stdin]`
- `backup import FILE [--dry-run] [--plaintext] [--backup-phrase-stdin]`

Encrypted files are detected automatically. A wrong phrase or tampered file is
rejected before any database write.

## Phrase handling

The phrase is read from one stdin line. Never pass it as an argument. For
interactive use:

```sh
read -r -s -p 'Vault phrase: ' VAULT_PHRASE; echo
printf '%s\n' "$VAULT_PHRASE" | oyama-hrt-cli --phrase-stdin settings show
unset VAULT_PHRASE
```

## Examples

```sh
oyama-hrt-cli db setup --managed --yes
oyama-hrt-cli vault setup
oyama-hrt-cli vault unlock-check --phrase-stdin
oyama-hrt-cli settings set --weight 70 --birth-year 1995 --phrase-stdin
oyama-hrt-cli doses add --phrase-stdin \
  --mode transfem --route oral --ester E2 --dose-mg 2 --time-h 480000
oyama-hrt-cli backup export ~/backup.oyamaebk --phrase-stdin
oyama-hrt-cli backup preview ~/backup.oyamaebk --phrase-stdin
```

## Related pages

- [Usage](Usage)
- [Installation](Installation)
- [Security](Security)
- [Troubleshooting](Troubleshooting)