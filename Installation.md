# Prerequisites, dependencies
### `openssl`

- **\*nix systems (linux, BSD, mac)**: should be already there, if not install it from your package repo like `brew install openssl@3`
- **windows**: install from `choco`, `scoop`, `vcpkg` or any other way that won't welcome viruses.

Note that you can get rid of openssl dependency if you want, by building from source with modified dependencies, see building from source.

# Downloads
## [From release page](https://github.com/michalszmidt/hctl/releases/latest)

**Important!!!** Tables are compatible with latest release only, if there is regression, OS is removed from table, but you can download older releases for your platform manually [from release page](https://github.com/michalszmidt/hctl/releases/latest)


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
| Illumos |

</td><td>
    
| amd64 | aarch64 |
|-------|---------|
|[app](https://github.com/michalszmidt/hctl/releases/download/latest/hctl-linux-glibc-amd64), [sha256](https://github.com/michalszmidt/hctl/releases/download/latest/sha256-hctl-linux-glibc-amd64) | [app](https://github.com/michalszmidt/hctl/releases/download/latest/hctl-linux-glibc-aarch64), [sha256](https://github.com/michalszmidt/hctl/releases/download/latest/sha256-hctl-linux-glibc-aarch64) |
| [app](https://github.com/michalszmidt/hctl/releases/download/latest/hctl-linux-musl-amd64), [sha256](https://github.com/michalszmidt/hctl/releases/download/latest/sha256-hctl-linux-musl-amd64) | [app](https://github.com/michalszmidt/hctl/releases/download/latest/hctl-linux-musl-aarch64), [sha256](https://github.com/michalszmidt/hctl/releases/download/latest/sha256-hctl-linux-musl-aarch64) |
| [app](https://github.com/michalszmidt/hctl/releases/download/latest/hctl-macosx-amd64), [sha256](https://github.com/michalszmidt/hctl/releases/download/latest/sha256-hctl-macosx-amd64) | [app](https://github.com/michalszmidt/hctl/releases/download/latest/hctl-macosx-silicon), [sha256](https://github.com/michalszmidt/hctl/releases/download/latest/sha256-hctl-macosx-silicon) |
| [app](https://github.com/michalszmidt/hctl/releases/download/latest/hctl-windows-amd64.exe), [sha256](https://github.com/michalszmidt/hctl/releases/download/latest/sha256-hctl-windows-amd64.exe.txt) | [app](https://github.com/michalszmidt/hctl/releases/download/latest/hctl-windows-aarch64.exe), [sha256](https://github.com/michalszmidt/hctl/releases/download/latest/sha256-hctl-windows-aarch64.exe.txt) |
| [app](https://github.com/michalszmidt/hctl/releases/download/latest/hctl-freebsd-amd64), [sha256](https://github.com/michalszmidt/hctl/releases/download/latest/sha256-hctl-freebsd-amd64) | NSU |
| [app](https://github.com/michalszmidt/hctl/releases/download/latest/hctl-netbsd-amd64), [sha256](https://github.com/michalszmidt/hctl/releases/download/latest/sha256-hctl-netbsd-amd64) | NSU |
| [app](https://github.com/michalszmidt/hctl/releases/download/latest/hctl-illumos-amd64), [sha256](https://github.com/michalszmidt/hctl/releases/download/latest/sha256-hctl-illumos-amd64) | NSU |
</td><td>

| amd64 | aarch64 |
|-------|---------|
| [![Build Status](https://img.shields.io/github/actions/workflow/status/michalszmidt/hctl/release_linux_glibc_amd64.yml)](https://github.com/michalszmidt/hctl/actions) | [![Build Status](https://api.cirrus-ci.com/github/michalszmidt/hctl.svg?task=LinuxGlibcAarch64)](https://cirrus-ci.com/github/michalszmidt/hctl) |
| [![Build Status](https://img.shields.io/github/actions/workflow/status/michalszmidt/hctl/release_linux_musl_amd64.yml)](https://github.com/michalszmidt/hctl/actions) | [![Build Status](https://api.cirrus-ci.com/github/michalszmidt/hctl.svg?task=LinuxMuslAarch64)](https://cirrus-ci.com/github/michalszmidt/hctl) |
| [![Build Status](https://img.shields.io/github/actions/workflow/status/michalszmidt/hctl/release_macosx_amd64.yml)](https://github.com/michalszmidt/hctl/actions) | [![Build Status](https://api.cirrus-ci.com/github/michalszmidt/hctl.svg?task=MacosxSilicon)](https://cirrus-ci.com/github/michalszmidt/hctl) |
| [![Build Status](https://img.shields.io/github/actions/workflow/status/michalszmidt/hctl/release_windows_amd64.yml)](https://github.com/michalszmidt/hctl/actions) | [![Build Status](https://img.shields.io/github/actions/workflow/status/michalszmidt/hctl/release_windows_aarch64.yml)](https://github.com/michalszmidt/hctl/actions) |
| [![Build Status](https://img.shields.io/github/actions/workflow/status/michalszmidt/hctl/release_freebsd_amd64.yml)](https://github.com/michalszmidt/hctl/actions) | NSU |
| [![Build Status](https://img.shields.io/github/actions/workflow/status/michalszmidt/hctl/release_netbsd_amd64.yml)](https://github.com/michalszmidt/hctl/actions) | NSU |
| [![Build Status](https://img.shields.io/github/actions/workflow/status/michalszmidt/hctl/release_illumos_amd64.yml)](https://github.com/michalszmidt/hctl/actions) | NSU |

</td></tr> </table> 

<!-- 
| DragonflyBSD |
| [app](https://github.com/michalszmidt/hctl/releases/download/latest/hctl-dragonflybsd-amd64), [sha256](https://github.com/michalszmidt/hctl/releases/download/latest/sha256-hctl-dragonflybsd-amd64) | N/A |
| [![Build Status](https://img.shields.io/github/actions/workflow/status/michalszmidt/hctl/release_dragonflybsd_amd64.yml)](https://github.com/michalszmidt/hctl/actions) | N/A |

| OpenBSD |
| [app](https://github.com/michalszmidt/hctl/releases/download/latest/hctl-openbsd-amd64), [sha256](https://github.com/michalszmidt/hctl/releases/download/latest/sha256-hctl-openbsd-amd64) | NSU |
| [![Build Status](https://img.shields.io/github/actions/workflow/status/michalszmidt/hctl/release_openbsd_amd64.yml)](https://github.com/michalszmidt/hctl/actions) | NSU |
-->

- NSU - Not Set Up Yet, likely will appear in future

## Build notes
### Current
| OS  | Comment |
|-----|---------|
| **Linux** glibc/musl amd64| Build on GH with Fedora:latest and Alpine:edge, rust from rustup, openssl3, gcc |
| **Linux** glibc aarch64 | Build on CirrusCI with Fedora:latest, official newest rust from rustup, openssl3, gcc |
| **Linux** musl aarch64 | Build on CirrusCI with Alpine Latest, patched rust from alpine repo, openssl3, gcc |
| **FreeBSD** amd64 | Build on GH wit FreeBSD-14-RELEASE, repo modified to fetch not quarterly but **latest**, rust from rustup, openssl3, clang/llvm |
| **NetBSD** amd64| Build on GH, rust from rustup |
| **MacOS X** amd64 | Build on GH, rust from GH checkout updated to latest, openssl3 |
| **MacOS X** silicon | Build on CirrusCI, official newest rust, openssl3 |
| **Windows** amd64 | Build on GH, rust from GH checkout updated, openssl3 from vcpkg |
| **Windows** aarch64 | Build on GH, rust from GH checkout updated, openssl3 from vcpkg |
| **Illumos** amd64 | Build on GH, Rust from rustup |

### Broken 

_but will work probably with next release_

| OS  | Comment |
|-----|---------|
| ~**DragonflyBSD** amd64~ | Build on GH, Rust tier 3 support, for 0.2.6 too old rust from repo |

<!-- | ~**OpenBSD** adm64~ |  Build on GH, Rust tier 3 support, for 0.2.6 too old rust from repo | -->

### TODO
| OS  | Comment |
|-----|---------|
| ~FreeBSD aarch64~ | Rust tier 3 support, probably no cross-compilation possible, no aarch64 runner |
| ~NetBSD aarch64~ | Rust tier 3 support, probably no cross-compilation possible, no aarch64 runner  |
| ~Solaris 11.4~ | EOL, There's runner but dunno if package manager works correctly |
| ~Redox~ | No research, no ready runners  |
| ~Haiku~ | No research, no ready runners  |
| ~Fuschia/Dhalia~ | No research, no ready runners |

Rust tier 3 support means that you won't fetch anything from `sh.rustup.rs` but your OS vendor should provide it somehow (usually it's in repo) This is no problem unless:
- Rust version there is too old
- You want to cross-compile for same os but diffrent arch

The second one should be possible, however I couldn't find docs.
Basically, the  rusup part `rustup target add ...` needs to be done manually. (In theory - check whether rust versions match, fetch target from your vendor multilib repo, then make rust aware of it).

Probably best workaround is package request to official vendor repo, as they have runners for different arches.

## GitHub Download Stats

| Revision  | dl |
|-----------|-----------------|
|  *0.2.7*  | ![GitHub release (latest by SemVer including pre-releases)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.2.7/total?label=%20) |
|  *0.2.6*  | ![GitHub release (latest by SemVer including pre-releases)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.2.6/total?label=%20) |
|  *0.2.5*  | ![GitHub release (latest by SemVer including pre-releases)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.2.5/total?label=%20) |
|  *0.2.4*  | ![GitHub release (latest by SemVer including pre-releases)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.2.4/total?label=%20) |
|  *0.2.3*  | ![GitHub release (latest by SemVer including pre-releases)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.2.3/total?label=%20) |
|  *0.2.2*  | ![GitHub release (latest by SemVer including pre-releases)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.2.2/total?label=%20) |
|  *0.2.0*  | ![GitHub release (latest by SemVer including pre-releases)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.2.0/total?label=%20) |
|  *0.1.5*  | ![GitHub release (latest by SemVer including pre-releases)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.5/total?label=%20) |
|  *0.1.4*  | ![GitHub release (latest by SemVer including pre-releases)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.4/total?label=%20) |
|  *0.1.3*  | ![GitHub release (latest by SemVer including pre-releases)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.3/total?label=%20) |
|  *0.1.0*  | ![GitHub release (latest by SemVer including pre-releases)](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.0/total?label=%20) |


### amd64
| Revision | Linux glibc | Linux musl | FreeBSD | MacOS X | Windows | NetBSD | OpenBSD | Illumos |
|----------|-------------|------------|---------|---------|---------|--------|------|------------|
|  *0.2.7*  | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.7/hctl-linux-glibc-amd64?label=%20) | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.7/hctl-linux-musl-amd64?label=%20) | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.7/hctl-freebsd-amd64?label=%20) | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.7/hctl-macosx-amd64?label=%20) | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.7/hctl-windows-amd64.exe?label=%20) | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.7/hctl-netbsd-amd64?label=%20) | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.7/hctl-openbsd-amd64?label=%20)  | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.7/hctl-illumos-amd64?label=%20) |
|  *0.2.6*  | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.6/hctl-linux-glibc-amd64?label=%20) | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.6/hctl-linux-musl-amd64?label=%20) | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.6/hctl-freebsd-amd64?label=%20) | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.6/hctl-macosx-amd64?label=%20) | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.6/hctl-windows-amd64.exe?label=%20) | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.6/hctl-netbsd-amd64?label=%20) | :no_entry_sign:  | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.6/hctl-illumos-amd64?label=%20) |
|  *0.2.5*  | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.5/hctl-linux-glibc-amd64?label=%20) | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.5/hctl-linux-musl-amd64?label=%20) | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.5/hctl-freebsd-amd64?label=%20) | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.5/hctl-macosx-amd64?label=%20) | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.5/hctl-windows-amd64.exe?label=%20) | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.5/hctl-netbsd-amd64?label=%20) | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.5/hctl-openbsd-amd64?label=%20) | :no_entry_sign: |
|  *0.2.4*  | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.4/hctl-linux-glibc-amd64?label=%20) | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.4/hctl-linux-musl-amd64?label=%20) | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.4/hctl-freebsd-amd64?label=%20) | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.4/hctl-macosx-amd64?label=%20) | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.4/hctl-windows-amd64.exe?label=%20) | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.4/hctl-netbsd-amd64?label=%20) | :no_entry_sign:  | :no_entry_sign: |
|  *0.2.3*  | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.3/hctl-linux-glibc-amd64?label=%20) | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.3/hctl-linux-musl-amd64?label=%20) | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.3/hctl-freebsd-amd64?label=%20) | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.3/hctl-macosx-amd64?label=%20) | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.3/hctl-windows-amd64.exe?label=%20) | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.3/hctl-netbsd-amd64?label=%20) | :no_entry_sign: | :no_entry_sign: |
|  *0.2.2*  | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.2/hctl-linux-glibc-amd64?label=%20) | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.2/hctl-linux-musl-amd64?label=%20) | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.2/hctl-freebsd-amd64?label=%20) | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.2/hctl-macosx-amd64?label=%20) | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.2/hctl-windows-amd64.exe?label=%20) | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.2/hctl-netbsd-amd64?label=%20) | :no_entry_sign: | :no_entry_sign:|
|  *0.2.0*  | ![Asset](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.2.0/hctl-linux-glibc-amd64?label=%20) | ![Asset](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.2.0/hctl-linux-musl-amd64?label=%20) | ![Asset](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.2.0/hctl-freebsd-amd64?label=%20) | ![Asset](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.2.0/hctl-macosx-amd64?label=%20) | ![Asset](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.2.0/hctl-windows-amd64.exe?label=%20) | ![Asset](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.2.0/hctl-netbsd-amd64?label=%20) | :no_entry_sign: | :no_entry_sign:|
|  *0.1.5*  | ![Asset](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.5/hctl-linux-glibc-amd64?label=%20) | ![Asset](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.5/hctl-linux-musl-amd64?label=%20) | ![Asset](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.5/hctl-freebsd-amd64?label=%20) | ![Asset](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.5/hctl-macosx-amd64?label=%20) | ![Asset](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.5/hctl-windows-amd64.exe?label=%20) | ![Asset](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.5/hctl-netbsd-amd64?label=%20) | :no_entry_sign: |  :no_entry_sign:|
|  *0.1.4*  | ![Asset](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.4/hctl-linux-glibc-amd64?label=%20) | ![Asset](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.4/hctl-linux-musl-amd64?label=%20) | ![Asset](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.4/hctl-freebsd-amd64?label=%20) | ![Asset](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.4/hctl-macosx-amd64?label=%20) | ![Asset](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.4/hctl-windows-amd64.exe?label=%20) | ![Asset](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.4/hctl-netbsd-amd64?label=%20) | :no_entry_sign: |  :no_entry_sign: |
|  *0.1.3*  | ![Asset](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.3/hctl-linux-glibc-amd64?label=%20) | ![Asset](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.3/hctl-linux-musl-amd64?label=%20) | ![Asset](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.3/hctl-freebsd-amd64?label=%20) | ![Asset](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.3/hctl-macosx-amd64?label=%20) | ![Asset](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.3/hctl-windows-amd64.exe?label=%20) | ![Asset](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.3/hctl-netbsd-amd64?label=%20) | :no_entry_sign: | :no_entry_sign: |
|  *0.1.0*  | ![Asset](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.0/hctl-linux-glibc-amd64?label=%20) | ![Asset](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.0/hctl-linux-musl-amd64?label=%20) | ![Asset](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.0/hctl-freebsd-amd64?label=%20) | ![Asset](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.0/hctl-macosx-amd64?label=%20) | ![Asset](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.0/hctl-windows-amd64.exe?label=%20) | ![Asset](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.0/hctl-netbsd-amd64?label=%20) | :no_entry_sign: |  :no_entry_sign: |

