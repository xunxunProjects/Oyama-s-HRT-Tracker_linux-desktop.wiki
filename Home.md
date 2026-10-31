# Who are you?

This wiki is organized by what you need to do. Pick the row that sounds like
you, then follow the page. Every page says which version it describes.

| You are... | Start here | Version to use |
| ---------- | ---------- | -------------- |
| **I use the tracker** — doses, labs, weight, supplies, or backups | [Usage](Usage) | Latest release, `0.5.0` |
| **I install or build it** — a release archive or a source build | [Installation](Installation), [Building](Building) | `0.5.0` |
| **I develop it** — C99 core, C++/Qt, CLI, storage, or migrations | [Developers](Developers) | `main`, following `CONTRIBUTING.md` |
| **I test its security** — code review, crypto, or a local lab | [Security-Researchers](Security-Researchers) | Latest commit on `main` |
| **I want to report a vulnerability** | [Security-Reporting](Security-Reporting) | Latest release or `main` |
| **I am an AI or a contributor** — code, docs, or wiki pages | [AI-Contributors](AI-Contributors) | Branch + pull request |

## The short version

Oyama's HRT Tracker for Linux and BSD is a native, local-only desktop
application. It records hormone replacement therapy doses and estimates the
hormone levels they produce with a C99 pharmacokinetic model. It has a
feminizing mode (estradiol, with cyproterone acetate as an adjunct) and a
masculinizing mode (testosterone), and it can record other adjunct drugs
without drawing a curve for them.

The application has no account system, no cloud sync, no telemetry, and no
network listener. Health records live in a local PostgreSQL database over a
Unix socket. Version 0.5.0 adds an application-level encrypted vault: records
are encrypted before they reach PostgreSQL, the data encryption key exists only
in memory while the vault is unlocked, and backups are encrypted by default.

## Version policy

- **Production use:** the latest release, `0.5.0`. Do not deploy an unreleased
  `main` commit as if it were a release.
- **Security research:** the latest commit on `main`; record the commit you
  tested.
- **Development:** branch from `main` and follow `CONTRIBUTING.md`.
- **Backups:** keep the encrypted backup and the paper recovery phrase
  together only in a safe place. Losing the phrase loses the data.

## Project map

| Chapter | What it answers |
| ------- | --------------- |
| [Architecture](Architecture) | Components, data flow, trust boundaries, and the vault boundary |
| [Usage](Usage) | Setup, unlock, doses, history, settings, backups, and recovery |
| [Installation](Installation) | Release archive, dependencies, first run, and migration files |
| [Building](Building) | Source builds, tests, sanitizers, and packaging checks |
| [Dependencies](Dependencies) | Runtime libraries, build tools, and model credits |
| [Security](Security) | Threat model, hardening, vault limits, and reporting policy |
| [Security-Researchers](Security-Researchers) | Safe local lab, scope, and recent security history |
| [Security-Reporting](Security-Reporting) | Report templates for each finding class |
| [Developers](Developers) | Repository map, invariants, and verification commands |
| [AI-Contributors](AI-Contributors) | Rules for AI and new contributors before committing |
| [Recent-Updates](Recent-Updates) | Recent merged changes and release history |
| [Release-Notes](Release-Notes) | User-visible changes by version |
| [Troubleshooting](Troubleshooting) | Common failures and how to recover |

## Medical disclaimer

The curves and readings come from a local pharmacokinetic model. They are for
recording and trend reference only and are not medical advice, a diagnosis, or
a prescription. Use a clinician's advice and laboratory results for treatment
decisions.

## Links

- [GitHub repository](https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop)
- [Latest release v0.5.0](https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop/releases/tag/v0.5.0)
- [Upstream project](https://github.com/xunxunProjects/Oyama-s-HRT-Tracker)
- [Encrypted vault design](https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop/blob/main/docs/superpowers/specs/2026-10-31-encrypted-vault-design.md)
- [Security policy](https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop/blob/main/SECURITY.md)
