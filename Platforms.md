# Platforms

| OS | Architectures | State |
|---|---|---|
| Linux | x86-64 | built and tested in CI; developed here |
| Linux | AArch64 | built and tested in CI; `.pza` byte-identical to x86-64's |
| Linux | x86 (32-bit) | built and tested in CI; `.pza` byte-identical to x86-64's |
| macOS | arm64 (Apple silicon) | theoretical support: not tested, see below |
| Windows | x86-64 | built and tested in CI (MinGW-w64 gcc for the C part); checked on Windows 10 |
| Windows | x86 | built and tested in CI; checked on Windows XP SP3 |

On Linux and Windows CI (`.github/test.sh`) builds the command and the unit
tests, checks the model against libzpaq's blocks, runs the command line's
checks and the selftest, takes every sample through `pza a` and `pza x`,
and writes the SHA-256 of every sample's `.pza` (and of the zpaq-std
codec's streams). A last job compares those hashes across the five: a `.pza`
made on one decodes on any other, and the same file gives the same `.pza`
everywhere, with any number of threads.

macOS support is theoretical: GitHub's macOS machines are too busy to count
on, so CI does not wait for them. A workflow of its own (`macos.yml`, run by
hand) runs the same checks there and compares the hashes with Linux's.

The C part (vendor/ppa's deflate engine and the model's mixer loops) is
built with each platform's compiler: gcc, `gcc -m32`, MinGW-w64 gcc and
clang; CI builds it with clang too where gcc is the default.

Before 0.1.0, the files the release workflow builds were run in virtual
machines too: Windows XP SP3 (the x86 command: the selftest, the same
`.pza` bytes as Linux's, and no input overwritten) and Windows 10 (both
commands, and both plugins in zpaq-std). Not yet: static ARM builds for
Android.
