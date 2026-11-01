# Usage

This page describes version `0.5.1`.

## First launch

The first launch shows one of three states:

- **Unavailable:** no configuration, a database error, or a mixed
  vault/plaintext state. The message explains what to fix.
- **Vault setup:** the database is ready but no vault exists. Create a paper
  recovery phrase.
- **Vault locked:** a vault exists. Enter the recovery phrase to unlock it.

The application does not load settings or doses until the vault is unlocked.

### Create the recovery phrase

1. Select **Create recovery phrase**.
2. The application displays seven numbered EFF Diceware words. Write them down
   in order.
3. Confirm three randomly chosen positions.
4. Confirm that you understand there is no recovery service.
5. Keep the paper in a safe place. The phrase is shown only during setup.

The phrase is never copied to the clipboard, written to disk, logged, or
placed in argv. The data encryption key exists in memory only while the vault
is unlocked.

### Unlock and lock

Enter the phrase on the unlock screen. The vault locks when you press
**Lock**, after 15 minutes without keyboard or pointer activity, and when the
application quits. Locking clears the decrypted models and zeros the data
encryption key.

Data commands are refused while the vault is locked or migrating.

## Main window

The sidebar contains:

- **Overview** — current E2, CPA, and T readings, the E2 model curve, and the
  five most recent doses.
- **Add dose** — create or edit a dose.
- **History** — view, edit, or delete doses for the current mode.
- **Settings** — body, model, language, and appearance.

The footer shows the current mode (feminine or masculine), database status,
the lock button, and theme controls.

## Doses

Fields:

- **Route:** oral, sublingual, injection, gel, patch apply, or patch remove.
- **Ester:** E2, EV, EB, EC, EN, EU, CPA, T, TC, TE, TU, and the supported
  adjuncts shown in the form.
- **Dose (mg):** greater than zero.
- **Days ago:** `0` means now; a positive value records a past dose.

Some routes show extra fields:

- sublingual: tier and theta;
- gel: application site;
- patch apply: daily release rate and wear time.

A successful save refreshes the curve. Validation errors stay in the form.
Editing from History loads the same form and updates the existing record.

## History

History lists doses for the current mode with route, ester, time, and dose.
Each row can be edited or deleted. Delete asks for confirmation first.

## Settings

### Body

- weight in kilograms, used by the model;
- birth year, optional; invalid values are rejected.

### Model

- calibration method, for example `mipd`;
- calibration history, for example `retrospective`;
- PK parameter overrides as JSON. The value must be an object; empty or `{}`
  means no override.

### Language and appearance

The interface supports English, Simplified Chinese, Russian, and Persian, with
full right-to-left layout for Persian. The theme can be light, dark, or follow
the system.

## Backups

Backups are encrypted by default. They contain the vault records and can be
opened only with the backup phrase.

```sh
# Export an encrypted backup (the CLI asks for the vault phrase)
./bin/oyama-hrt-cli backup export ~/oyama-backup.oyamaebk

# Preview before importing
./bin/oyama-hrt-cli backup preview ~/oyama-backup.oyamaebk

# Import
./bin/oyama-hrt-cli backup import ~/oyama-backup.oyamaebk
```

Use a separate backup phrase when you want a copy that does not depend on the
vault phrase:

```sh
./bin/oyama-hrt-cli backup export \
  --backup-phrase-stdin ~/oyama-backup.oyamaebk
```

The encrypted file has mode `0600`. Wrong phrases and tampered or truncated
files are rejected before any database write. The importer merges records with
last-write-wins semantics and applies tombstones.

### Plaintext compatibility

The upstream JSON format is available only with an explicit flag:

```sh
./bin/oyama-hrt-cli backup export --plaintext ~/oyama-backup.json
./bin/oyama-hrt-cli backup import --plaintext ~/oyama-backup.json
```

A plaintext export contains health data. Store it on encrypted media, move it
only when necessary, and delete it after the import. Deletion is not guaranteed
erasure on SSDs, copy-on-write filesystems, snapshots, RAID, or backups.

## Migrating an old plaintext cluster

A managed cluster can be migrated in place without exporting JSON:

1. Start the application.
2. The vault setup screen explains that legacy data was found.
3. Create a new recovery phrase and confirm it.
4. The background worker imports the old rows into the encrypted target,
   verifies source and target digests, and promotes the target.
5. The old directory is kept as `<data_dir>-plaintext-<timestamp>`.

The worker reports progress and offers Retry or Cancel after a failure. The old
cluster is not modified before promotion. If the process dies between the two
rename steps, the next start completes the promotion from the directory state.

The CLI equivalent is:

```sh
./bin/oyama-hrt-cli db migrate-vault --yes --phrase-stdin
```

Automatic migration is refused for an existing PostgreSQL server. Export the
old JSON with the previous binary and import it into a new vault instead.

## What the vault does not protect

The vault protects data at rest. It does not protect against a malicious
process or another user who can act as your account while the vault is
unlocked. It also cannot erase copies held by Qt, libpq, PostgreSQL, the kernel
page cache, swap, a core dump, or a hibernation image.

Use full-disk encryption, a locked screen, a trusted operating system, and a
safe backup location. See [Security](Security) for the full threat model.

## Medical disclaimer

The curves and readings are estimates from a local model. They are not medical
advice, a diagnosis, or a prescription. Do not start, stop, or change a
medication based on this application alone.
