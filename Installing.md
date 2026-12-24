# Installing

PZA has no release yet: until the first one, build it from source
([[Building]]): FreePascal 3.2 and a C compiler, one command.

```sh
git clone https://github.com/YadeWira/PZA && cd PZA
./build.sh                  # -> build/pza
build/pza selftest          # the samples inside the binary
```

Put `build/pza` somewhere on your `PATH`; there is nothing else to install.

## The releases

Each release will carry, as the rest of the family does, the `pza` command
for the five platforms CI builds and tests on (see [[Platforms]]), each
built on its own platform; macOS support is theoretical, not tested, and a
release may come without its files:

| platform | archive | notes |
|---|---|---|
| Linux x86-64 | `pza-VERSION-linux-x86_64.tar.gz` | glibc 2.34 or later |
| Linux x86 (32-bit) | `pza-VERSION-linux-x86.tar.gz` | glibc 2.34 or later |
| Linux arm64 | `pza-VERSION-linux-arm64.tar.gz` | glibc 2.34 or later |
| macOS arm64 (Apple silicon) | `pza-VERSION-macos-arm64.tar.gz` | theoretical support, may be missing; not signed, see below |
| Windows x64 | `pza-VERSION-windows-x64.zip` | |
| Windows x86 (32-bit) | `pza-VERSION-windows-x86.zip` | |

Each archive will hold `pza` (`pza.exe` on Windows), the README, the
license, NOTICE and the command's manual (`CLI.md`), with `SHA256SUMS`
beside them, and the zpaq-std plugin for each platform (see
[[The zpaq-std plugin|The-zpaq-std-plugin]]).

## Checking a download

```sh
sha256sum -c --ignore-missing SHA256SUMS      # Linux
shasum -a 256 -c --ignore-missing SHA256SUMS  # macOS
```

On Windows, `Get-FileHash FILE` in PowerShell (or
`certutil -hashfile FILE SHA256` in `cmd`) and compare by eye.

## macOS

The binaries will not be signed, so Gatekeeper stops the first run. After
unpacking:

```sh
xattr -d com.apple.quarantine pza
```

## Other platforms

Anything FreePascal 3.2 targets should build; see [[Building]]. The
`.pza` files are the same bytes on every platform: one made on one opens on
any other.
