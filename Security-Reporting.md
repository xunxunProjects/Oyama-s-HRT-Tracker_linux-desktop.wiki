# Security reporting

This page explains how to report a security vulnerability in Oyama's HRT
Tracker 0.6.0. It is not a support channel. For ordinary questions, use the man
pages, `docs/`, this wiki, and then GitHub Issues; see [Support](Support).

> **Do not contact the developer for support. Read the man pages, the
> documentation in `docs/`, and the GitHub wiki first; only open a GitHub issue
> if those do not answer your question.**

## Support requests are not vulnerability reports

Installation problems, build failures, forgotten phrases, "how do I" questions,
and feature requests are **support requests**. They do not belong in a private
security advisory. The developer does not provide individual support.

Security vulnerabilities are different: they describe a weakness that could
expose data, bypass the vault, weaken authentication, or compromise the
application. Report those privately.

## Do not open a public issue

**Do not open a public issue, discussion, or pull request for a security
problem.** Do not include exploit details, a proof of concept, a real database,
a recovery phrase, a private key, or real health data in any public channel.

Use GitHub's private advisory form:

<https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop/security/advisories/new>

The canonical policy is
[`SECURITY.md`](https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop/blob/main/SECURITY.md).

## Supported versions

Security fixes land in the latest release. Reproduce on 0.6.0 or on the latest
commit of `main` before reporting.

| Version | Supported |
| --- | --- |
| 0.6.x | Yes |
| 0.5.x and older | No |

## What to include

A useful private report includes:

- the application version and commit, or the release archive name;
- the operating system, desktop session (X11 or Wayland), and whether the
  backend is an application-managed cluster or an existing PostgreSQL server;
- whether the vault was locked, unlocked, or migrating when the problem
  occurred;
- the shortest reproduction sequence, using synthetic records only;
- the impact: what an attacker gains, which data or capability is exposed, and
  whether it survives a restart or a lock;
- redacted logs, screenshots, or command output.

Never attach a recovery phrase, a database file, a live key, or real health
records. Replace identifiers and records with synthetic data.

If you are unsure whether something is in scope, report it privately and ask.
A false positive is better than a missed issue.

## Scope

In scope:

- the C99 vault ABI and cryptography in `include/oyama/vault.h`, `vault/src/`,
  and the libsodium integration;
- the C++ `VaultStore`, strict codecs, vault-backed repositories, backup
  encryption, and legacy migration/promotion code;
- the CLI, including phrase input, backup handling, and `db migrate-vault`;
- the Qt/QML application, vault gate, setup/unlock/lock flow, idle lock, and
  managed PostgreSQL lifecycle;
- the full-profile panic lock, capture guard, key protocol, and `oyama-keyd`
  reference implementation;
- local PostgreSQL configuration written by the application, file modes, Unix
  socket handling, and migration files;
- documentation that could lead a user into an unsafe setup.

Out of scope:

- a malicious process or user that can act as the same local account while the
  vault is unlocked;
- cold-boot, memory-freezing, DMA, or physical-access attacks against a running
  machine;
- a compromised operating system, kernel, firmware, hypervisor, or PostgreSQL
  server;
- recovery of a lost, forgotten, or deleted phrase or database;
- medical accuracy, a concentration estimate that differs from a lab result, or
  a treatment decision;
- denial of service, load testing, or brute force against a system you do not
  own;
- third-party dependencies, distributions, or deployment environments, except
  where this repository's code makes the issue reachable.

## What to expect

- Acknowledgement target: **7 days**.
- Initial assessment target: **30 days**.
- Confirmed problems are fixed with a regression test and released as soon as
  users can update.
- A GitHub security advisory is published after a fixed release is available.
  A reasonable disclosure window is coordinated with the reporter.
- Reporters are credited unless they ask to stay anonymous.

If the issue is being exploited in the wild, say **urgent** in the subject so
containment is prioritised.

## Report templates

Use
[`docs/security/vulnerability-report-template.md`](https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop/blob/main/docs/security/vulnerability-report-template.md)
for a structured report. It covers Critical/RCE, High, Medium, Low/hardening,
information disclosure, access control, privacy/metadata, cryptographic,
dependency, and denial-of-service findings. It is a reporting aid, not a
scoring decision; maintainers may re-rate after reproducing the issue.

## Safe harbour

The project will not pursue legal action against researchers who:

- test only systems they own or have explicit permission to test;
- use synthetic data and stop at the first proof;
- do not access, modify, or retain another person's data;
- do not run destructive commands, install persistence, or move laterally;
- report privately and allow a reasonable fix window before disclosure.

## Related pages

- [Security Researchers](Security-Researchers)
- [Security](Security)
- [Support](Support)
- [Verification](Verification)
