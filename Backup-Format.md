# Backup format

This page describes backups in version `0.5.1`.

## Encrypted backups (default)

`backup export FILE` writes an `OYAMAEBK` v1 envelope:

```text
magic "OYAMAEBK" | version | alg | reserved
u32 opslimit | u32 memlimit | salt[16] | nonce[12|24]
ciphertext | tag[16]
```

The AAD is the header through the nonce. Header fields, algorithm
availability, nonce length, and KDF bounds are checked before Argon2id. The
vault phrase is used unless `--backup-phrase-stdin` supplies a separate
backup phrase. The file mode is `0600`.

Wrong phrases and tampered or truncated files are rejected before any database
write.

## Plaintext backups

`backup export --plaintext FILE` writes the upstream
`oyama-hrt-complete-backup` JSON v1 format. It contains health data in clear
text and is provided for interoperability only. The CLI prints a warning and
writes mode `0600`.

Plaintext import requires `--plaintext`.

## Merge rules

- `updatedAt` last-write-wins for events, labs, and dose templates.
- Tombstones use a 5-minute future tolerance, a 180-day TTL, and a
  5000-per-kind cap.
- Quick doses, supplies, and plan items have no upstream timestamps. If the
  same ID exists locally, that whole category is blocked rather than
  overwritten silently.
- Each category is validated independently; blocked categories leave local
  data untouched while other categories still merge.
- Import runs in one transaction, so a failure leaves the database unchanged.

## IDs and labs

- Record IDs must be UUIDs. Non-UUID IDs are rejected.
- A lab result without an assay is imported as `immuno`.

## Birth year extension

The plaintext JSON includes the optional `birthYear` extension. Upstream
ignores it, so a round-trip through the upstream app loses that field. The
CLI preview reports it.

## Related pages

- [Usage](Usage)
- [CLI-Reference](CLI-Reference)
- [Troubleshooting](Troubleshooting)