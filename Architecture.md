# Architecture

This page describes version `0.5.0`.

## Components

```text
app/        C++20 + Qt 6/QML
  AppController, QML views, vault gate, charts, dialogs

storage/    C++20 + libpq + libsodium
  VaultStore, strict codecs, Vault* repositories, migrations,
  legacy migration/promotion, encrypted backups

vault/      C99
  oyama_vault ABI, Argon2id, DEK wrapping, record AEAD

core/       C99
  pharmacokinetic model, units, calibration, deterministic math

cli/        C++20
  database lifecycle, vault commands, doses, settings, backup
```

The C99 core has no I/O and no global state. The storage layer owns libpq and
libsodium. The Qt shell calls `VaultStore` through C++ and never sees the data
encryption key.

## Vault boundary

PostgreSQL stores two application tables:

```sql
vault_meta(
  id boolean primary key default true check (id),
  format_version integer not null,
  kdf_algorithm text not null,
  kdf_salt bytea not null,
  kdf_opslimit bigint not null,
  kdf_memlimit bigint not null,
  record_algorithm text not null,
  wrap_nonce bytea not null,
  wrapped_dek bytea not null,
  created_at bigint not null,
  updated_at bigint not null
);

vault_records(
  id uuid primary key,
  blob bytea not null
);
```

The legacy 0001/0002 tables remain in the schema for upgrade history, but the
0.5.0 application does not read or write them.

### Setup

1. Generate a random 32-byte DEK and a 16-byte salt.
2. Derive a 32-byte KEK from the seven-word phrase with Argon2id13
   (`opslimit=3`, `memlimit=64 MiB`).
3. Wrap the DEK with AES-256-GCM, or XChaCha20-Poly1305 when AES is not
   available.
4. Store the salt, KDF parameters, algorithm, nonce, and wrapped DEK in
   `vault_meta`.

The DEK is allocated with `sodium_malloc`, zeroed on lock/close, and never
crosses the C ABI. Changing the phrase derives a new KEK and re-wraps the same
DEK; it does not re-encrypt every record.

### Record format

```text
u8 version | u8 alg | u8 nonce_len | u8 reserved
nonce[nonce_len] | ciphertext | tag[16]
```

The plaintext envelope is:

```text
u32 kind_len | kind | u64 updated_at_ms | u32 payload_len | payload
```

The AAD binds `oyama-vault-record-v1`, the 16-byte row UUID, the format
version, and the algorithm. Moving a blob to another row, or changing the
ciphertext, fails authentication.

The record kinds are `settings`, `preferences`, `dose_event`, `lab_result`,
`dose_template`, `quick_dose`, `supply`, `plan_item`, and `tombstone`.
Settings and preferences use fixed singleton UUIDs; other records use random
UUIDs.

## Data flow

1. `AppController` loads the app config and starts the managed cluster if
   needed.
2. Legacy detection runs **before** migration 0003. A managed legacy cluster
   enters the migration flow; an existing server is refused.
3. `VaultStore` opens the database and reports `Uninitialized`, `Locked`, or
   `Unlocked`.
4. The QML gate shows setup, unlock, unavailable, or migrating.
5. Repositories scan `vault_records`, decrypt, validate with strict codecs,
   filter by mode, and sort in memory. SQL no longer participates in business
   queries.
6. Writes encode the record, seal it with the DEK, and upsert one row.

This design trades SQL filtering for a small, auditable key boundary. Personal
record counts are small enough that in-memory filtering is not a bottleneck.

## Legacy migration

The old cluster is read-only. The target is `<data_dir>-migrate`. The importer
uses one target transaction, clears any previous partial attempt, copies every
row, and verifies a canonical SHA-256 projection of logical records.

Promotion uses directory names as the journal:

- old only, no plaintext sibling: clean;
- old + target, no plaintext sibling: target pending;
- old + one plaintext sibling: promoted;
- target only + one plaintext sibling: finish promotion;
- more than one plaintext sibling or an ambiguous layout: manual review.

All renames happen after both clusters are stopped. The old directory becomes
`<data_dir>-plaintext-<UTC timestamp>`; the target becomes `<data_dir>`. The
configuration file is not rewritten.

## Backups

`oyama-hrt-cli backup export` writes an `OYAMAEBK` v1 envelope:

```text
magic "OYAMAEBK" | version | alg | reserved
u32 opslimit | u32 memlimit | salt[16] | nonce[12|24]
ciphertext | tag[16]
```

The AAD is the header through the nonce. Header fields, algorithm availability,
nonce length, and KDF bounds are checked before Argon2id. The importer merges
with the same last-write-wins and tombstone rules as the upstream JSON format.

## Trust boundaries

- The Unix socket is the only database transport; no TCP listener is opened.
- Peer authentication maps the database connection to the local account.
- The recovery phrase is the only secret the user supplies; it must never be
  logged, placed in argv, or copied to the clipboard by the application.
- The database process sees ciphertext records, not the DEK.
- A same-user process while unlocked is outside the vault's protection.

See [Security](Security) for the threat model and [Developers](Developers) for
module-level invariants.
