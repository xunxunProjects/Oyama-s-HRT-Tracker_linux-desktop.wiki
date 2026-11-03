# User guide

This page describes the desktop application shipped in 0.6.0. It is a native
Qt Quick application; there is no embedded browser, Node, Electron, or network
listener. For command-line tasks, see [Usage](Usage) and [CLI Reference](CLI-Reference).

> **Do not contact the developer for support. Read the man pages, the
> documentation in `docs/`, and the GitHub wiki first; only open a GitHub issue
> if those do not answer your question.** See [Support](Support).

## Window and navigation

The application is a single window with:

- a sidebar navigation rail;
- a page header with a lock action;
- Overview, Add dose, History, and Settings pages;
- a vault gate that covers the whole window until the vault is unlocked;
- a panic-lock page in the `full` profile;
- a capture overlay in the `full` profile.

The gate is drawn above the shell, so no health record is visible while the
vault is locked, uninitialized, or migrating.

## First launch: vault gate

On first launch, if the database is configured but no vault exists, the setup
gate shows:

1. the 24-word BIP39 recovery phrase, generated once;
2. a warning that it is the only recovery path;
3. a request to write it down and re-enter three positions;
4. an acknowledgement before the vault is created.

The phrase is displayed as a numbered list and is not written to disk, a log,
argv, or the clipboard by the application. Write it on paper and keep it
offline.

If the database is not configured, the shell still loads but shows a status
message asking you to run:

```sh
oyama-hrt-cli db setup
```

## Unlock

Later launches show the unlock screen. Enter the recovery phrase to open the
vault. A wrong phrase leaves the gate in place and shows an error; there is no
lockout, hint, or recovery service.

The application locks:

- when you press the header lock action;
- after 15 minutes without keyboard, mouse, wheel, or touch input;
- when the application quits.

Locking zeros the in-memory data encryption key and clears loaded records.

## Overview

The Overview page shows:

- current E2, CPA, and testosterone values from the model;
- the modeled E2 curve over time;
- the five most recent doses.

The curve is drawn with Qt Quick and downsampled to roughly 700 points. It is a
model estimate, not a laboratory measurement.

## Add dose

The Add dose page records:

- mode: feminizing or masculinizing;
- route: oral, sublingual, injection, patch apply, patch remove, or gel;
- ester or drug;
- dose in mg;
- timing.

Route-specific extras are available:

| Route | Extras |
| --- | --- |
| Sublingual | tier, theta |
| Gel | application site |
| Patches | release rate, wear time |

Saving writes the dose to the encrypted vault and recomputes the curve
immediately.

## History

The History page lists all doses for the selected mode. It includes an
integrated dose form for:

- adding a dose;
- editing a dose in place;
- deleting a dose.

Edits and deletions are written back to the vault. There is no separate save
file or export step.

## Settings

The Settings page stores:

- body weight;
- birth year;
- calibration method and history mode;
- PK parameter overrides as JSON;
- appearance (light, dark, or system);
- language;
- mode.

Settings are stored in the encrypted vault and shared by both modes. The
calibration method and history mode are stored even where calibration is not
yet applied to the curve.

## Themes, languages, and layout

- Light, dark, and system themes.
- English, Simplified Chinese, Russian, and Persian UI text.
- Right-to-left layout for Persian.
- Bundled Inter and Vazirmatn fonts.

Qt layout and typography can vary with the platform theme and available fonts.

## Full-profile security UI

The `full` build adds:

- **Panic lock** — `AppController::panicLock()` locks the vault, wipes phrase
  buffers, clears loaded data, and shows a solid gray screen. Unlocking requires
  the recovery phrase.
- **Capture guard** — a process watcher looks for known screenshot tools and
  shows an opaque black overlay while one is running. It is best-effort and
  cannot stop every capture method.
- **Key daemon** — `oyama-keyd` is included for the reference Xen key-guest
  deployment. A normal desktop session does not need to run it.

These features are described with their limits in [Security](Security) and
[Security Researchers](Security-Researchers).

## Known gaps in 0.6.0

The shell does **not** yet implement:

- Plan / What-if;
- Labs;
- Supplies;
- Forecast;
- backup import/export screens (use the CLI);
- calibration applied to the curve;
- full upstream UI parity;
- a single-instance guard, tray integration, or desktop notifications;
- modal recovery flows (errors appear in the status bar).

These gaps are visible in the interface and are not hidden. Do not assume that a
missing screen means the data is lost; check the CLI reference for the current
command set.

## Accessibility and display

The application uses scalable Qt Quick layouts and bundled fonts. If text is
clipped, check the platform theme, font configuration, and display scaling.
Screenshots are handled by the desktop environment; the capture guard only
covers the application window in the `full` profile.

## Medical disclaimer

The curves and readings come from a local pharmacokinetic model. They are for
recording and trend reference only and are not medical advice, a diagnosis, or
a prescription. Do not start, stop, or change a medication based on this
application alone.

## Related pages

- [Usage](Usage)
- [CLI Reference](CLI-Reference)
- [Security](Security)
- [Troubleshooting](Troubleshooting)
