# Developers

This page is for people changing the Linux/BSD desktop codebase. Start with
[Architecture](Architecture) for the component map, [Building](Building) for
the exact build commands, and [Security](Security) for the threat model before
touching storage or cryptography.

The current source version is `0.5.0`. Development happens on branches and
lands through pull requests into `main`.

## Repository layout

| Path | Responsibility |
| --- | --- |
| `core/` | C99 pharmacokinetic model and its C ABI |
| `vault/` | C99 encrypted-vault ABI, Argon2id, AEAD, records, transactions |
| `storage/` | C++20 PostgreSQL access, vault wrapper, codecs, repositories, migration, backup |
| `cli/` | `oyama-hrt-cli` command surface |
| `app/` | Qt 6/QML desktop shell and `AppController` |
| `tools/compare/` | Comparison harness against the upstream model |
| `storage/migrations/` | Forward-only SQL migrations, including `0003_vault_schema.sql` |
| `docs/superpowers/` | Design and implementation records |
| `docs/security/` | Vulnerability-report template |

## Non-negotiable invariants

1. **The database never sees plaintext health records.** Encryption happens
   before libpq. Do not add a repository that writes plaintext columns or sends
   the DEK to PostgreSQL.
2. **The phrase never reaches disk, argv, logs, or the clipboard.** Only the
   setup screen may display it. Normalize only inside memory and zero temporary
   buffers when the API allows it.
3. **Every record is bound to its row UUID and format.** Do not remove the AAD
   or reuse a nonce. A fresh nonce is required for every encryption.
4. **Strict codecs are a security boundary.** Malformed or unknown fields must
   throw; never silently drop a row.
5. **Legacy migration is all-or-nothing.** Import inside one transaction,
   verify canonical SHA-256 digests, and only then promote the target cluster.
6. **Backups are encrypted by default.** Plaintext export requires the explicit
   `--plaintext` path and must keep the warning.

## Build and test

```sh
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug
cmake --build build -j"$(nproc)"
ctest --test-dir build --output-on-failure
```

If PostgreSQL server tools are not on `PATH`:

```sh
PG_BINDIR=/usr/lib/postgresql/18/bin \
  ctest --test-dir build --output-on-failure
```

The current full suite has 31 tests. Integration tests return `77` (skip) when
`initdb`/`pg_ctl` are unavailable. Sanitizer builds are described in
[Building](Building).

## Changing the vault format

Treat format changes as a compatibility event:

- bump `OYAMA_VAULT_RECORD_VERSION` or the metadata format version;
- keep old readers able to reject unknown formats cleanly;
- add a round-trip test, a tamper test, and a wrong-key test;
- update [Architecture](Architecture) and the design document;
- write a migration or a re-encryption path before writing new records.

Do not change the KDF parameters silently. Production setup uses Argon2id13
with `opslimit = 3` and `memlimit = 64 MiB`; lower parameters are test-only.

## Changing legacy migration or promotion

The directory names are the journal. `TargetPending`, `Promoted`, and
`ManualReview` are defined in [Architecture](Architecture). Any change must
preserve these rules:

- never start a half-promoted cluster;
- stop both clusters before either rename;
- keep the old cluster untouched before promotion;
- make a crash between the two renames resumable;
- refuse ambiguous directory states instead of guessing.

Add a test for the interruption point you touched, not only the happy path.

## Pull requests

- One logical change per branch.
- Include tests with the change; a bug fix needs a regression test that failed
  before the fix.
- Run the full suite, not only the touched test.
- Update the relevant wiki page or design note when behaviour changes.
- Do not include real health data, recovery phrases, tokens, or personal paths
  in commits, screenshots, or logs.
- Use the repository's pull request template if one exists. If it does not,
  describe the problem, the change, the security impact, and the verification.

Security reports do not go in pull requests. Use the private advisory link in
[Security](Security).

## Related pages

- [Architecture](Architecture)
- [Building](Building)
- [Dependencies](Dependencies)
- [Security](Security)
- [AI-Contributors](AI-Contributors)
