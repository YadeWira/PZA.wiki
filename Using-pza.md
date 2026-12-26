# Using pza

```
pza a [options] FILE...     compress:  site.zip -> site.zip.pza, logs.tar.gz -> logs.tar.gz.pza
pza x [options] FILE...     extract:   site.zip.pza -> site.zip
pza list FILE...            what each .pza holds: original size, stored size, hash
pza t FILE...               test each .pza: extract and verify in memory, write nothing
pza info FILE...            the structure of each file, and what PZA does with it
pza report [FILE]           a bug report (no file contents) and a link to open an issue
pza bench FILE...           how fast this machine runs a, a --no-verify and x on them
pza selftest                the samples inside the binary
pza --version               the build, the compiler and the system
```

## Examples

```sh
pza a site.zip                      # site.zip.pza next to it
pza a *.gz *.jar --output-dir=packed
pza x packed/*.pza -o restored/     # back, into another folder
pza list packed/*.pza               # sizes and hashes, without extracting
pza t packed/*.pza                  # check them without writing anything
pza a --fast big.tar.gz             # about 3 times as fast, a few percent larger
pza a --best big.tar.gz             # a few percent smaller above 16 MiB, slower
pza a -th 2 *.zip                   # at most two threads
pza info site.zip                   # how many streams PZA takes, and the size it expects
pza a --json *.zip > out.jsonl      # one JSON object a file, then a summary
```

On Windows `pza` expands `*` and `?` itself (neither `cmd` nor PowerShell
does it for a program), and reads names in UTF-16, so any character works.

## Switches

| switch | what it does |
|---|---|
| `-o PATH` | output name with one input; a directory if it exists or ends in `/` |
| `--output-dir=DIR` | output directory |
| `-f`, `--force` | replace an existing output (only with something that verified); never an input, also under another name (a link) |
| `-th N`, `--threads=N` | threads; by default the processors, up to 8 (see below) |
| `--fast` | `a`: zpaq `-m4`'s model instead of `-m5`'s |
| `--best` | `a`: `-m5`'s model in 64 MiB blocks instead of 16 MiB |
| `--no-verify` | `a`: skip decompressing the result before writing |
| `--max-output=SIZE` | `x`, `t`: refuse an original declared above SIZE (`256M` by default; `0` = no limit, also on what its streams hold, which a few `.pza` of 0.1.0 and 0.2.0 need) |
| `--keep-corrupt` | `x`: keep an output that does not verify as `NAME.corrupt` |
| `-n`, `--dry-run` | do everything but write |
| `--no-sync` | `a`, `x`: do not wait for each output to reach the disk before it takes its name |
| `--clean-temps` | `a`, `x`: delete the temporaries an interrupted run left (only PZA's, older than an hour, whose process is gone) |
| `-q`, `--quiet` | only errors |
| `--stats` | `a`, `x`, `t`: where each file's time went |
| `--json` | `a`, `x`, `t`, `info`, `list`: one JSON object a line for each file, then a summary |
| `--cpu=PATH` | accepted for the family's scripts; PZA has one path, `plain` |
| `--` | everything after it is a file, even if it starts with a dash |

Values go with `=` or a space: `-th 4` or `--threads=4`, never `-th4`.

## Levels

The bytes PZA keeps (the streams' contents and everything around them) go
through a port of libzpaq's context-mixing model, the same model zpaq-std
uses at `-m4` and `-m5`:

| | model | blocks | speed (one thread) | size |
|---|---|---|---|---|
| `--fast` | `-m4` | 16 MiB | about 3 times the default | a few percent larger |
| default | `-m5` | 16 MiB | | |
| `--best` | `-m5` | 64 MiB | slower above 16 MiB: fewer blocks to share among threads | about 3% smaller above 16 MiB; the same `.pza` below, but for old PKZIP zips (about 0.1% smaller) and, in the next release, files with PNG images |

`x` reads all three; it does not need to be told which one wrote a file.

## Threads

`-th N` threads (by default the processors, up to 8). Several files run at
once, the largest first. When there are fewer files than threads, a file
whose data pass 16 MiB is cut into blocks that are coded at the same time.
The cut depends only on the file, so **the `.pza` is the same with any
`-th`**, on any machine.

## What to expect

- **An existing output is never replaced without `-f`.**
- **With several inputs, `-o` must be a directory**, so files cannot
  overwrite each other.
- **Names**: `a` appends `.pza` to the whole name and `x` removes it.
- **A `.pza` is never more than 30 bytes larger than its original**: a
  file PZA cannot shrink (no deflate stream it rebuilds, or a coded form
  that would not be smaller) is stored as it is.
- **Any file goes in**, whatever it is; PZA takes the deflate streams it
  can rebuild exactly and keeps every other byte as it is. See
  [[What PZA handles|What-PZA-handles]].

Exit status: 0 when every file went through, 1 when any failed (each with
its own line on stderr), 2 for a usage error, 3 for a bug in PZA (it says
so, and how to report it: [[Reporting bugs|Reporting-bugs]]), and 130, 143,
129 or 141 when Ctrl-C or a signal ended it (the files being written are
deleted first).

The full manual is
[doc/CLI.md](https://github.com/YadeWira/PZA/blob/main/doc/CLI.md).
