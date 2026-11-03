# Security

This application stores health information. Treat a local installation as
sensitive even when the vault is locked. This page summarizes the 0.6.0
security model; the canonical policy and scope are in
[`SECURITY.md`](https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop/blob/main/SECURITY.md).

> **Do not contact the developer for support.** Support is self-service. If you
> think you found a vulnerability, do **not** open a public issue; use
> [Security Reporting](Security-Reporting). Ordinary questions go to the man
> pages, `docs/`, this wiki, and then GitHub Issues. See [Support](Support).

## Security profiles

0.6.0 has three build profiles:

| Feature | `off` | `standard` (default) | `full` |
| --- | --- | --- | --- |
| Vault (Argon2id + AES-GCM/XChaCha20) | yes | yes | yes |
| BIP39 24-word phrase | yes | yes | yes |
| 15-minute idle lock | yes | yes | yes |
| Compiler hardening | no | yes | yes |
| Capture guard | no | no | yes |
| Panic lock + memory wipe | no | no | yes |
| `oyama-keyd` / key isolation | no | no | yes |

`off` is a debug profile. It still uses the vault because the storage layer has
no plaintext mode. `standard` is the default for ordinary users. `full` is the
secure release and the only profile that includes `oyama-keyd`.

Check the profile of a binary:

```sh
oyama-hrt-cli version --verbose
# oyama-hrt-cli 0.6.0
# security-profile: standard
```

## What the vault protects

- **Records at rest.** Dose events, labs, settings, preferences, tombstones, and
  JSON records are encrypted before libpq sends them to PostgreSQL. The
  database stores ciphertext in `vault_records.blob` and key metadata in
  `vault_meta`.
- **The data key.** A random data encryption key (DEK) is wrapped by a key
  encryption key (KEK) derived from the recovery phrase with Argon2id. The DEK
  exists in memory only while the vault is unlocked.
- **Row binding.** The record AAD binds the row UUID, format version, and
  algorithm. Moving a ciphertext to another row or modifying it fails
  authentication.
- **Backups.** The default `OYAMAEBK` v1 envelope uses Argon2id and an AEAD.
  KDF bounds are checked before a password hash is attempted. Wrong phrases and
  tampered files are rejected before a database write.
- **Local transport.** PostgreSQL is reached through a Unix socket with peer
  authentication. The application does not open a TCP port.

## Recovery phrase

New vaults use a 24-word BIP39 mnemonic:

- 256 bits of entropy from the operating system CSPRNG;
- an 8-bit SHA-256 checksum;
- 24 words from the BIP39 English wordlist;
- 264 bits total, split into 24 groups of 11 bits.

BIP39's PBKDF2 seed derivation is **not** used. The vault keeps Argon2id as its
KDF. The mnemonic is generated, normalized, and checksum-validated; it is not a
wallet seed.

Existing vaults keep their original phrase. `vault change-phrase` may upgrade a
vault to a BIP39 phrase, but there is no forced migration and no change to the
vault KDF, AEAD, or backup format.

Losing the phrase means losing the data. There is no escrow, recovery service,
or back door. The phrase is not written by the application, logged, passed in
argv, or offered through the clipboard without a warning.

## Panic lock

The panic lock is a `full`-profile feature. It is implemented by
`AppController::panicLock()` and the panic-lock page. On trigger it:

1. stops the idle timer and rejects new data operations;
2. locks the vault and zeros the in-memory DEK;
3. zeros recovery-phrase buffers and pending migration phrases;
4. clears loaded doses, curve, and settings;
5. shows a solid gray screen with no navigation or data;
6. requires the recovery phrase to unlock again.

A wrong phrase leaves the gray screen in place. Pressing the action while the
vault is already locked is idempotent.

Memory wiping cannot reach every copy. Swap, hibernation images, kernel
buffers, and copies made by Qt or libpq may survive. The panic lock is a
response to coercion or an observer, not a guarantee against a compromised
operating system.

## Capture guard

The capture guard is a `full`-profile feature. It watches for known screenshot
tools and blacks out the application window while one is running.

