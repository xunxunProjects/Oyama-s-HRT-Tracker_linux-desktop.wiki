# Security

This application stores health information. Treat a local installation as
sensitive even though the vault encrypts records at rest. Keep the operating
system, the database, and the backup media private.

## Reporting a vulnerability

Do **not** open a public issue, discussion, or pull request for a security
problem. Use GitHub's private advisory form:

<https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop/security/advisories/new>

Include the version or commit, the operating system and backend, reproduction
steps, and what an attacker could do. Use synthetic records and a throwaway
database; never access data that is not yours. Reports may be written in
English.

The maintainers aim to acknowledge a report within seven days, fix confirmed
problems with a regression test, and publish an advisory once users can update.
Please allow a reasonable window before public disclosure. The canonical
policy, scope, and supported versions are in
[`SECURITY.md`](https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop/blob/main/SECURITY.md).
Use [Security-Reporting](Security-Reporting) to choose a template for a
Critical/RCE, High, Medium, Low, information-disclosure, access-control,
privacy, cryptographic, dependency, or denial-of-service finding.

## What the vault protects

- **Records at rest.** Dose, lab, settings, preferences, tombstones, and JSON
  records are encrypted with AES-256-GCM or XChaCha20-Poly1305 before libpq
  sends them to PostgreSQL. The database stores `vault_records.blob` and the
  vault metadata, not plaintext records.
- **The data key.** A random 32-byte data encryption key is wrapped by a key
  derived from the seven-word phrase with Argon2id. The data key exists in
  memory only while the vault is unlocked.
- **Row binding.** The record AAD binds the row UUID, format version, and
  algorithm. Swapping a ciphertext between rows or modifying it fails
  authentication.
- **Backups.** The default `OYAMAEBK` backup envelope uses Argon2id and an
  AEAD; the KDF parameters are bounded before a password hash is attempted.
  Wrong phrases and tampered files are rejected before a database write.
- **Local-only transport.** PostgreSQL uses a Unix socket with peer
  authentication. The application opens no TCP listener.

## What the vault does not protect

- **A malicious same-user process while unlocked.** A process that can act as
  your local account can read `/proc/<pid>/mem`, speak to the same PostgreSQL
  socket, observe input, or wait for you to unlock. Application-level
  encryption cannot stop a live attacker with your privileges.
- **Cold boot, memory freezing, DMA, or physical access.** Keys and plaintext
  exist in memory while the vault is unlocked. The application zeros its own
  key on lock and quit, but it cannot promise that Qt, libpq, PostgreSQL, the
  kernel page cache, swap, a core dump, or a hibernation image never held a
  copy.
- **A compromised OS, kernel, firmware, or PostgreSQL server.**
- **A lost phrase.** There is no escrow, recovery service, or back door.
- **The old plaintext cluster.** A pre-vault data directory remains a separate
  exposure until it is removed or protected. Deleting files is not guaranteed
  erasure on SSDs, copy-on-write filesystems, snapshots, RAID, or backups.

## Hardening a local installation

- [ ] Enable full-disk encryption (for example LUKS2) before entering health
      data.
- [ ] Keep the OS, Qt, libpq, PostgreSQL, and libsodium packages patched.
- [ ] Lock the vault when you leave the machine. The application also locks
      after 15 minutes of inactivity and on quit.
- [ ] Keep the recovery phrase on paper in a safe place. Do not put it in a
      shell history, environment variable, screenshot, or clipboard.
- [ ] Do not run the application as root.
- [ ] Keep the PostgreSQL socket directory private to your account.
- [ ] Store encrypted backups on encrypted media and test the phrase before
      deleting the only copy.
- [ ] After migrating an old plaintext cluster, verify the new vault first,
      then remove the `<data_dir>-plaintext-<timestamp>` directory. Understand
      that deletion is not secure erasure on every filesystem.
- [ ] Do not disable the application's dump/core limits or idle lock.

## If something goes wrong

1. Lock the vault and stop the application.
2. Stop the managed PostgreSQL cluster:
   `oyama-hrt-cli db stop`.
3. If a phrase or key may have leaked, create a new vault and migrate or
   re-import the data with a new phrase. Rotating the phrase alone does not
   re-encrypt records that an attacker already copied.
4. Preserve logs and the database before cleaning up, and follow the private
   advisory process.
5. Restore from a known-good encrypted backup if records were modified. Do not
   delete evidence before the impact is understood.

## Scope and honesty

There has been no independent third-party security audit of this project.
The absence of a published advisory is not proof that the code is free of
problems. Dependency alerts cover known CVEs in libraries, not logic flaws in
this application. Treat the design documents as intent and verify the behavior
of the build you actually run.

Related pages: [Security-Researchers](Security-Researchers),
[Security-Reporting](Security-Reporting), [Architecture](Architecture),
[Usage](Usage).
