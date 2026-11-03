# Backup format

0.6.0 has two backup formats:

- **Encrypted `OYAMAEBK` v1** — the default for `backup export`.
- **Plaintext `oyama-hrt-complete-backup` v1 JSON** — the upstream-compatible
  format, written only with `--plaintext`.

Both carry the same logical data. The encrypted file is the normal choice.

> **Do not contact the developer for support. Read the man pages, the
> documentation in `docs/`, and the GitHub wiki first; only open a GitHub issue
> if those do not answer your question.** See [Support](Support).

## Encrypted `OYAMAEBK` v1 envelope

The file starts with the ASCII magic `OYAMAEBK`. The header is:

| Field | Size | Notes |
| --- | --- | --- |
| `magic` | 8 bytes | `OYAMAEBK` |
| `version` | 1 byte | `1` |
| `algorithm` | 1 byte | AES-256-GCM or XChaCha20-Poly1305 |
| `reserved` | 2 bytes | Must be zero |
| `opslimit` | 4 bytes | Argon2id operations limit |
| `memlimit` | 4 bytes | Argon2id memory limit |
| `salt` | 16 bytes | Fresh random salt |
| `nonce` | 12 or 24 bytes | Depends on the AEAD |
| `ciphertext` | variable | Sealed JSON |
| `tag` | 16 bytes | AEAD tag |

All integers are big-endian. The AAD is the full header through the nonce. The
phrase is normalized with `Passphrase::normalize` before derivation.

Validation before any Argon2id work:

- magic, version, algorithm, and reserved bytes;
- nonce length for the selected algorithm;
- `opslimit` in 1..10;
- `memlimit` in 8 MiB..256 MiB;
- a bounded file size (64 MiB) and JSON depth (64).

A wrong phrase, a tampered file, or a truncated file is rejected before the
database is written. The plaintext JSON exists in memory only.

## Plaintext upstream JSON

The top-level object is:

```json
{
  "format": "oyama-hrt-complete-backup",
  "formatVersion": 1,
  "createdAt": "2026-11-03T00:00:00Z",
  "mode": "transfem",
  "modes": {
    "transfem": { "...": "..." },
    "transmasc": { "...": "..." }
  },
  "weight": 70,
  "weightUpdatedAt": 0,
  "birthYear": 1995,
  "birthYearUpdatedAt": 0,
  "pkParams": {},
  "pkParamsUpdatedAt": 0,
  "calibration": {
    "method": "mipd",
    "historyMode": "retrospective"
  },
  "preferences": {}
}
```

`weight`, `birthYear`, `pkParams`, and their timestamps are optional. The
`birthYear` extension is local; upstream ignores it, so a round-trip through the
upstream application loses that field.

Each mode block contains:

| Key | Meaning |
| --- | --- |
| `events` | Dose events with timestamps |
| `labResults` | Lab results with timestamps |
| `doseTemplates` | Dose templates with timestamps |
| `quickDoses` | Quick doses, unstamped |
| `supplies` | Supplies, unstamped |
| `plan` | Plan items, unstamped |
| `deletions` | Tombstones by kind and record ID |

The plaintext file contains health data in clear text. The CLI prints a warning
and writes mode 0600. Use an encrypted volume or a pipe, not an ordinary disk.

## Merge rules

Import runs in one transaction; a failure leaves the database unchanged. Each
category is validated independently:

- **Stamped categories** (`events`, `labResults`, `doseTemplates`) use
  `updatedAt` last-write-wins. Ties are broken deterministically by a
  fingerprint comparison.
- **Tombstones** have a 5-minute future tolerance, a 180-day TTL, and a
  5000-per-kind cap. Tombstones delete matching local records.
- **Unstamped categories** (`quickDoses`, `supplies`, `plan`) have no upstream
  timestamp. If an incoming ID already exists locally, the whole category is
  **blocked** rather than overwriting silently.
- A blocked category leaves local data untouched while other categories may
  still merge.
- The preview reports `ok`, `error`, `issue`, `missing`, and `blocked` lines,
  plus per-mode counts and added/updated/skipped/removed statistics.

Lab records without an assay are imported as `immuno` because the local schema
requires an assay value. The local schema stores UUID record IDs, so non-UUID
IDs from another client are rejected rather than rewritten.

## CLI behaviour

```sh
oyama-hrt-cli --phrase-stdin backup export ~/backup.oyamaebk
oyama-hrt-cli --phrase-stdin backup export --plaintext ~/backup.json
oyama-hrt-cli --phrase-stdin backup preview ~/backup.oyamaebk
oyama-hrt-cli --phrase-stdin backup import ~/backup.oyamaebk
oyama-hrt-cli --phrase-stdin backup import --dry-run ~/backup.oyamaebk
oyama-hrt-cli --phrase-stdin backup import --plaintext ~/backup.json
```

- `export` uses the vault phrase unless `--backup-phrase-stdin` supplies a
  separate phrase.
- `preview` and `import` auto-detect encrypted files.
- A plaintext import requires `--plaintext`.
- `--dry-run` is only valid for `import`.
- The file must be a regular file; symlinks, directories, and oversized files
  are rejected.
- The output file is written with mode 0600.

## Limits

- Maximum backup file: 64 MiB.
- Maximum JSON nesting: 64 levels.
- Maximum entries per category: 20,000.
- Maximum record JSON depth: 16.
- Maximum `extras` and `pkParams`: 16 KiB each.
- Maximum preference value: 4 KiB.
- Dose maximum: 10,000 mg; time maximum: 1,500,000 hours.
- Weight range: 20–400 kg.

These bounds are validation limits, not recommendations.

## Recovery practice

1. Export an encrypted backup.
2. Store it on encrypted media.
3. Confirm the phrase opens it with `backup preview`.
4. Keep the paper phrase separate from the backup.
5. Re-test after a major upgrade.

A backup without the phrase is unrecoverable. A phrase without a backup cannot
restore deleted records. Keep both, separately, and test the pair before you
need it.

## Related pages

- [Storage Schema](Storage-Schema)
- [CLI Reference](CLI-Reference)
- [Usage](Usage)
- [Security](Security)
