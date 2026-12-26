# Installing

Each [release](https://github.com/YadeWira/PZA/releases/latest) carries the
`pza` command for the five platforms CI builds and tests on (see
[[Platforms]]), each built on its own platform. macOS support is
theoretical, not tested, and a release has no files for it.

| platform | archive | notes |
|---|---|---|
| Linux x86-64 | `pza-VERSION-linux-x86_64.tar.gz` | glibc 2.34 or later |
| Linux x86 (32-bit) | `pza-VERSION-linux-x86.tar.gz` | glibc 2.34 or later |
| Linux arm64 | `pza-VERSION-linux-arm64.tar.gz` | glibc 2.34 or later |
| Windows x64 | `pza-VERSION-windows-x64.zip` | |
| Windows x86 (32-bit) | `pza-VERSION-windows-x86.zip` | Windows XP or later |

Each archive holds `pza` (`pza.exe` on Windows), the README, the licenses,
the command's manual (`CLI.md`) and what stays readable from one release to
the next (`STABILITY.md`). Put `pza` somewhere on your `PATH`; there is
nothing else to install, and `pza selftest` checks it.

libpza, the C library and 7-Zip codec, is in `pza-VERSION-lib-PLATFORM`
(see [[Library and 7-Zip|Library-and-7-Zip]]).

The zpaq-std plugin is in archives of its own,
`pza-VERSION-zpaqstd-PLATFORM` (see
[[The zpaq-std plugin|The-zpaq-std-plugin]]), and `SHA256SUMS` covers them
all.

## Checking a download

```sh
sha256sum -c --ignore-missing SHA256SUMS      # Linux
shasum -a 256 -c --ignore-missing SHA256SUMS  # macOS
```

On Windows, `Get-FileHash FILE` in PowerShell (or
`certutil -hashfile FILE SHA256` in `cmd`) and compare by eye.

## From source, and other platforms

FreePascal 3.2 and a C compiler, one command (see [[Building]]):

```sh
git clone https://github.com/YadeWira/PZA && cd PZA
./build.sh                  # -> build/pza
build/pza selftest          # the samples inside the binary
```

Anything FreePascal 3.2 targets should build; see [[Building]]. The
`.pza` files are the same bytes on every platform: one made on one opens on
any other.
