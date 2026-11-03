# Verification

This page documents the real 0.6.0 release verification scheme. Verify before
you install or run any archive.

> **Do not contact the developer for support. Read the man pages, the
> documentation in `docs/`, and the GitHub wiki first; only open a GitHub issue
> if those do not answer your question.** See [Support](Support). Report a
> verification failure privately if you believe the release was tampered with;
> do not post hashes or exploit details in a public issue.

## Release key

The 0.6.0 release is signed with:

```text
xunxunProjects <project@mahiro.uk>
D8673DAE5E8222E597564DC20BAE60175E7820DB
```

The fingerprint, grouped for reading, must be exactly:

```text
D867 3DAE 5E82 22E5 9756  4DC2 0BAE 6017 5E78 20DB
```

Import and check it:

```sh
gpg --recv-keys D8673DAE5E8222E597564DC20BAE60175E7820DB
gpg --fingerprint D8673DAE5E8222E597564DC20BAE60175E7820DB
```

Do not trust a key just because `gpg` reports a good signature. Check the
fingerprint against the value above.

## The checksum file

`SHA512SUMS` contains **10 entries**:

- nine platform archives:
  - `linux/` — `off`, `standard`, `full`;
  - `freebsd/` — `off`, `standard`, `full`;
  - `openbsd/` — `off`, `standard`, `full`;
- one source tarball: `oyama-hrt-tracker-0.6.0.tar.gz`.

Each line is a SHA-512 digest followed by a path relative to the release
directory, for example:

```text
<128 hex characters>  ./linux/oyama-hrt-tracker-0.6.0-linux-amd64-standard.tar.gz
```

`SHA512SUMS` does not cover the `sigs/` files, the README, `VERIFYING.md`,
`NOTICE-NetBSD.md`, or the release notes. Those files have their own signatures.

## Per-file signatures

Detached, ASCII-armoured signatures are stored under `sigs/`, mirroring the
release tree. Every signed file has a matching `.sig` at the same relative path
with `.sig` appended:

| File | Signature |
| --- | --- |
| `SHA512SUMS` | `sigs/SHA512SUMS.sig` |
| `linux/oyama-hrt-tracker-0.6.0-linux-amd64-off.tar.gz` | `sigs/linux/oyama-hrt-tracker-0.6.0-linux-amd64-off.tar.gz.sig` |
| `freebsd/oyama-hrt-tracker-0.6.0-freebsd-amd64-standard.tar.gz` | `sigs/freebsd/oyama-hrt-tracker-0.6.0-freebsd-amd64-standard.tar.gz.sig` |
| `openbsd/oyama-hrt-tracker-0.6.0-openbsd-amd64-full.tar.gz` | `sigs/openbsd/oyama-hrt-tracker-0.6.0-openbsd-amd64-full.tar.gz.sig` |
| `oyama-hrt-tracker-0.6.0.tar.gz` | `sigs/oyama-hrt-tracker-0.6.0.tar.gz.sig` |

The same naming rule applies to `README.md`, `NOTICE-NetBSD.md`,
`RELEASE-NOTES-0.6.0.md`, and `VERIFYING.md`.

On the GitHub release page, each asset is also published with a flat
`<asset-name>.sig` next to it. The `sigs/` tree is the canonical mirrored
layout used inside the release bundle.

## Verify an individual archive

From the release directory containing the archive and `sigs/`:

```sh
gpg --verify sigs/linux/oyama-hrt-tracker-0.6.0-linux-amd64-standard.tar.gz.sig \
             linux/oyama-hrt-tracker-0.6.0-linux-amd64-standard.tar.gz
```

A valid result reports a good signature from
`xunxunProjects <project@mahiro.uk>`.

Then verify the checksum file itself:

```sh
gpg --verify sigs/SHA512SUMS.sig SHA512SUMS
sha512sum -c SHA512SUMS
```

All lines must report `OK`. If any line reports `FAILED`, stop and do not
install the file.

## Verify a complete download bundle

The release page publishes `oyama-hrt-tracker-0.6.0-release.tar.gz`, a single
bundle for flat GitHub asset downloads. It contains the complete release
directory, including `SHA512SUMS` and the mirrored `sigs/` tree.

```sh
# 1. Verify the bundle signature.
gpg --verify oyama-hrt-tracker-0.6.0-release.tar.gz.sig \
             oyama-hrt-tracker-0.6.0-release.tar.gz

# 2. Extract it.
tar xzf oyama-hrt-tracker-0.6.0-release.tar.gz
cd oyama-hrt-tracker-0.6.0

# 3. Verify every checksum and the checksum file signature.
sha512sum -c SHA512SUMS
gpg --verify sigs/SHA512SUMS.sig SHA512SUMS
```

Then verify the individual archive you intend to install, using its `sigs/`
path as shown above.

## Before installing

1. Check the fingerprint.
2. Check the archive signature.
3. Check `sha512sum -c SHA512SUMS`.
4. Extract the archive and confirm the files.
5. Run `oyama-hrt-cli version --verbose` and confirm:
   - `oyama-hrt-cli 0.6.0`;
   - `security-profile:` matches the archive you chose.

If any check fails, do not run the binary. Delete the download and fetch it
again from the release page. If the failure persists, report it privately
through [Security Reporting](Security-Reporting).

## Archive contents

| Profile | Files |
| --- | --- |
| `off` | `oyama-hrt-cli`, `oyama-hrt-app`, `oyama-hrt-cli.1`, `oyama-hrt-app.1` |
| `standard` | Same as `off` |
| `full` | Same as `off`, plus `oyama-keyd` |

Archives are flat: extracting creates the files directly in the current
directory. There is no installer and no embedded package manager.

## What is not signed

- The GitHub web page itself.
- A mirror or a distribution package rebuilt by someone else.
- A binary you built from source, unless you sign it yourself.
- A backup file you created; backups are authenticated by the vault envelope,
  not by the release key.

## Related pages

- [Installation](Installation)
- [Security Reporting](Security-Reporting)
- [Release Notes](Release-Notes)
- [Support](Support)
