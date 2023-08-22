# Prerequisites, dependencies
### `openssl`

- **\*nix systems (linux, BSD, mac)**: should be already there, if not install it from your package repo like `brew install openssl@3`
- **windows**: install from `choco` or `vcpkg` or whatever other way that won't welcome viruses.

Note that you can get rid of openssl dependency if you want, by building from source with modified dependencies, see building from source.

# Downloads
## [From release page](https://github.com/michalszmidt/hctl/releases/latest)
<table>
<tr><th>Platform</th><th>Downloads</th><th>Build Status</th></tr>
<tr><td>

| OS |
|----------|
| Linux glibc |
| Linux musl  |
| MacOS X |
| Windows |
| FreeBSD |
| NetBSD |
| DragonflyBSD |



</td><td>
    
| amd64 | aarch64 |
|-------|---------|
|[app](https://github.com/michalszmidt/hctl/releases/download/latest/hctl-linux-glibc-amd64), [sha256](https://github.com/michalszmidt/hctl/releases/download/latest/sha256-hctl-linux-glibc-amd64) | [app](https://github.com/michalszmidt/hctl/releases/download/latest/hctl-linux-glibc-aarch64), [sha256](https://github.com/michalszmidt/hctl/releases/download/latest/sha256-hctl-linux-glibc-aarch64) |
| [app](https://github.com/michalszmidt/hctl/releases/download/latest/hctl-linux-musl-amd64), [sha256](https://github.com/michalszmidt/hctl/releases/download/latest/sha256-hctl-linux-musl-amd64) | [app](https://github.com/michalszmidt/hctl/releases/download/latest/hctl-linux-musl-aarch64), [sha256](https://github.com/michalszmidt/hctl/releases/download/latest/sha256-hctl-linux-musl-aarch64) |
| [app](https://github.com/michalszmidt/hctl/releases/download/latest/hctl-macosx-amd64), [sha256](https://github.com/michalszmidt/hctl/releases/download/latest/sha256-hctl-macosx-amd64) | [app](https://github.com/michalszmidt/hctl/releases/download/latest/hctl-macosx-silicon), [sha256](https://github.com/michalszmidt/hctl/releases/download/latest/sha256-hctl-macosx-silicon) |
| [app](https://github.com/michalszmidt/hctl/releases/download/latest/hctl-windows-amd64.exe), [sha256](https://github.com/michalszmidt/hctl/releases/download/latest/sha256-hctl-windows-amd64.exe.txt) | [app](https://github.com/michalszmidt/hctl/releases/download/latest/hctl-windows-aarch64.exe), [sha256](https://github.com/michalszmidt/hctl/releases/download/latest/sha256-hctl-windows-aarch64.exe.txt) |
| [app](https://github.com/michalszmidt/hctl/releases/download/latest/hctl-freebsd-amd64), [sha256](https://github.com/michalszmidt/hctl/releases/download/latest/sha256-hctl-freebsd-amd64) | NSU |
| [app](https://github.com/michalszmidt/hctl/releases/download/latest/hctl-netbsd-amd64), [sha256](https://github.com/michalszmidt/hctl/releases/download/latest/sha256-hctl-netbsd-amd64) | NSU |
| [app](https://github.com/michalszmidt/hctl/releases/download/latest/hctl-dragonflybsd-amd64), [sha256](https://github.com/michalszmidt/hctl/releases/download/latest/sha256-hctl-dragonflybsd-amd64) | N/A |


</td><td>

| amd64 | aarch64 |
|-------|---------|
| [![Build Status](https://api.cirrus-ci.com/github/michalszmidt/hctl.svg?task=LinuxGlibcAmd64)](https://cirrus-ci.com/github/michalszmidt/hctl) | [![Build Status](https://api.cirrus-ci.com/github/michalszmidt/hctl.svg?task=LinuxGlibcAarch64)](https://cirrus-ci.com/github/michalszmidt/hctl) |
| [![Build Status](https://api.cirrus-ci.com/github/michalszmidt/hctl.svg?task=LinuxMuslAmd64)](https://cirrus-ci.com/github/michalszmidt/hctl) | [![Build Status](https://api.cirrus-ci.com/github/michalszmidt/hctl.svg?task=LinuxMuslAarch64)](https://cirrus-ci.com/github/michalszmidt/hctl) |
| [![Build Status](https://img.shields.io/github/actions/workflow/status/michalszmidt/hctl/release_macosx_amd64.yml)](https://github.com/michalszmidt/hctl/actions) | [![Build Status](https://api.cirrus-ci.com/github/michalszmidt/hctl.svg?task=MacosxSilicon)](https://cirrus-ci.com/github/michalszmidt/hctl) |
| [![Build Status](https://img.shields.io/github/actions/workflow/status/michalszmidt/hctl/release_windows_amd64.yml)](https://github.com/michalszmidt/hctl/actions) | [![Build Status](https://img.shields.io/github/actions/workflow/status/michalszmidt/hctl/release_windows_aarch64.yml)](https://github.com/michalszmidt/hctl/actions) |
| [![Build Status](https://api.cirrus-ci.com/github/michalszmidt/hctl.svg?task=FreebsdAmd64)](https://cirrus-ci.com/github/michalszmidt/hctl) | NSU |
| [![Build Status](https://img.shields.io/github/actions/workflow/status/michalszmidt/hctl/release_netbsd_amd64.yml)](https://github.com/michalszmidt/hctl/actions) | NSU |
| [![Build Status](https://img.shields.io/github/actions/workflow/status/michalszmidt/hctl/release_dragonflybsd_amd64.yml)](https://github.com/michalszmidt/hctl/actions) | N/A |



</td></tr> </table>

<!--
| OpenBSD |
|  [app](https://github.com/michalszmidt/hctl/releases/download/latest/hctl-openbsd-amd64), [sha256](https://github.com/michalszmidt/hctl/releases/download/latest/sha256-hctl-openbsd-amd64) NSU | NSU |
| [![Build Status](https://img.shields.io/github/actions/workflow/status/michalszmidt/hctl/release_openbsd_amd64.yml)](https://github.com/michalszmidt/hctl/actions) | NSU |
-->

- NSU - Not Set Up Yet, likely will appear in future

## Build notes
### Current
| OS  | Comment |
|-----|---------|
| Linux glibc amd64/aarch64| Build on CirrusCI with **Fedora Rawhide**, **rust from fedora repo** |
| Linux musl amd64/aarch64 | Build on CirrusCI with **Alpine Latest**, **rust from alpine repo** |
| FreeBSD amd64 | Build on CirrusCI wit FreeBSD RELEASE, repo modified to fetch not quarterly but **latest**, **rust from repo** |
| DragonflyBSD | Build on GH **Rust from dfly repo** |
| NetBSD amd64| Build on GH **Rust from NetBSD repo** |
| MacOS X amd64 | Build on GH, **rust latest-stable from GH checkout** |
| MacOS X silicon | Build on CirrusCI, **Rust from homebrew** |
| Windows amd64 | Build on GH, **Rust from GH checkout** |
| Windows aarch64 | Build on GH, **Rust from GH checkout**  |

### TODO
| OS  | Comment |
|-----|---------|
| ~OpenBSD amd64~ | Needs gh action runner fix, see [this issue](https://github.com/vmactions/openbsd-vm/issues/12) |
| ~FreeBSD aarch64~ | Rust tier 3 support, probably no cross-compilation possible, no aarch64 runner |
| ~NetBSD aarch64~ |   Rust tier 3 support, probably no cross-compilation possible, no aarch64 runner  |
| ~Illumos~ | No research, no ready runners, maybe @vmactions could add support as he maintains Solaris runner |
| ~Redox~ | No research, no ready runners  |
| ~Haiku~ | No research, no ready runners  |
| ~Fuschia/Dhalia~ | No research, no ready runners |


## GitHub Download Stats

| Revision  | dl |
|-----------|-----------------|
|  *0.2.2*  | ![GitHub release (latest by SemVer including pre-releases)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.2.2/total?label=%20) |
|  *0.2.0*  | ![GitHub release (latest by SemVer including pre-releases)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.2.0/total?label=%20) |
|  *0.1.5*  | ![GitHub release (latest by SemVer including pre-releases)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.5/total?label=%20) |
|  *0.1.4*  | ![GitHub release (latest by SemVer including pre-releases)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.4/total?label=%20) |
|  *0.1.3*  | ![GitHub release (latest by SemVer including pre-releases)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.3/total?label=%20) |
|  *0.1.0*  | ![GitHub release (latest by SemVer including pre-releases)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.0/total?label=%20) |


### amd64
| Revision | Linux glibc | Linux musl | FreeBSD | MacOS X | Windows | NetBSD | DragonflyBSD |
|----------|-------------|------------|---------|---------|---------|--------|--------------|
|  *0.2.2*  | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.2/hctl-linux-glibc-amd64?label=%20) | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.2/hctl-linux-musl-amd64?label=%20) | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.2/hctl-freebsd-amd64?label=%20) | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.2/hctl-macosx-amd64?label=%20) | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.2/hctl-windows-amd64?label=%20) | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.2/hctl-netbsd-amd64?label=%20) | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.2/hctl-dragonfybsd-amd64?label=%20) |
|  *0.2.0*  | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.2.0/hctl-linux-glibc-amd64?label=%20) | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.2.0/hctl-linux-musl-amd64?label=%20) | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.2.0/hctl-freebsd-amd64?label=%20) | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.2.0/hctl-macosx-amd64?label=%20) | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.2.0/hctl-windows-amd64?label=%20) | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.2.0/hctl-netbsd-amd64?label=%20) | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.2.0/hctl-dragonfybsd-amd64?label=%20) |
|  *0.1.5*  | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.5/hctl-linux-glibc-amd64?label=%20) | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.5/hctl-linux-musl-amd64?label=%20) | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.5/hctl-freebsd-amd64?label=%20) | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.5/hctl-macosx-amd64?label=%20) | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.5/hctl-windows-amd64?label=%20) | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.5/hctl-netbsd-amd64?label=%20) | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.5/hctl-dragonfybsd-amd64?label=%20) |
|  *0.1.4*  | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.4/hctl-linux-glibc-amd64?label=%20) | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.4/hctl-linux-musl-amd64?label=%20) | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.4/hctl-freebsd-amd64?label=%20) | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.4/hctl-macosx-amd64?label=%20) | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.4/hctl-windows-amd64?label=%20) | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.4/hctl-netbsd-amd64?label=%20) | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.4/hctl-dragonfybsd-amd64?label=%20) |
|  *0.1.3*  | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.3/hctl-linux-glibc-amd64?label=%20) | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.3/hctl-linux-musl-amd64?label=%20) | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.3/hctl-freebsd-amd64?label=%20) | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.3/hctl-macosx-amd64?label=%20) | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.3/hctl-windows-amd64?label=%20) | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.3/hctl-netbsd-amd64?label=%20) | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.3/hctl-dragonfybsd-amd64?label=%20) |
|  *0.1.0*  | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.0/hctl-linux-glibc-amd64?label=%20) | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.0/hctl-linux-musl-amd64?label=%20) | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.0/hctl-freebsd-amd64?label=%20) | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.0/hctl-macosx-amd64?label=%20) | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.0/hctl-windows-amd64?label=%20) | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.0/hctl-netbsd-amd64?label=%20) | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.0/hctl-dragonfybsd-amd64?label=%20) |

