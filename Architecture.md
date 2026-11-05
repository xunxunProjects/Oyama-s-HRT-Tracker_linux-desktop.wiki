# Architecture

This page describes the 0.6.0 architecture. Design intent lives in
[`docs/superpowers/specs/`](https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop/tree/main/docs/superpowers/specs);
this page describes the implemented components and their boundaries.

> **Do not contact the developer for support. Read the man pages, the
> documentation in `docs/`, and the GitHub wiki first; only open a GitHub issue
> if those do not answer your question.** See [Support](Support).

## Components

```text
Qt/QML app (app/)
  AppController, UiPreferences, CaptureGuard, PanicLockPage
        |
        v
Storage C++ layer (storage/)
  VaultStore, repositories, strict codecs, migrations,
  LocalCluster, backup import/export, legacy migration
        |
        v
C ABI (vault/)
  oyama_vault_*: Argon2id KEK, wrapped DEK, AEAD records
        |
        v
libpq  --- Unix socket --->  local PostgreSQL
                              vault_meta + vault_records

CLI (cli/)  --- same storage/vault path --->  same database

C99 PK core (core/)  <--- app and tests
```

There is no network listener, no account service, no cloud sync, and no
telemetry.

## Repository map

| Path | Responsibility |
| --- | --- |
| `core/` | Stable C99 pharmacokinetic model and tests |
| `vault/` | C99 encrypted-vault ABI, libpq/libsodium implementation, BIP39 |
| `storage/` | C++ storage API, migrations, repositories, cluster lifecycle, backups |
| `cli/` | `oyama-hrt-cli` commands and process hardening |
| `app/` | Qt 6/QML desktop shell |
| `keyd/` | `oyama-keyd` reference daemon |
| `deploy/xen/` | Reference Xen UI/key guest configuration |
| `security/` | C99 security modules: mem, panic, capture, vchan, keyproto |
| `third_party/` | Pinned source metadata and vendored build output (not committed) |
| `man/` | Manual pages |
| `docs/` | Repository documentation |

## Vault boundary

The database never sees a plaintext record or the data encryption key. It sees:

- `vault_meta` — one row with the format version, Argon2id parameters and salt,
  AEAD algorithm, wrap nonce, and the wrapped data encryption key;
- `vault_records(id uuid PRIMARY KEY, blob bytea)` — one authenticated,
  versioned ciphertext blob per logical record.

At setup:

1. The application generates a random DEK.
2. The recovery phrase is normalized and passed through Argon2id to derive a
   KEK.
3. The KEK wraps the DEK; the wrapped DEK and KDF parameters are stored in
   `vault_meta`.
4. On unlock, the phrase derives the KEK, unwraps the DEK, and keeps it in
   memory.
5. On lock, the DEK is zeroed and freed.

Record IDs remain clear so a record can be addressed. The UUID, format version,
and algorithm are bound into the record AAD, so swapping ciphertexts between
rows fails authentication.

PostgreSQL cannot filter or sort encrypted payloads. Repositories scan the
requested record kind, decrypt in memory, filter by mode, and sort there. This
is intentionally simple for personal data volumes.

## Local PostgreSQL

- Unix-domain socket only; no TCP host is accepted.
- Peer/ident authentication; no database password is stored or prompted.
- One connection belongs to one thread.
- Writes run in transactions.
- The application-managed cluster is created with `initdb`, started and stopped
  with `pg_ctl`, and listens with `listen_addresses = ''`.
- The application never installs PostgreSQL packages.

## Desktop shell

`AppController` loads `AppConfig`, starts a managed cluster when needed, checks
for legacy plaintext data before applying migrations, and shows the vault gate.
Only after unlock does it open repositories through `VaultStore`, read the
current mode's doses, convert them to `oyama_pk_dose`, and call
`oyama_pk_simulate`.

The QML shell is a single window with a sidebar, a page header, and Overview,
Add dose, History, and Settings pages. The vault gate is drawn above the shell.
The `full` profile adds the panic page and capture overlay.

## Security profiles

The profile is a compile-time choice:

| Profile | Modules |
| --- | --- |
| `off` | Vault, idle lock; no compiler hardening or full-only modules |
| `standard` | Vault, idle lock, compiler hardening, BIP39 |
| `full` | All of `standard` plus panic lock, capture guard, `oyama-keyd` |

`oyama-hrt-cli version --verbose` reports the profile. See [Security](Security)
for behavior and limits.

## Key isolation topology

The `full` profile includes a reference two-guest topology:

```text
dom0: Xen toolstack, optional display server
  |
  | vchan / Unix socket
  v
UI guest (oyama-ui): app, Qt, PostgreSQL client, capture guard; intended to hold no DEK
  |
  | PostgreSQL Unix socket
  v
Key guest (oyama-key): oyama-keyd, minimal rootfs; intended to own DEK and vault metadata
```

The key protocol has a fixed 16-byte header, `OKEY` magic, little-endian
integers, bounded operations, and a 1 MiB maximum frame. The reference
deployment is under `deploy/xen/`. In 0.6.0 the application does not route every
key operation through the daemon by default; treat the topology as a reference,
not a hardened appliance. dom0 can read guest memory; real dom0 resistance
requires SEV-SNP or TDX.

## Migrations

Migrations live in `storage/migrations/` and are named `NNNN_name.sql`. The
runner:

1. loads and sorts files, rejecting malformed names and duplicate versions;
2. takes `pg_advisory_xact_lock`;
3. creates `schema_migrations` if needed;
4. rejects an applied file whose checksum changed, or an applied version whose
   file disappeared;
5. applies every pending file in one transaction and records its checksum.

Migrations are forward-only. A destructive change needs an export/rebuild plan;
never edit an already-applied file.

## Backups

The CLI exports an encrypted `OYAMAEBK` v1 envelope by default, or the
upstream-compatible `oyama-hrt-complete-backup` v1 JSON with `--plaintext`.
Import validates the file and merges in one transaction. See
[Backup Format](Backup-Format) for the envelope and merge rules.

## Legacy migration

For a managed plaintext cluster, `db migrate-vault` creates a sibling cluster at
`<data_dir>-migrate`, applies the vault schema, imports every row in one
transaction, compares canonical SHA-256 digests, and promotes only after
verification. The old directory is renamed to
`<data_dir>-plaintext-<UTC timestamp>`. It is not erased.

For an existing server, export with the old binary and import the JSON with
`--plaintext`.

## Build and supply chain

The default build uses system packages. `OYAMA_THIRD_PARTY=vendored` builds from
pinned source archives with SHA-256 checksums; `scripts/bootstrap-third-party.sh`
supports an offline cache. The generated CycloneDX SBOM is
`third_party/sbom.json`. Qt 6.4 is the default; Qt 5.15.2 is an optional
compatibility build. See [Building](Building) and [Dependencies](Dependencies).

## Related pages

- [Security](Security)
- [Storage Schema](Storage-Schema)
- [Backup Format](Backup-Format)
- [Pharmacokinetic Core Formulas](Pharmacokinetic-Core-Formulas)
- [Developers](Developers)
- [Testing](Testing)
