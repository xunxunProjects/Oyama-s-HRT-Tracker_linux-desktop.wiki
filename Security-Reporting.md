# Vulnerability report templates

This page gives you a report shape for each kind of problem, so triage does
not start with a guessing game. It complements
[`SECURITY.md`](https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop/blob/main/SECURITY.md)
and [Security-Researchers](Security-Researchers); it does not change the
private disclosure policy.

**Report privately.** Use GitHub's private advisory form:
<https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop/security/advisories/new>.
Never open a public issue, discussion, or pull request with exploit details.

## Pick a mode

The labels route the report; they are not a final severity decision. The
maintainers may re-rate after reproducing it.

| Mode | Use it when | Subject prefix |
| ---- | ----------- | -------------- |
| Low-risk / hardening | A weakness with no direct exploit, or a small information leak | `[Low]` |
| Medium | Exploitation needs local access, a race, a non-default configuration, or user interaction | `[Medium]` |
| High | A practical exploit with serious confidentiality, integrity, or availability impact | `[High]` |
| Critical / RCE | Code execution, full vault bypass, mass data access, or full local compromise | `[Critical][RCE]` |
| Information disclosure | Records, phrases, keys, tokens, logs, database files, or metadata are exposed | `[Info leak]` |
| Access control | A boundary between OS users, database roles, the vault, or the CLI is crossed | `[Access control]` |
| Privacy / metadata | The design reveals more about a person than the documentation says | `[Privacy]` |
| Cryptographic | Nonce reuse, AAD confusion, key wrapping, KDF bounds, or backup envelope weakness | `[Crypto]` |
| Dependency / supply chain | A dependency advisory or build artifact matters for this application | `[Dependency]` |
| Denial of service | A logic flaw lets one local process exhaust a shared resource | `[DoS]` |

Do not use this page to report a wrong concentration estimate, a feature
request, or a problem in a third-party deployment.

## Common skeleton

```markdown
## Summary

One or two sentences: what is wrong, and what an attacker gains.

## Severity

Proposed mode and why. Mention anything that raises or lowers it.

## Affected version and environment

Version or commit, release archive, Linux or BSD, distribution, desktop session
(X11 or Wayland), Qt/libpq/PostgreSQL versions, backend (managed or existing),
and any non-default setting that matters.

## Vault state

Locked, unlocked, setup, migrating, or not configured. Say whether the issue
needs the phrase, the PostgreSQL socket, a local account, or physical access.

## Preconditions

Account, local access, configuration, migration state, race window, or user
interaction needed.

## Steps to reproduce

The shortest sequence that shows the problem. Use synthetic records and a
throwaway database.

## Evidence

Redacted command output, logs, screenshots, or a minimal test. State what was
not included and why. Never attach real health data, a phrase, a database file,
or a live key.

## Impact

What data or capability is exposed, for which users, whether it persists, and
whether it survives a lock, restart, or reboot.

## Suggested fix

Optional. A code path or configuration change helps, but do not spend time on a
patch before the report is triaged.

## Credit and disclosure

How you want to be credited, or whether you prefer to stay anonymous.
```

## Critical and RCE reports

Use this mode for code execution, command injection, unsafe deserialization,
template injection, arbitrary file write with execution, a full vault bypass,
or mass exposure of health records.

Add:

- the execution context: which process, user, container, or service;
- whether the attacker needs the user's local account, the database socket, or
  only a file the user opens;
- what the code can reach: the DEK, `$XDG_DATA_HOME/oyama-hrt`, the PostgreSQL
  data directory, the user's session, or the network;
- a minimal, non-destructive proof and how you cleaned it up;
- whether the issue is persistent or one-shot.

Do not run destructive commands, install persistence, or touch real data.

## High-severity reports

Use this mode for a practical exploit with serious impact, for example a vault
authentication bypass, a backup or migration path that exposes plaintext, a
signature or AAD check that can be skipped, or a local user crossing into
another user's records.

Add:

