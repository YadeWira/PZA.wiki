# The zpaq-std plugin

PZA also builds as a codec plugin for
[zpaq-std](https://github.com/YadeWira/zpaq-std) (2.19.0 or later, plugin
ABI 1), so the zip, gzip and zlib files inside a zpaq archive get PZA's
treatment, and any zpaq can still extract the archive.

## Installing

Take `pza-VERSION-zpaqstd-PLATFORM` from the
[latest release](https://github.com/YadeWira/PZA/releases/latest) and put its
`codecs/pza.so` (`pza.dll` on Windows x64, `pza32.dll` for a 32-bit zpaq-std)
in the `codecs/` folder next to zpaq-std's binary; `pas/plugin/build.sh DIR`
builds it from source (`pza-vVERSION-zpaqstd.tar.gz` has only the sources
it needs). zpaq-std does not ship it yet, so it is named by hand:

```sh
zpaq-std a site.zpaq site/ -sae:pza:pza1 -m5     # use pza1 where it pays
zpaq-std a test.zpaq site/ -sat:pza:pza1 -m5     # the same, and check each block with the ZPAQL too
```

## The codec: pza1

| files | stream | ZPAQL |
|---|---|---|
| gzip, zip and zlib files with at least one deflate stream zlib wrote (kind 0: zlib's parameters, levels 1 to 9) | `pzapza1`'s, version 1: the raw bytes, and each such stream as the bytes it holds and its parameters; every other stream as raw bytes | zpaq `-m5`'s text model, and a PCOMP of 8,853 bytes (PJA's zpaqlc, `opt=3`) that deflates the streams again with PPA's `deflate.zl` |

- **Any zpaq extracts it.** Each block carries its decoder; checked with
  zpaq 7.15, which knows nothing of PZA.
- **zpaq-std keeps the smaller block.** It compresses each block twice,
  with pza1's model and as `-m` says ("zpaqsam"), and keeps the smaller
  one; a file pza1 would not shrink costs nothing.
- **Several files in a block.** The decoder starts afresh after each
  segment (`query(ZS_QUERY_SEGMENTS)` is 1), so many small `.gz` files
  share a block and its decoder.
- **What it does not take.** Streams other encoders wrote (GNU gzip at
  some settings, Info-ZIP, 7-Zip, PKZIP: recipe kinds 1 to 3) stay as raw
  bytes in pza1: their recipes need PPA's predictor, which has no ZPAQL
  yet. The `pza` command takes them all.
- **How much it opens.** Up to 16 times the file + 1 MiB, and 256 MiB in
  all; what passes that stays as raw bytes and is never held in memory
  (since 0.2.0). A call takes about 4 to 7 times what the file holds.
- **Frozen.** The name goes with its stream and its decoder: a new stream
  or a new decoder will be a new codec name, and pza1 stays to read.
  `tools/gen_pzadec.py --check` (CI) fails when `pza1zpaql.inc` is not what
  its sources give; the compiler (`vendor/pja`) and `deflate.zl`
  (`vendor/ppa/zpaql`) are pinned.

## Query arguments

`query(ZS_QUERY_ZPAQL_ARGS)` gives `$3 | $4 << 8 | $5 << 16`: log2 of the
PCOMP's H in words, of its M in bytes, and of the MATCH's hash table (from
the largest segment of the block: `-m5`'s 22 at 16 MiB, two bits less than
the segment's log2, within bounds).

## How it compares

One archive of each test set ([[Benchmarks]]), zpaq-std 2.21.0, 8
threads, every file extracted and compared:

| set | zpaq-std `-m5` | zpaq-std `-sae:pza:pza1 -m5` | `pza a` (each file) |
|---|---|---|---|
| gzip (18 files, 17.4 MB) | 76.36% | 75.12% | 27.23% |
| zip family (56, 45.8 MB) | 39.36% | 37.69% | 38.31% |
| a C sources `.tar.gz` (3.4 MB) | 99.92% | 49.75% | 51.03% |

Where the streams are zlib's (the tarball), the plugin matches the
command, and one solid block of zip files beats it. On the gzip set the
command is far ahead: pza1 takes only kind-0 streams, and keeps as bytes
those the command rebuilds with kinds 1 to 3, the likely cause. Closing
that gap needs those recipes in ZPAQL.
