# Oyama's HRT Tracker 0.6.0

> ## Support is self-service
>
> **Do not contact the developer for support. Read the man pages, the
> documentation in `docs/`, and the GitHub wiki first; only open a GitHub issue
> if those do not answer your question.**
>
> The developer does not provide individual support, private troubleshooting,
> data recovery, or medical advice. Start with `man oyama-hrt-cli`,
> `man oyama-hrt-app`, the [repository documentation](https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop/tree/main/docs),
> and then the pages linked below. Security vulnerabilities go through
> [SECURITY.md](https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop/blob/main/SECURITY.md),
> never a public issue. See [Support](Support) for the full policy.

**Current version:** `0.6.0`, released **2026-11-03**.
[Download the 0.6.0 release](https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop/releases/tag/v0.6.0).

Oyama's HRT Tracker is a native, local-only desktop application for Linux and
BSD. It records hormone replacement therapy doses and estimates the hormone
levels they produce with a C99 pharmacokinetic model. It has a feminizing mode
(estradiol, with cyproterone acetate as an adjunct) and a masculinizing mode
(testosterone), and it can record other adjunct drugs without drawing a curve
for them.

There is no account system, no cloud sync, no telemetry, and no network
listener. Health records live in a local PostgreSQL database reached over a
Unix socket. Records are encrypted at the application layer before they reach
PostgreSQL, and backups are encrypted by default.

## Quick links

| I need to... | Start here |
| --- | --- |
| Install a release archive | [Installation](Installation) |
| Build from source | [Building](Building), [Dependencies](Dependencies) |
| Use the desktop application | [User Guide](User-Guide), [Usage](Usage) |
| Use the command line | [CLI Reference](CLI-Reference) |
| Understand the security model | [Security](Security), [Architecture](Architecture) |
| Understand the PK model | [Pharmacokinetic Core Formulas](Pharmacokinetic-Core-Formulas) |
| Verify a download | [Verification](Verification) |
| Fix a problem | [Troubleshooting](Troubleshooting), [FAQ](FAQ) |
| Report a vulnerability | [Security-Reporting](Security-Reporting) |
| Read what changed | [Release Notes](Release-Notes), [Recent Updates](Recent-Updates) |
| Get help correctly | [Support](Support) |

## Supported platforms and profiles

0.6.0 ships nine platform archives: three platforms, each in three security
profiles.

| Platform | Architecture | `off` | `standard` (default) | `full` |
| --- | --- | --- | --- | --- |
| Linux | x86-64 (amd64) | yes | yes | yes |
| FreeBSD | amd64 | yes | yes | yes |
| OpenBSD | amd64 | yes | yes | yes |
| NetBSD | amd64 | **not built for 0.6.0** | **not built** | **not built** |

NetBSD is not built for 0.6.0 because the developer's NetBSD virtual machine
fell asleep on the floor. It is lying there, not answering, and the developer is
gently coaxing it back awake. Build from source in the meantime; see
[NetBSD](NetBSD) and [Building](Building).

| Profile | What it is for |
| --- | --- |
| `off` | Debug profile. Vault and idle lock, no optional hardening. |
| `standard` | Default for ordinary users. Vault, idle lock, compiler hardening, BIP39 phrases. |
| `full` | `standard` plus panic lock, best-effort capture guard, and the `oyama-keyd` reference key-isolation deployment. |

Confirm the profile of any binary with:

```sh
oyama-hrt-cli version --verbose
# oyama-hrt-cli 0.6.0
# security-profile: standard
```

## What is new in 0.6.0

- Pinned third-party sources with SHA-256 checksums, an offline bootstrap path,
  and a CycloneDX SBOM.
- `off`, `standard`, and `full` security profiles.
- 24-word BIP39 recovery phrases with 256 bits of entropy for new vaults.
- Memory hygiene and a full-profile panic lock that wipes phrase buffers and
  shows a solid gray screen.
- A best-effort full-profile screenshot capture guard.
- A versioned key-protocol codec and a reference Xen key-guest deployment
  (`oyama-keyd`) in the `full` profile.
- C++11 compatibility baseline; Qt 6.4 default with optional Qt 5.15.2.

Read [Release Notes](Release-Notes) for the six merged pull requests and the
full asset list.

## The short version of first run

```sh
# 1. Select or create the local PostgreSQL backend.
oyama-hrt-cli db setup

# 2. Create the encrypted vault and write down the 24-word phrase.
oyama-hrt-cli vault setup

# 3. Start the desktop application.
oyama-hrt-app
```

The database must be configured before the desktop application can load data.
The application itself then guides you through vault setup if the vault does
not exist yet. Full instructions are in [Installation](Installation) and
[Usage](Usage).

## Medical disclaimer

The curves and readings come from a local pharmacokinetic model. They are for
recording and trend reference only and are not medical advice, a diagnosis, or
a prescription. Use a clinician's advice and laboratory results for treatment
decisions.

## Links

- [GitHub repository](https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop)
- [Release 0.6.0](https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop/releases/tag/v0.6.0)
- [GitHub wiki](https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop/wiki)
- [Upstream project](https://github.com/xunxunProjects/Oyama-s-HRT-Tracker)
- [Security policy](https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop/blob/main/SECURITY.md)
- [Support policy](https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop/blob/main/docs/SUPPORT.md)
