# Benchmarks

Measured on 2026-12-04 with PZA at commit 03a9def (format 1, codec
version 1), on two Xeon E5-2697A v4 (64 threads) running Debian 13, while
the machine had a load of about 55 from other work: sizes are exact, times
only rough.

## The sets

75 files (66.6 MB) from the shared corpus of sample files, in three sets:

- **gzip**: 18 files: `.tar.gz` and `.tgz` of mixed content (some holding
  JPEG, PNG, PDF and other archives), single `.gz` files, and six
  `.pack.gz` (pack200).
- **zip family**: 56 files: zip from the DOS era to today (shrink,
  implode, encryption, comments, data descriptors), jar, Krita `.kra`, a
  `.cbz`, a self-extracting zip, and zips of mixed content.
- **a large `.tar.gz`**: C sources, 3.4 MB (19.2 MB inside), made with
  zlib.

## Against other compressors

One file at a time, against precomp (0.4.8 from git, `-lt1`, its default
LZMA2), packZIP (0.1.0, zip only) and general-purpose compressors (xz
5.8.3 `-9e`, zstd 1.5.7 `--ultra -22 --long=27`, zpaq 7.15 `-m5`). Each
set's whole output against its input; a file a tool does not shrink counts
at its own size; every file was extracted and compared
(below).

| set | files | size | xz | zstd | zpaq | packZIP | precomp | PZA `--fast` | PZA |
|---|---|---|---|---|---|---|---|---|---|
| gzip (`.gz`, `.tgz`, `.pack.gz`) | 18 | 17.4 MB | 79.41% | 79.62% | 79.50% | 79.43% (zip only) | **26.11%** | 27.72% | 27.23% |
| zip family (zip, jar, kra, cbz, DOS-era zips) | 56 | 45.8 MB | 44.10% | 44.96% | 40.88% | 41.55% | 39.33% | 40.01% | **38.31%** |
| a `.tar.gz` of C sources (19.2 MB inside) | 1 | 3.4 MB | 99.99% | 99.93% | 99.89% | 99.99% | 68.85% | 54.94% | **51.03%** |

Time for all 75 files (66.6 MB), one thread each, on two Xeon E5-2697A v4
under a load of about 55 (so only roughly):

| | xz | zstd | zpaq | packZIP | precomp | PZA `--fast` | PZA |
|---|---|---|---|---|---|---|---|
| compress | 45 s | **32 s** | 583 s | 165 s | 100 s | 1,154 s | 2,585 s |
| extract | 1.8 s | **0.8 s** | 588 s | 3.7 s | 24 s | 376 s | 1,057 s |

PZA is the smallest on the zip family and on the source tarball, and
never larger than packZIP (smaller on 59 of the 75 files). precomp is smaller on the
gzip set and on the archives that hold JPEG, PNG or other archives
(it opens what is inside; the PZA measured here, 0.1.0, does not), 28 files against PZA's 40.
PZA is by far the slowest: its model is zpaq `-m5`'s, it searches each
stream's recipe, and it decodes its own output before writing.

Per file, the largest:

| file | size | xz | precomp | PZA |
|---|---|---|---|---|
| a jar of 357 stored entries | 19,198,652 | 6,224,876 | 5,942,427 | **5,366,692** |
| a `.tar.gz` of mixed content, archives inside | 6,785,339 | 5,525,908 | **680,518** | 754,586 |
| the same content as a zip | 6,781,107 | 758,960 | **655,396** | 755,338 |
| a self-extracting zip (an `.exe`) | 5,256,094 | 3,650,308 | **3,612,994** | 3,642,464 |
| the C sources' `.tar.gz` | 3,398,046 | 3,397,596 | 2,339,620 | **1,734,093** |
| a zip of mixed content | 1,552,232 | 1,494,328 | 1,077,884 | **935,575** |
| a pack200 `.pack.gz` | 1,072,732 | 467,876 | 467,310 | **420,617** |

precomp wins where the archive holds JPEG, PNG, PDF or other archives: it
opens them (packJPG and its own PNG and PDF handling, ten levels deep),
and 0.1.0 does not. The next release opens the JPEG and PNG images
([[What PZA handles|What-PZA-handles]]), not the PDFs nor the archives;
these tables have not been measured again with it. PZA wins where the data are the deflate streams'
own contents, or no stream at all: its model is stronger than LZMA2.

## Against archivers

One archive per set, 8 threads; every file extracted and compared. Size,
then the time to write / extract. 7-Zip 25.01 `-mx9`; zpaq-std 2.21.0
`-m5`; zpaq-std with PZA's plugin, `-sae:pza:pza1 -m5`.

| set | 7-Zip | zpaq-std | zpaq-std + PZA |
|---|---|---|---|
| gzip (18) | 75.75%, 3.4 / 0.5 s | 76.36%, 173 / 157 s | **75.12%**, 119 / 113 s |
| zip family (56) | 42.64%, 7.3 / 0.5 s | 39.36%, 215 / 352 s | **37.69%**, 509 / 158 s |
| `.tar.gz` of C sources | 99.98%, 0.4 / 0.0 s | 99.92%, 21 / 20 s | **49.75%**, 125 / 60 s |

zpaq-std + PZA is the smallest on every set, and any zpaq extracts its
archives without the plugin. On the gzip set it gains little: the plugin
takes only the streams zlib wrote (recipe kind 0), and the `pza` command,
which takes the others too, gets that set to 27.23%.

## How it was measured

- **Compressors**: each file alone, one thread: `pza a -th 1` and `pza x
  -th 1` (default and `--fast`); `precomp -lt1 FILE` and `precomp -r`
  (precomp 0.4.8, git a11b077, built with `-std=gnu99`); `packzip pack` and
  `unpack`; `xz -9e -T1`; `zstd --ultra -22 --long=27 -T1`; `zpaq a -m5
  -t1` and `zpaq x`. Every output restored and compared with `cmp`; a tool
  that failed or did not shrink a file counts at the file's size. PZA and
  zpaq ran 8 files at a time, the others one at a time.
- **Archivers**: one archive of each set, 8 threads (`7z a -mx9 -mmt8`,
  `zpaq-std a -m5 -t8`, `zpaq-std a -sae:pza:pza1 -m5 -t8`), extracted and
  every file compared.
- The scripts are in `/mnt/IA_LAB/agentes/pza/bench` on the machine they
  ran on (`run.sh`, `one.sh`, `arc/arc.sh`, `sum.py`).
