# Storage schema

This page describes the database schema used by version `0.5.1`. Migrations live
in `storage/migrations/` and are forward-only.

## Application tables

### `vault_meta`

One row. Stores the KDF parameters, salt, nonce, and wrapped DEK. No health
records are stored here.

### `vault_records`

- `id uuid PRIMARY KEY`
- `blob bytea NOT NULL`

Every health record is encrypted before it reaches this table. The row UUID is
the only clear-text field and is bound into the record AAD.

## Legacy plaintext tables (0001/0002)

These exist only in pre-vault clusters and are removed by the vault migration:

- `settings`
- `dose_events`
- `lab_results`
- `dose_templates`
- `quick_doses`
- `supplies`
- `plan_items`
- `tombstones`
- `preferences`

## Migrations

| File | Purpose |
| --- | --- |
| `0001_initial_schema.sql` | plaintext schema and indexes |
| `0002_settings_timestamps.sql` | `weight_updated_at`, `birth_year_updated_at` |
| `0003_vault_schema.sql` | `vault_meta`, `vault_records` |

The runner:

1. loads and sorts files, rejecting malformed names and duplicate versions;
2. takes `pg_advisory_xact_lock`;
3. creates `schema_migrations` if needed;
4. rejects an applied file whose checksum changed;
5. applies every pending file in one transaction and records its checksum.

Migrations are forward-only. A destructive change needs an export/rebuild plan.

## Record kinds

Encrypted records carry a `kind` field. The vault-backed repositories decode
and filter by kind in memory:

- `settings`
- `dose_event`
- `lab_result`
- `dose_template`
- `quick_dose`
- `supply`
- `plan_item`
- `tombstone`
- `preference`

## Connection rules

- PostgreSQL is reached through a Unix-domain socket only.
- No TCP host is accepted.
- One `Connection` belongs to one thread.
- All writes run in a `Transaction`.

## Related pages

- [Architecture](Architecture)
- [Backup-Format](Backup-Format)
- [Developers](Developers)