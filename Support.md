# Support

> # The developer does not provide individual support
>
> **Do not contact the developer for support. Read the man pages, the
> documentation in `docs/`, and the GitHub wiki first; only open a GitHub issue
> if those do not answer your question.**
>
> This applies to email, chat, social media, direct messages, code-review
> comments, and questions attached to unrelated issues or pull requests. A
> direct message is not a support channel.

This is a small, local-first project. Support is self-service and
community-visible. The developer does not provide private troubleshooting,
installation help, account help, data recovery, or one-to-one medical or
technical advice.

## Use these resources in order

### 1. The man pages

Installed with every release archive:

```sh
man oyama-hrt-cli
man oyama-hrt-app
```

The CLI manual covers commands, global options, phrase input, backups, and the
`SUPPORT` section. The application manual covers the shell, options, files, and
security notes.

### 2. The repository documentation

Start at
[`docs/README.md`](https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop/blob/main/docs/README.md).
It indexes:

- every `docs/security/` page;
- dependency and build notes;
- `CONTRIBUTING.md`, `SECURITY.md`, and `THIRD_PARTY_NOTICES.md`;
- release and verification documents.

The support policy itself is
[`docs/SUPPORT.md`](https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop/blob/main/docs/SUPPORT.md).

### 3. This wiki

You are already here. The most useful pages are:

- [Installation](Installation)
- [Building](Building)
- [Usage](Usage)
- [User Guide](User-Guide)
- [CLI Reference](CLI-Reference)
- [Troubleshooting](Troubleshooting)
- [FAQ](FAQ)
- [Security](Security)
- [Verification](Verification)

### 4. GitHub Issues

Only after the first three steps do not answer the question:

<https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop/issues>

Search open and closed issues first. The issue tracker is public. Do not put a
recovery phrase, real health data, a database file, a private key, or a live
credential in an issue.

## What the developer does not provide

- Individual setup, installation, build, or debugging help.
- Recovery of a lost, forgotten, or damaged recovery phrase.
- Recovery of a deleted database, a corrupted backup, or a failed disk.
- Medical advice, dose recommendations, lab interpretation, or a treatment plan.
- Private consultation by email, chat, or direct message.
- Guaranteed response times for ordinary questions.
- Support for old releases after a newer release is available.

There is no phrase escrow and no back door. If the phrase is lost, the data is
lost. No support request can change that.

## Before opening an issue

1. Reproduce on 0.6.0 or on the latest commit of `main`.
2. Read the matching man page and the relevant `docs/` and wiki page.
3. Search existing issues for the same symptom.
4. Remove real health data, phrases, database files, keys, and personal
   identifiers from every log and screenshot.
5. Reduce the problem to the shortest synthetic sequence that still shows it.

## What to include

- **Version output.** Paste:

  ```sh
  oyama-hrt-cli version --verbose
  ```

  It must report `oyama-hrt-cli 0.6.0` and `security-profile: <name>`.
- **Platform.** Operating system and version, CPU architecture, and desktop
  session (X11 or Wayland). For a source build, include the compiler, Qt
  version, and CMake generator.
- **Profile.** `off`, `standard`, or `full`, and the release archive name if you
  used one.
- **Backend.** Application-managed cluster or existing local server.
- **Steps to reproduce.** Numbered steps with synthetic records only.
- **Expected and actual behaviour.** Include the exact error text.
- **Logs.** Redacted terminal output, `db status`, `db cluster-status`, or a
  screenshot. Never include a recovery phrase, a real database, a private key,
  or real health records.
- **What you tried.** Link the man page, docs, or wiki section you checked.

An issue without the version, platform, profile, and reproduction steps may be
closed without investigation.

## Security vulnerabilities

Security reports are private and are **not** ordinary support requests. Do not
open a public issue, discussion, or pull request with exploit details.

Use the private advisory form linked from
[`SECURITY.md`](https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop/blob/main/SECURITY.md):

<https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop/security/advisories/new>

Include the version or commit, platform, backend, vault state, synthetic
reproduction, impact, and redacted logs. See
[Security Reporting](Security-Reporting) for scope and response targets.

## Documentation fixes

Documentation bugs are welcome as GitHub issues. Say which page, which version,
and what the correct behaviour is. Do not include secrets or real health data.

## Medical disclaimer

The application shows estimates from a pharmacokinetic model. They are not
medical advice, a diagnosis, or a prescription. A support issue is not a
medical consultation.

## Related pages

- [Troubleshooting](Troubleshooting)
- [FAQ](FAQ)
- [Security Reporting](Security-Reporting)
- [Installation](Installation)