### aarch64
| Revision | Linux glibc | Linux musl |  MacOS X | Windows |
|----------|-------------|------------|----------|---------|
|  *0.2.7*  | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.7/hctl-linux-glibc-aarch64?label=%20) | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.7/hctl-linux-musl-aarch64?label=%20) | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.7/hctl-macosx-silicon?label=%20) | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.7/hctl-windows-aarch64.exe?label=%20)  |
|  *0.2.6*  | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.6/hctl-linux-glibc-aarch64?label=%20) | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.6/hctl-linux-musl-aarch64?label=%20) | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.6/hctl-macosx-silicon?label=%20) | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.6/hctl-windows-aarch64.exe?label=%20)  |
|  *0.2.5*  | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.5/hctl-linux-glibc-aarch64?label=%20) | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.5/hctl-linux-musl-aarch64?label=%20) | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.5/hctl-macosx-silicon?label=%20) | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.5/hctl-windows-aarch64.exe?label=%20)  |
|  *0.2.4*  | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.4/hctl-linux-glibc-aarch64?label=%20) | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.4/hctl-linux-musl-aarch64?label=%20) | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.4/hctl-macosx-silicon?label=%20) | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.4/hctl-windows-aarch64.exe?label=%20)  |
|  *0.2.3*  | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.3/hctl-linux-glibc-aarch64?label=%20) | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.3/hctl-linux-musl-aarch64?label=%20) | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.3/hctl-macosx-silicon?label=%20) | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.3/hctl-windows-aarch64.exe?label=%20)  |
|  *0.2.2*  | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.2/hctl-linux-glibc-aarch64?label=%20) | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.2/hctl-linux-musl-aarch64?label=%20) | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.2/hctl-macosx-silicon?label=%20) | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.2/hctl-windows-aarch64.exe?label=%20)  |
|  *0.2.0*  | ![Asset](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.2.0/hctl-linux-glibc-aarch64?label=%20) | ![Asset](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.2.0/hctl-linux-musl-aarch64?label=%20) | ![Asset](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.2.0/hctl-macosx-silicon?label=%20) | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.2.0/hctl-windows-aarch64.exe?label=%20)  |
|  *0.1.5*  | ![Asset](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.5/hctl-linux-glibc-aarch64?label=%20) | ![Asset](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.5/hctl-linux-musl-aarch64?label=%20) | ![Asset](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.5/hctl-macosx-silicon?label=%20) | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.1.5/hctl-windows-aarch64.exe?label=%20)  |
|  *0.1.4*  | ![Asset](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.4/hctl-linux-glibc-aarch64?label=%20) | ![Asset](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.4/hctl-linux-musl-aarch64?label=%20) | ![Asset](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.4/hctl-macosx-silicon?label=%20) | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.1.4/hctl-windows-aarch64.exe?label=%20)  |
|  *0.1.3*  | ![Asset](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.3/hctl-linux-glibc-aarch64?label=%20) | ![Asset](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.3/hctl-linux-musl-aarch64?label=%20) | ![Asset](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.3/hctl-macosx-silicon?label=%20) | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.1.3/hctl-windows-aarch64.exe?label=%20)  |
|  *0.1.0*  | ![Asset](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.0/hctl-linux-glibc-aarch64?label=%20) | ![Asset](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.0/hctl-linux-musl-aarch64?label=%20) | ![Asset](https://img.shields.io/github/downloads-pre/michalszmidt/hctl/0.1.0/hctl-macosx-silicon?label=%20) | ![Asset](https://img.shields.io/github/downloads/michalszmidt/hctl/0.1.0/hctl-windows-aarch64.exe?label=%20)  |