### aarch64
| Revision | Linux glibc | Linux musl |  MacOS X | Windows |
|----------|-------------|------------|----------|---------|
|  *0.2.2*  | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.2/hctl-linux-glibc-aarch64?label=%20) | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.2/hctl-linux-musl-aarch64?label=%20) | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.2/hctl-macosx-silicon?label=%20) | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.2/hctl-windows-aarch64.exe?label=%20)  |
|  *0.2.0*  | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.2.0/hctl-linux-glibc-aarch64?label=%20) | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.2.0/hctl-linux-musl-aarch64?label=%20) | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.2.0/hctl-macosx-silicon?label=%20) | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.0/hctl-windows-aarch64.exe?label=%20)  |
|  *0.1.5*  | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.5/hctl-linux-glibc-aarch64?label=%20) | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.5/hctl-linux-musl-aarch64?label=%20) | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.5/hctl-macosx-silicon?label=%20) | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads/michalszmidt/hctl/0.1.5/hctl-windows-aarch64.exe?label=%20)  |
|  *0.1.4*  | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.4/hctl-linux-glibc-aarch64?label=%20) | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.4/hctl-linux-musl-aarch64?label=%20) | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.4/hctl-macosx-silicon?label=%20) | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads/michalszmidt/hctl/0.1.4/hctl-windows-aarch64.exe?label=%20)  |
|  *0.1.3*  | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.3/hctl-linux-glibc-aarch64?label=%20) | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.3/hctl-linux-musl-aarch64?label=%20) | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.3/hctl-macosx-silicon?label=%20) | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads/michalszmidt/hctl/0.1.3/hctl-windows-aarch64.exe?label=%20)  |
|  *0.1.0*  | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.0/hctl-linux-glibc-aarch64?label=%20) | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.0/hctl-linux-musl-aarch64?label=%20) | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.0/hctl-macosx-silicon?label=%20) | ![GitHub release (latest by SemVer and asset)](https://img.shields.io/github/downloads/michalszmidt/hctl/0.1.0/hctl-windows-aarch64.exe?label=%20)  |


**TODO**, help needed 
I'd like to package this app for at least:
- Alpine Linux
- Void Linux
- Arch Linux
- FreeBSD