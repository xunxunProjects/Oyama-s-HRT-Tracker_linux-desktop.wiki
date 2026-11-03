# Storage schema

This page describes the PostgreSQL schema shipped with 0.6.0. Migrations live in
`storage/migrations/` and are forward-only. The runner records a checksum for
each applied file.

> **Do not contact the developer for support. Read the man pages, the
> documentation in `docs/`, and the GitHub wiki first; only open a GitHub issue
> if those do not answer your question.** See [Support](Support).

## Migration files

| Version | File | Purpose |
| --- | --- | --- |
| 0001 | `0001_initial_schema.sql` | Legacy plaintext application tables |
| 0002 | `0002_settings_timestamps.sql` | Adds weight and birth-year timestamps |
| 0003 | `0003_vault_schema.sql` | `vault_meta` and `vault_records` |

After a vault is created, the application reads and writes the vault tables, not
the plaintext tables. The plaintext tables are retained for legacy import and
old clusters.

The runner creates `schema_migrations` itself:

| Column | Type | Notes |
| --- | --- | --- |
| `version` | `integer` | Primary key, parsed from the file name |
| `name` | `text` | Migration file name |
| `checksum` | `text` | 64-bit FNV-1a checksum of the file |
| `applied_at` | `timestamptz` | Defaults to `now()` |

## Vault tables

### `vault_meta`

One row. It stores the parameters needed to unwrap the data key.

| Column | Type | Notes |
| --- | --- | --- |
| `id` | `boolean` | Primary key, `CHECK (id)` |
| `format_version` | `integer` | Vault format version |
| `kdf_algorithm` | `text` | Argon2id identifier |
| `kdf_salt` | `bytea` | KDF salt |
| `kdf_opslimit` | `bigint` | Argon2id operations limit |
| `kdf_memlimit` | `bigint` | Argon2id memory limit |
| `record_algorithm` | `text` | AEAD algorithm identifier |
| `wrap_nonce` | `bytea` | Nonce used to wrap the DEK |
| `wrapped_dek` | `bytea` | DEK encrypted by the KEK |
| `created_at` | `bigint` | Unix milliseconds |
| `updated_at` | `bigint` | Unix milliseconds |

The database never receives the plaintext DEK, the KEK, or the recovery phrase.

### `vault_records`

One authenticated ciphertext per logical record.

| Column | Type | Notes |
| --- | --- | --- |
| `id` | `uuid` | Primary key; bound into the AAD |
| `blob` | `bytea` | Versioned ciphertext |

The row UUID is the only clear record identifier. The record kind, mode,
timestamps, and payload are inside the encrypted blob.

## Legacy plaintext tables

These tables exist for pre-vault clusters and legacy import. The current
application does not use them as its primary store after a vault exists.

### `settings`

| Column | Type | Notes |
| --- | --- | --- |
| `id` | `boolean` | Primary key, `CHECK (id)`; singleton row |
| `body_weight_kg` | `double precision` | `> 0` when present |
| `birth_year` | `integer` | 1900–2200 when present |
| `pk_params` | `jsonb` | Object when present |
| `pk_params_updated_at` | `bigint` | Unix milliseconds |
| `calibration_method` | `text` | `off`, `ekf`, `ou_kalman`, `mipd`; default `mipd` |
| `calibration_history_mode` | `text` | `forward` or `retrospective`; default `retrospective` |
| `updated_at` | `bigint` | Unix milliseconds |
| `weight_updated_at` | `bigint` | Added by 0002 |
| `birth_year_updated_at` | `bigint` | Added by 0002 |

### `dose_events`

| Column | Type | Notes |
| --- | --- | --- |
| `id` | `uuid` | Primary key |
| `mode` | `text` | `transfem` or `transmasc` |
| `route` | `text` | Route name |
| `ester` | `text` | Ester or drug name |
| `time_h` | `double precision` | Model time in hours |
| `dose_mg` | `double precision` | Dose in mg |
| `extras` | `jsonb` | Object, default `{}` |
| `updated_at` | `bigint` | Nullable |
| `created_at` | `bigint` | Unix milliseconds |

Indexes: `(mode, time_h)` and `(updated_at)`.

### `lab_results`

| Column | Type | Notes |
| --- | --- | --- |
| `id` | `uuid` | Primary key |
| `mode` | `text` | `transfem` or `transmasc` |
| `time_h` | `double precision` | Model time in hours |
| `value` | `double precision` | Result |
| `unit` | `text` | Unit |
| `assay` | `text` | `immuno` or `lcms` |
| `updated_at` | `bigint` | Nullable |
| `created_at` | `bigint` | Unix milliseconds |

Indexes: `(mode, time_h)` and `(updated_at)`.

### JSON record tables

`dose_templates`, `quick_doses`, `supplies`, and `plan_items` share this shape:

| Column | Type | Notes |
| --- | --- | --- |
| `id` | `uuid` | Primary key |
| `mode` | `text` | `transfem` or `transmasc` |
| `payload` | `jsonb` | Object |
| `updated_at` | `bigint` | Nullable |

Each table has a `(mode)` index.

### `tombstones`

| Column | Type | Notes |
| --- | --- | --- |
| `kind` | `text` | Record kind |
| `record_id` | `uuid` | Deleted record |
| `deleted_at` | `bigint` | Unix milliseconds |

Primary key: `(kind, record_id)`. Index: `(deleted_at)`.

### `preferences`

| Column | Type | Notes |
| --- | --- | --- |
| `key` | `text` | Primary key |
| `value` | `jsonb` | Preference value |
| `updated_at` | `bigint` | Unix milliseconds |

## Migration rules

- File names are `NNNN_name.sql`; versions must be unique and ordered.
- Applied files are checksummed. Editing an applied migration is rejected.
- A missing applied file is rejected.
- All pending migrations apply in one transaction.
- Migrations are forward-only; a destructive change needs an export/rebuild
  plan.
- The runner takes `pg_advisory_xact_lock` before applying.

Do not edit an applied migration to "fix" a database. Add a new migration
instead.

## What PostgreSQL can see

- Row UUIDs.
- Ciphertext lengths and row counts.
- `vault_meta` KDF parameters and the wrapped DEK.
- The schema and migration checksums.
- Access times and database size.

It cannot see record kinds, modes, timestamps, payloads, the DEK, the KEK, or
the phrase. Metadata analysis is still possible from row counts and sizes; the
vault does not hide that the application is installed.

## Related pages

- [Backup Format](Backup-Format)
- [Architecture](Architecture)
- [Security](Security)
- [Developers](Developers)