- a minimal end-to-end chain, not just the first suspicious response;
- whether it needs the vault to be unlocked or the phrase to be present;
- which records, keys, or files are reachable;
- whether the issue survives a lock, restart, or phrase rotation.

## Medium-severity reports

Use this mode when the problem is real but bounded: it needs local access, a
race, a non-default configuration, or it leaks a small amount of data.

Add the exact prerequisites, how long the window stays open, and what an
attacker can do that the same local user cannot already do.

## Low-risk and hardening reports

Use this mode for defence-in-depth gaps, missing file-mode checks, verbose
errors without secrets, unsafe defaults that require an already-compromised
host, or documentation that could lead a user into an unsafe setup.

Include the exact file, command, header, or configuration key; whether the
default setup is affected; why it matters even without a direct exploit; and a
safe test that does not depend on real data.

Do not inflate a low-risk finding into a High. If it can expose records, a
phrase, or a key, use Information disclosure or High instead.

## Information-disclosure reports

State the data class clearly:

- dose, lab, weight, or other health records;
- the recovery phrase or a derived key;
- `vault_meta`, wrapped DEK, salt, nonce, or backup header material;
- PostgreSQL files, WAL, logs, core dumps, or swap;
- a backup file or a plaintext migration sibling;
- local paths, usernames, or hostnames in logs.

Add who can access the data, how long it stays exposed, a redacted sample, and
whether the phrase or DEK is exposed. If a key is exposed, treat the report as
Critical and say so in the subject.

## Access-control reports

Use this mode for a boundary between OS users, PostgreSQL roles, the vault
state, the CLI, or the QML application. Add a role matrix for another local
user, the application user, the database owner, root, and a process that can
read the data directory. Say whether the issue is in socket permissions, the
vault state machine, migration promotion, or the CLI.

## Privacy and metadata reports

Use this mode when the design reveals more than the documentation says:
unexpected retention, plaintext in a log, a backup path that keeps a copy, or
metadata that identifies a user. Explain what a person would learn, how it
correlates with other data, and whether the behaviour is inherent to the
feature or a bug.

## Cryptographic reports

Use this mode for nonce reuse, AAD mismatch, key-wrap confusion, KDF parameters
outside the documented bounds, algorithm downgrade, tampered ciphertext that is
accepted, or a backup that decrypts under the wrong phrase.

Add the algorithm and format version, the exact bytes or a minimal fixture,
whether it affects record blobs, the metadata DEK wrap, or the `OYAMAEBK`
backup envelope, and whether a fix requires a format migration.

## Dependency and supply-chain reports

Include the package or artifact, the advisory ID, the version range, and the
code path that makes it reachable. A dependency advisory that is present but
unreachable may still be a Low report; say so rather than presenting it as an
exploitable High.

## Denial-of-service reports

A logic flaw that lets one local process exhaust a shared resource can be
reported as Low or Medium with a local reproduction. Do not run a high-volume
test against a system you do not own.

## Evidence hygiene

- Use synthetic records and a throwaway database.
- Redact phrases, keys, tokens, usernames, hostnames, and health values.
- Stop at the first proof; do not exfiltrate more data than the report needs.
- Do not modify or delete records you do not own.
- Keep the report in the private advisory; attach files there rather than
  linking to a public host.
- Tell the maintainers if you accidentally accessed real data.

## What happens next

The maintainers acknowledge the report, try to reproduce it, decide whether it
is in scope, and agree a severity. Confirmed problems are fixed with a
regression test and released. A GitHub security advisory is published once
users can update. See [Security](Security) for the policy and
[Security-Researchers](Security-Researchers) for the local lab and recent
security history.

## Related pages

- [Security](Security) — threat model, hardening, and disclosure policy
- [Security-Researchers](Security-Researchers) — safe local lab and recent fixes
- [SECURITY.md](https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop/blob/main/SECURITY.md) — the canonical policy
- [Vulnerability report template](https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop/blob/main/docs/security/vulnerability-report-template.md) — the repository copy
