# Dependencies

This page describes version `0.5.0`.

## Runtime

| Dependency | Minimum | Used for |
| ---------- | ------- | -------- |
| Linux, FreeBSD, OpenBSD | x86_64 | Supported desktop platforms |
| Qt | 6.4 | Core, Qml, Quick, QuickControls2 |
| libpq | 14 | PostgreSQL client |
| PostgreSQL server | 14 | Local database, managed or existing |
| libsodium | 1.0.18 | Argon2id, AES-256-GCM, XChaCha20-Poly1305, secure memory |

The application has no account service, cloud API, telemetry endpoint, or
network listener. It connects to PostgreSQL over a Unix socket only.

## Build

| Dependency | Minimum | Used for |
| ---------- | ------- | -------- |
| CMake | 3.21 | Configure and install |
| Ninja | any recent | Recommended generator |
| C compiler | C99 | PK core and vault ABI |
| C++ compiler | C++20 | Storage, CLI, Qt shell |
| nlohmann/json | 3.11 | JSON codecs and backups |
| Bash | 4+ | Integration test scripts only |
| Qt Test/QML test runner | Qt 6.4 | Optional UI tests |

On a distribution, install the development packages for libpq, libsodium, Qt 6,
and nlohmann/json. The exact package names vary; see [Building](Building) for
examples.

## Bundled assets

- **Inter** for English and Russian UI text.
- **Vazirmatn** for Persian and right-to-left layout.
- Chinese text uses the system Noto Sans CJK; FreeBSD package `noto-sc`,
  OpenBSD package `noto-cjk`.

## Word list

The paper recovery phrase uses the EFF long Diceware list (7,776 words),
licensed CC BY 3.0:

<https://www.eff.org/files/2016/07/18/eff_large_wordlist.txt>

The list is stored at `vault/data/eff_long_wordlist.txt`; the generated C++
array is `storage/src/passphrase_wordlist.cpp`.

## Model credit

The pharmacokinetic model is a C99 implementation derived from the upstream
Oyama's HRT Tracker model by Laozhong (Xiaozhong). The upstream project is at
<https://github.com/xunxunProjects/Oyama-s-HRT-Tracker>. Numerical parity is
checked with golden vectors and the comparison harness in `tools/compare/`.

## Supply-chain notes

- The build does not download code at configure time.
- PostgreSQL is used as a local process; the application does not ship a
  database server binary.
- Release artifacts are a Linux AppImage plus dynamically linked FreeBSD and
  OpenBSD tarballs. The AppImage bundles Qt/QML, libpq, libsodium, harfbuzz, and
  freetype; the host needs glibc 2.35+, libstdc++ 3.4.30+, X11/EGL/OpenGL, and
  fontconfig. The BSD tarballs need matching Qt, libpq, and libsodium runtime
  packages from the system.
- Verify the release `SHA512SUMS` and its detached PGP signature before running
  a downloaded binary.
