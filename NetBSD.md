# NetBSD

## 0.6.0 status: not built

**NetBSD is not built for 0.6.0 because the developer's NetBSD virtual machine
fell asleep on the floor. It is lying there not answering, and the developer is
gently coaxing it back awake.**

There is no NetBSD build machine available for this release, so no NetBSD
binaries, checksums, or signatures are published for 0.6.0. This is a release
environment limitation, not a statement that the code dropped NetBSD support.
The source tree still supports NetBSD.

Build from source using [Building](Building) meanwhile. If you need a NetBSD
binary, that is the supported path for 0.6.0.

> **Do not contact the developer for support. Read the man pages, the
> documentation in `docs/`, and the GitHub wiki first; only open a GitHub issue
> if those do not answer your question.** See [Support](Support). Please do not
> open an issue asking for a 0.6.0 NetBSD binary; the omission is intentional and
> documented here.

## Build from source

Download `oyama-hrt-tracker-0.6.0.tar.gz` from the
[0.6.0 release](https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop/releases/tag/v0.6.0),
then:

```sh
tar xzf oyama-hrt-tracker-0.6.0.tar.gz
cd oyama-src
cmake -S . -B build -G Ninja \
  -DOYAMA_SECURITY_PROFILE=standard \
  -DCMAKE_BUILD_TYPE=Release
cmake --build build -j4
./build/oyama-hrt-cli version --verbose
```

Expected:

```text
oyama-hrt-cli 0.6.0
security-profile: standard
```

Use `-DOYAMA_SECURITY_PROFILE=off` or `full` for another profile. For a
CLI-only build, add `-DOYAMA_BUILD_QT_SHELL=OFF`. Qt 6.4+ with Core, Qml, Quick,
and QuickControls2 is needed for the desktop shell.

The source tarball is the same source tree used to build the published Linux,
FreeBSD, and OpenBSD binaries.

## Packages

NetBSD 11.0 example:

```sh
su -
export PKG_PATH=https://cdn.NetBSD.org/pub/pkgsrc/packages/NetBSD/x86_64/11.0_2026Q3/All
pkg_add cmake ninja-build pkgconf libsodium nlohmann-json \
  postgresql18-client postgresql18-server \
  qt6-qtbase qt6-qtdeclarative noto-cjk-fonts bash
```

The pkgsrc repository path is release-specific. Use the matching
`11.0_YYYYQn` directory for another release. NetBSD package archives use `.tgz`
names but are XZ-compressed.

Do not build or test as root: `initdb` refuses to run with root privileges.

## Semaphore limits

The integration suite starts several PostgreSQL clusters at once. Raise the
SysV semaphore limits before `make test`, and persist them in
`/etc/sysctl.conf` if the VM will run the suite repeatedly:

```sh
sysctl -w kern.ipc.semmni=128
sysctl -w kern.ipc.semmns=1024
sysctl -w kern.ipc.semmnu=256
```

## Run the tests

```sh
make test PG_BINDIR=/usr/pkg/bin
```

or:

```sh
PG_BINDIR=/usr/pkg/bin ctest --test-dir build --output-on-failure
```

Tests that cannot find `initdb`/`pg_ctl` exit `77` and are reported as skipped.
A skipped test is not a pass. See [Testing](Testing).

## Notes

- Build natively on NetBSD; a Linux or FreeBSD binary is not interchangeable.
- `sudo` may not be installed on a base NetBSD system; use `su` where needed.
- The source tarball extracts to `oyama-src/`.
- The 0.6.0 release notes and `NOTICE-NetBSD.md` repeat this platform status.
- NetBSD binaries are expected to return in a later release if the virtual
  machine can be persuaded to wake up. No date is promised.

## Related pages

- [Building](Building)
- [Dependencies](Dependencies)
- [Testing](Testing)
- [Release Notes](Release-Notes)
