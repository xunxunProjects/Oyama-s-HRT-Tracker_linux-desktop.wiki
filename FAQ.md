# Frequently asked questions

These answers apply to **0.6.0**. For a problem rather than a question, use
[Troubleshooting](Troubleshooting). For the full support policy, use
[Support](Support).

> **Do not contact the developer for support. Read the man pages, the
> documentation in `docs/`, and the GitHub wiki first; only open a GitHub issue
> if those do not answer your question.**

## General

### What is Oyama's HRT Tracker?

A native, local-only desktop application for recording hormone replacement
therapy doses and viewing pharmacokinetic estimates. It has a feminizing mode
and a masculinizing mode. It stores data in a local PostgreSQL database and
encrypts records at the application layer.

### Does it need an account, cloud, or network?

No account, no cloud sync, no telemetry, and no network listener. PostgreSQL is
reached through a local Unix socket. The application does not open a TCP port.

### Which platforms are supported in 0.6.0?

Linux x86-64, FreeBSD amd64, and OpenBSD amd64. Each ships in `off`, `standard`,
and `full`. NetBSD is not built for 0.6.0; see [NetBSD](NetBSD).

### Which profile should I use?

`standard`. It is the default for ordinary users: vault, idle lock, compiler
hardening, and BIP39 phrases. `off` is for debugging. `full` adds the panic lock,
capture guard, and `oyama-keyd` reference deployment. See [Security](Security).

### How do I know which profile a binary has?

```sh
oyama-hrt-cli version --verbose
# oyama-hrt-cli 0.6.0
# security-profile: standard
```

## Data and storage

### Where is my data?

In a local PostgreSQL database configured by `oyama-hrt-cli db setup`. The
application-managed cluster defaults to
`$XDG_DATA_HOME/oyama-hrt/pgdata` (`~/.local/share/oyama-hrt/pgdata`). The
configuration is at `$XDG_CONFIG_HOME/oyama-hrt/config`
(`~/.config/oyama-hrt/config`). Records are encrypted before they reach
PostgreSQL.

### Can I move the database to another machine?

Yes, with an encrypted backup:

```sh
oyama-hrt-cli --phrase-stdin backup export ~/backup.oyamaebk
# move the file and the phrase separately
oyama-hrt-cli --phrase-stdin backup import ~/backup.oyamaebk
```

The target machine needs its own PostgreSQL backend and an initialized vault.
You can also copy the data directory while PostgreSQL is stopped, but that is
more error-prone; a verified backup is the supported path.

### Is the database readable without the phrase?

No. The database stores ciphertext in `vault_records` and key metadata in
`vault_meta`. The data encryption key is wrapped by an Argon2id-derived key.
Without the phrase, the records are not readable by the application.

### Can I use the same phrase on two machines?

A vault phrase is tied to the vault metadata that wrapped the key. Copying a
database copy and using the same phrase works if the `vault_meta` row matches.
Do not create a second vault with the same phrase and expect it to open the
first vault's records; each vault has its own random data key.

### What happens if I lose the phrase?

The data is permanently unreadable. There is no reset, escrow, recovery key, or
back door. This is deliberate. Keep the paper phrase offline and test that it
opens your backup.

### Can I change the phrase?

Yes:

```sh
oyama-hrt-cli vault change-phrase --phrase-stdin --new-phrase-stdin
```

It reads the old phrase and then the new phrase, one line each. It re-wraps the
data key; existing records are not re-encrypted. Changing the phrase does not
help if an attacker already copied the old phrase or the database.

### Does 0.6.0 use seven words or 24 words?

New vaults use a 24-word BIP39 mnemonic with 256 bits of entropy. Existing
vaults keep their original phrase, which may be a seven-word phrase from an
older release. The CLI and app accept the phrase that belongs to the vault.

## Application

### Why does the app ask me to run `db setup`?

The database is not configured, or the configured backend cannot be reached.
Run `oyama-hrt-cli db setup` first. The desktop shell does not create the
PostgreSQL backend by itself.

### Why can't I see any data after unlocking?

Check that you selected the right mode. The History and curve views filter by
mode. Also check `db cluster-status` and `db ping`; the app may be connected to
a different database than the CLI.

### Does the app lock automatically?

Yes. It locks after 15 minutes of inactivity and on quit, and zeros the
in-memory data key. The header lock action locks immediately. A managed cluster
is left running on exit; use `oyama-hrt-cli db stop` to stop it.

### Where are backups in the app?

The 0.6.0 shell does not include backup import/export screens. Use the CLI. See
[Usage](Usage) and [Backup Format](Backup-Format).

### Are labs, plan, supplies, and forecast available?

Not in the 0.6.0 shell. The current UI covers the vault gate, Overview, Add
dose, History, and Settings. The data model and CLI include more record types
than the current screens expose.

## Security

### Is the capture guard a guarantee?

No. It is a best-effort process watcher that blacks out the application window
when a known screenshot tool is running. A faster tool, a compositor capture, a
hardware capture device, or a privileged process can still capture the screen.
See [Security](Security).

### Does the panic lock erase everything?

It locks the vault, zeros phrase buffers, clears loaded records, and shows a
gray screen. It cannot reach every copy in swap, hibernation
images, kernel buffers, Qt, libpq, or a core dump. It is a response path, not
proof of erasure.

### Is `full` protected against dom0?

No. The `full` profile includes a reference Xen key-guest deployment, but dom0
can read guest memory. Real dom0 resistance requires AMD SEV-SNP or Intel TDX,
or a separate physical machine. Key isolation protects the data key from a
compromised UI guest; it does not protect plaintext visible in that guest while
unlocked.

### Is the project audited?

There has been no independent third-party security audit. Design documents
describe intent, not proof. Verify the build you run and report issues
privately.

### How do I report a vulnerability?

Use the private advisory form linked from [Security Reporting](Security-Reporting).
Never open a public issue with exploit details. Ordinary support questions are
not vulnerability reports.

## Building and releases

### Can I build with Qt 5?

Yes, as an optional compatibility build:

```sh
cmake -S . -B build-qt5 -G Ninja -DOYAMA_QT_MAJOR=5 -DCMAKE_BUILD_TYPE=Release
```

Qt 6.4 is the default. Open-source Qt 5.15.2 is end-of-life upstream; the build
uses the pinned KDE patch collection. See [Building](Building).

### Is the code C++11 or C++20?

0.6.0 keeps a C++11 compatibility baseline and a C++11 compile check. The
default CMake configuration requests C++20. The compatibility layer lives under
`include/oyama/compat/`.

### Why is NetBSD missing?

The developer's NetBSD virtual machine fell asleep on the floor. It is lying
there not answering, and the developer is gently coaxing it back awake. Build
from source using [Building](Building) meanwhile. See [NetBSD](NetBSD).

### How do I verify a download?

Import and fingerprint the release key, verify the archive's `.sig` under
`sigs/`, then run `sha512sum -c SHA512SUMS`. The exact commands are in
[Verification](Verification).

## Support

### Can I email or message the developer?

No. The developer does not provide individual support. Read the man pages,
`docs/`, and this wiki; only open a GitHub issue if those do not answer the
question. See [Support](Support).

### What should I include in an issue?

At minimum: `oyama-hrt-cli version --verbose`, platform, profile, backend,
steps to reproduce with synthetic data, expected and actual behaviour, and
redacted logs. Never include a recovery phrase, real health data, a database
file, or a private key.

### Is this medical advice?

No. The curves and readings are model estimates for recording and trend
reference. They are not a diagnosis, prescription, or treatment plan. Do not
start, stop, or change a medication based on this application alone.