- Primary detection is a process watcher over `/proc`.
- The compiled-in tool list includes `gnome-screenshot`, `spectacle`,
  `flameshot`, `scrot`, `maim`, `grim`, `slurp`, `ksnip`, and `shutter`.
- `OYAMA_CAPTURE_TOOLS` adds a comma-separated list of extra process names.
- `OYAMA_CAPTURE_POLL_MS` changes the poll interval (default 100 ms).
- `OYAMA_CAPTURE_PROC_ROOT` changes the proc root for tests.

The guard is **best-effort**. It cannot detect every screenshot tool, a
compositor-level capture, a hardware capture device, or a privileged process.
Treat it as a deterrent, not a guarantee. A real guarantee needs a cooperating
compositor that denies screencopy.

## Key isolation

The `full` profile includes `oyama-keyd` and a versioned key protocol for a
separate Xen key guest:

- UI guest (`oyama-ui`): application, Qt, PostgreSQL client, capture guard;
  intended to hold no DEK;
- key guest (`oyama-key`): `oyama-keyd`, minimal rootfs; intended to own the DEK
  and vault metadata; no network, no display, no shell;
- dom0: Xen toolstack and, optionally, the display server.

The protocol has an `OKEY` magic, a 16-byte fixed header, a 1 MiB maximum frame,
bounded operations, and strict validation. The reference deployment is under
`deploy/xen/`.

In 0.6.0 this is a reference path: the desktop application does not route every
key operation through the daemon by default. It is a reference design, not a
hardened appliance.

**Important limit:** dom0 can read guest memory. Real dom0 resistance requires
AMD SEV-SNP or Intel TDX, or a separate physical machine. Key isolation
protects the DEK from a compromised UI guest; it does not protect plaintext
that the UI guest can see while unlocked.

## Threat model

In scope:

- an attacker who copies the PostgreSQL data directory, WAL, or a backup from a
  powered-off machine;
- a stolen disk or backup drive;
- a process that runs while the vault is locked and can read files but not the
  application's key material;
- accidental plaintext leakage through the database, routine backups, or logs.

Out of scope for the application policy:

- a malicious process or user that can act as the same local account while the
  vault is unlocked (it can read process memory, the PostgreSQL socket, or
  input);
- cold-boot, memory-freezing, DMA, or physical-access attacks against a running
  machine;
- a compromised operating system, kernel, firmware, hypervisor, or PostgreSQL
  server;
- recovery of a lost, forgotten, or deleted phrase or database;
- medical accuracy or a treatment decision;
- denial of service or brute force against a system you do not own;
- third-party dependencies or distributions, except where this repository's
  code makes the issue reachable.

The old plaintext cluster from a pre-vault release remains a separate exposure.
Deleting it is not guaranteed erasure on SSDs, copy-on-write filesystems,
snapshots, RAID, or backups. Full-disk encryption and destruction of the old
medium are the reliable remedies.

## Hardening checklist

- [ ] Enable full-disk encryption before storing health records.
- [ ] Keep the operating system, Qt, libpq, PostgreSQL, and libsodium patched.
- [ ] Lock the vault when you leave the machine.
- [ ] Keep the recovery phrase on paper in a safe place, not in a password
      manager, shell history, environment variable, or screenshot.
- [ ] Treat encrypted backups as sensitive; store them on encrypted media.
- [ ] Test that the phrase opens a backup before deleting the only copy.
- [ ] Do not run the application as root.
- [ ] Keep the PostgreSQL socket private to your account.
- [ ] After migrating an old plaintext cluster, remove it only after verifying
      the new vault, and understand that deletion is not secure erasure.
- [ ] Do not disable core-dump limits or the idle lock.

## Audit status

There has been no independent third-party security audit of this project. The
absence of a published advisory is not proof that the code is free of problems.
Dependency alerts cover known CVEs in libraries, not logic flaws in this
application. Treat design documents as intent and verify the build you run.

## Related pages

- [Security Reporting](Security-Reporting)
- [Security Researchers](Security-Researchers)
- [Verification](Verification)
- [Architecture](Architecture)
- [Support](Support)
