# Usage

This page covers the everyday workflow for 0.6.0: first-run setup, unlocking,
recording doses, changing settings, exporting backups, and locking the vault.
The screens themselves are described in [User Guide](User-Guide). Every command
and option is listed in [CLI Reference](CLI-Reference).

> **Do not contact the developer for support. Read the man pages, the
> documentation in `docs/`, and the GitHub wiki first; only open a GitHub issue
> if those do not answer your question.** See [Support](Support).

## First run

### 1. Configure the database

With a terminal, the setup wizard asks whether to use an existing server or
create an application-managed cluster:

```sh
oyama-hrt-cli db setup
```

For scripts, select explicitly:

```sh
# Existing local server.
oyama-hrt-cli --socket-dir /run/postgresql db setup --existing --yes

# Application-managed cluster.
oyama-hrt-cli db setup --managed --yes
```

The command creates the `oyama_hrt` database if needed and applies all pending
migrations. It writes the backend, socket directory, port, database name, user,
and, for a managed cluster, the data and binary directories to
`$XDG_CONFIG_HOME/oyama-hrt/config` with mode 0600.

### 2. Create the vault

```sh
oyama-hrt-cli vault setup
```

The interactive setup:

1. generates a 24-word BIP39 recovery phrase with 256 bits of entropy;
2. prints the phrase once;
3. asks you to write it down and re-enter three positions;
4. creates the vault and wraps the data encryption key with an Argon2id-derived
   key.

Write the phrase on paper, keep it offline, and store it somewhere you trust.
There is no password reset, recovery key, escrow, or back door. If the phrase
is lost, the data is lost.

Do not paste the phrase into a clipboard, a chat window, a shell argument, a
file on the same machine, or a screenshot.

Existing vaults keep their original phrase. `vault change-phrase` may upgrade a
vault to a BIP39 phrase, but no migration is forced.

### 3. Start the application

```sh
oyama-hrt-app
```

If the database is configured but the vault does not exist, the application
shows the setup gate. If no database is configured, it asks you to run
`oyama-hrt-cli db setup`.

## Unlocking and locking

- On launch, the application shows the unlock screen.
- Enter the recovery phrase; the vault unlocks and the shell loads.
- The header lock button locks immediately.
- The application locks after **15 minutes of inactivity** and on quit.
- Locking zeros the in-memory data encryption key and clears loaded records.
- A managed PostgreSQL cluster is left running on exit; stop it with
  `oyama-hrt-cli db stop` if you want it stopped.

The `full` profile adds a panic lock. It locks the vault, wipes recovery-phrase
buffers, clears loaded data, and shows a solid gray screen. The phrase is
required to unlock again. See [Security](Security).

## Recording a dose

In the application:

1. Open **Add dose**.
2. Choose the mode, route, ester or drug, dose in mg, and time.
3. Supply route-specific extras when offered:
   - sublingual: tier and theta;
   - gel: application site;
   - patches: release rate and wear time.
4. Save. The dose is written to the encrypted vault and the curve is
   recomputed.

From the CLI:

```sh
oyama-hrt-cli --phrase-stdin doses add \
  --mode transfem \
  --route oral \
  --ester E2 \
  --dose-mg 2 \
  --time-h 480000
```

`--time-h` is model time in hours. The desktop application converts its dates
to that value.

List or remove doses:

```sh
oyama-hrt-cli --phrase-stdin doses list --mode transfem
oyama-hrt-cli --phrase-stdin doses remove --id <uuid>
```

## History and editing

The **History** screen lists the doses for the selected mode. It includes an
integrated dose form for adding, editing, and deleting records. Editing happens
in place and is written back to the encrypted vault.

## Settings

The **Settings** screen stores body weight, birth year, calibration method and
history mode, PK parameter overrides, appearance, language, and mode. Values are
shared by both modes and stored in the vault.

From the CLI:

```sh
oyama-hrt-cli --phrase-stdin settings show
oyama-hrt-cli --phrase-stdin settings set --weight 70 --birth-year 1995
```

Calibration method accepts `off`, `ekf`, `ou_kalman`, or `mipd`. History mode
accepts `forward` or `retrospective`. PK parameter overrides are a JSON object,
either inline or with `@FILE`.

## Backups

Backups are encrypted by default.

```sh
oyama-hrt-cli --phrase-stdin backup export ~/oyama-backup.oyamaebk
oyama-hrt-cli --phrase-stdin backup preview ~/oyama-backup.oyamaebk
oyama-hrt-cli --phrase-stdin backup import ~/oyama-backup.oyamaebk
```

- The vault phrase is used unless `--backup-phrase-stdin` supplies a separate
  backup phrase.
- `backup preview` and `backup import` auto-detect encrypted files.
- A wrong phrase or a tampered file is rejected before the database is written.
- `backup import --dry-run` previews without applying.
- `backup export --plaintext FILE` writes the upstream-compatible JSON in clear
  text. It prints a warning and is only for interoperability.

Store encrypted backups on encrypted media. Test that the phrase opens a backup
before deleting the only copy. The format is documented in
[Backup Format](Backup-Format).

## Switching modes

The application has a feminizing mode and a masculinizing mode. The selected
mode filters the dose list and the curve. Settings such as weight and birth
year are shared by both modes.

## Checking the database

```sh
oyama-hrt-cli db cluster-status
oyama-hrt-cli db ping
oyama-hrt-cli db status
```

`db cluster-status` reports the backend and whether the managed cluster is
initialized and running. `db ping` prints the database, user, and server
version. `db status` lists migration versions and checksum state.

## Updating

1. Export an encrypted backup with the old binary.
2. Install the new release archive for the same platform and profile.
3. Run `oyama-hrt-cli version --verbose`.
4. Unlock with the existing phrase and confirm the data.

0.6.0 does not break the vault or backup format. The BIP39 change applies to
new vaults only; existing phrases continue to work.

## What to do when something fails

Start with [Troubleshooting](Troubleshooting) and [FAQ](FAQ). If those do not
answer the question, open a GitHub issue with the information listed in
[Support](Support). Never put a recovery phrase, a database file, or real health
records in an issue.

## Medical disclaimer

The curves and readings come from a local pharmacokinetic model. They are for
recording and trend reference only and are not medical advice, a diagnosis, or
a prescription.
