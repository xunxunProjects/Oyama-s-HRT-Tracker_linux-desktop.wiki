# Troubleshooting

Start with the symptom. If the problem is a suspected security defect, do not
post details in an issue; use the private advisory link in [Security](Security).

## The app shows “Database not configured”

Initialize the local database first:

```sh
./bin/oyama-hrt-cli db setup
./bin/oyama-hrt-cli db ping
./bin/oyama-hrt-cli db status
```

The app never writes a dose while the database is unavailable, so the save
buttons stay disabled until the connection works.

## The app cannot find the migrations

The lookup order is:

1. `OYAMA_MIGRATIONS_DIR`;
2. the source-tree path recorded at build time;
3. `share/oyama-hrt/migrations` under the install prefix;
4. `storage/migrations` relative to the current directory.

For a release archive, point at the bundled directory explicitly:

```sh
export OYAMA_MIGRATIONS_DIR="$PWD/share/oyama-hrt/migrations"
./bin/oyama-hrt-app
```

## “Could not load the Qt platform plugin xcb”

The Qt X11 platform plugin is missing. Install the distribution package:

```sh
# Arch
sudo pacman -S qt6-wayland qt6-base

# Debian / Ubuntu
sudo apt install qt6-qpa-plugins

# Fedora
sudo dnf install qt6-qtbase-gui
```

Without a display, verify that the binary itself starts:

```sh
QT_QPA_PLATFORM=offscreen QT_QUICK_BACKEND=software \
  ./bin/oyama-hrt-app --self-test
```

## The vault asks for a recovery phrase and I lost it

There is no recovery path. The phrase wraps the data-encryption key; without
it the records cannot be decrypted. Do not run `vault setup` on the same
cluster hoping to recover them: setup creates a new key and does not decrypt
the old rows.

If you still have a backup, restore it with its backup phrase on a fresh
cluster. If you do not, the encrypted records are unrecoverable by design.

## The vault says “corrupt” or the database has records but no metadata

A missing `vault_meta` row with existing `vault_records` is a corruption
signal, not a first-run state. Do not initialize a new vault over it. Restore
a database backup that includes both tables, or restore an encrypted backup.
The application refuses setup in this state on purpose.

## The vault is locked sooner than expected

The desktop app locks after 15 minutes without keyboard, pointer, wheel, or
touch activity. Moving the mouse, typing, scrolling, or switching pages
resets the timer. Locking also happens when the application quits or the
window closes. This is deliberate; there is no “never lock” setting.

## The app says migration is pending or the target directory is left over

A managed plaintext cluster is migrated into `<data_dir>-migrate` first. The
old directory is not modified until verification and promotion succeed.

- If the old directory is still present and a target directory exists from a
  failed attempt, the app discards the target and asks for the phrase again.
  The old data is untouched.
- If the old directory is missing and a target plus a
  `<data_dir>-plaintext-*` sibling are present, the app completes the
  interrupted rename after verifying the target vault.
- If more than one plaintext sibling or another ambiguous state is present,
  the app refuses to guess. Inspect the sibling directories by hand and keep
  a copy before changing anything.

CLI recovery has the same state table:

```sh
./bin/oyama-hrt-cli db migrate-vault --yes --phrase-stdin
```

The old plaintext directory is printed on success. Deleting it is not
guaranteed erasure on SSDs, copy-on-write filesystems, snapshots, RAID, or
backups. Full-disk encryption and destruction of the old medium are the only
reliable remedies.

## `db migrate-vault` says the phrase is required

The migration command needs the old vault phrase on standard input, not in
argv:

```sh
printf '%s\n' "$PHRASE" | \
  ./bin/oyama-hrt-cli db migrate-vault --yes --phrase-stdin
```

If the migration is already promoted, the command is idempotent and only
prints the plaintext sibling path and the deletion warning.

## An encrypted backup will not open

Encrypted backups use the phrase that was supplied when the file was created.
A different phrase fails before any database write. Check which phrase you
used; there is no recovery phrase for a backup.

For a file written by an older release, the upstream plaintext format is still
accepted only when the command says `--plaintext`:

```sh
./bin/oyama-hrt-cli backup import old.json --plaintext --phrase-stdin
```

Do not pass `--plaintext` for an `OYAMAEBK` file.

## A backup import says a category is blocked

The merge uses last-writer-wins stamps and refuses to guess when two records
with the same stamp have different content. Preview first:

```sh
./bin/oyama-hrt-cli backup preview backup.oyama
```

Resolve the duplicate by choosing the copy you want to keep, or export a fresh
backup from the source and import that. Do not edit ciphertext by hand.

## The managed cluster is still running after the app exits

The application-managed PostgreSQL cluster is intentionally left running so
the next launch is fast. Stop it explicitly:

```sh
./bin/oyama-hrt-cli db stop
```

The app does not open a TCP port; the cluster listens on a local Unix socket
only.

## Tests skip with “PostgreSQL server tools not found”

Pass the directory containing `initdb`, `pg_ctl`, and `createdb`:

```sh
PG_BINDIR=/usr/lib/postgresql/18/bin \
  ctest --test-dir build --output-on-failure
```

A skipped integration test is not a pass. Install the PostgreSQL server
package or point `PG_BINDIR` at a complete server build.

## FreeBSD shows Chinese text as boxes

Install the CJK font package and refresh the font cache:

```sh
pkg install noto-sc
fc-cache -f
fc-list :lang=zh
```

The FreeBSD package name is `noto-sc`; `font-noto-cjk` is not the ports name.

## FreeBSD Plasma X11 shows only a black screen and a cursor

`plasma6-kwin` provides the Wayland compositor on FreeBSD. An X11 session also
needs:

```sh
pkg install plasma6-kwin-x11
```

Log out and back in, then confirm `kwin_x11` is running. X11 is the recommended
session; Wayland support depends on the Qt and KWin versions.

## The binary reports missing shared libraries on another machine

The Linux release is an AppImage and bundles Qt/QML, libpq, libsodium, and
the font stack. The FreeBSD and OpenBSD release tarballs are dynamically
linked; check missing libraries with:

```sh
ldd bin/oyama-hrt-app | grep 'not found'
```

The BSD target machine needs a compatible Qt 6 runtime, libpq 14+, and
libsodium. Build from source if you do not want to manage those dependencies.

## The sidebar leaves a hover artifact

This was fixed in `7fcff39`; use a current build. If a whole-window repaint
problem remains, try the software renderer:

```sh
QT_QUICK_BACKEND=software ./bin/oyama-hrt-app
```

## Persian is not right-to-left

Use Qt 6.4 or newer and select فارسی on the first-run screen. The navigation
mirrors to the right and page layouts become RTL; the chart itself stays
left-to-right so the time axis remains readable.

## Does any data leave the machine?

No. There is no account, telemetry, analytics, or cloud sync. The app talks to
a local PostgreSQL server over a Unix socket and writes local backups only.

## Can I use the model output as medical advice?

No. The curve and readings are estimates from a local pharmacokinetic model.
They are not a diagnosis or a dosing instruction. Discuss changes with a
clinician and use laboratory results where available.
