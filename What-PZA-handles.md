# What PZA handles

## Modeled

PZA reads a container only to find where its deflate streams start, and
takes a stream only after rebuilding it, from the bytes it holds and a
recipe, gave the very same bits.

| container | what is read |
|---|---|
| **zip** and what is built on it: jar, apk, cbz, kra, docx/xlsx/pptx, odt/ods, epub... | every local header from the start of the file; entries of method 8 (deflate), with or without a data descriptor, zip64 sizes. A header whose sizes do not fit the file (Krita writes its `mimetype` entry so) is read as one of unknown size, and the scan goes on at the next local header |
| **gzip**: `.gz`, `.tgz`, `.svgz`, `.pack.gz`... | every member, one after another, with its name, comment, extra field and header CRC (RFC 1952) |
| **zlib** | a stream at the start of the file: a bare `.zlib`, a git object |

The recipes are PPA's (vendor/ppa, `PREFLATE.md`), tried in this order:

| kind | what it says | streams of |
|---|---|---|
| 0 | zlib's parameters: level, strategy, window, memLevel | zlib at any setting (Python, Java, most zip and gzip tools) |
| 2 | a known encoder and its level | miniz, libdeflate, zlib-ng (Fedora's zlib, python-zlib-ng), zopfli (streams up to 64 KiB) |
| 1 | zlib's parameters and its flow: the flushes and changes along the stream | zlib driven with flushes |
| 3 | a predictor and its corrections | any other encoder (7-Zip, Info-ZIP, PKZIP, .NET, ...) |

Kind 0 costs a few bytes a stream; kind 3 costs more and is slower to find.
On the 75 test files (66.6 MB, see [[Benchmarks]]) PZA took 1,187 streams
(37.2 MB, holding 72.1 MB) with 50.8 KB of recipes, and did not rebuild 6,
in three DOS-era zips: those stay as their bytes.

## Images inside (the next release)

0.2.1 does not have this yet. The JPEG (and JPEG-LS) and PNG images among a
file's data, in a deflate stream or stored as they are, go through the
codecs of [PJA](https://github.com/YadeWira/PJA) and
[PPA](https://github.com/YadeWira/PPA). An image is taken only when its
codec gives it back exactly and it comes out smaller; one that repeats is
kept once. On 83 zip-based files of the sample corpus, half of them with
images, the `.pza` files are 11.2% smaller than 0.2.1's with `--fast`, and
took about 12% longer to make (on a busy machine, so roughly).

These stay with the other bytes, for the model:

- PNGs under 1 KB, which would cost more time than they save;
- an image whose own bytes repeat so much (a flat picture) that the model
  is likely to do better;
- images with far more pixels than their size suggests: a file's images
  together have a limit, 32 MiB plus 32 times their size, so that a small
  file cannot take gigabytes of memory or hours;
- JPEG 2000, GIF, WebP and the rest, and a JPEG inside another JPEG (a
  photo's thumbnail).

**A `.pza` with an image taken does not open with 0.2.1 or earlier**, which
say it is a later PZA's. A file without images gives the same `.pza` as
before, and the new version opens everything the earlier ones wrote.

zpaq-std's `pza1` and the 7-Zip method `PZA1` do not change: they leave
images as they are.

## As bytes

Everything else goes through the same model as it is: headers, CRCs,
central directories, stored entries, encrypted entries, entries of other
methods (shrink, implode, bzip2, LZMA), files that are not zip, gzip or
zlib at all, and the streams PZA does not rebuild. A file the model does
not make smaller (tiny zips, encrypted ones, already-compressed data) is
stored as it is, 30 bytes larger: 16 of the 75 test files were.

`pza info FILE` says which container it is, its entries by method, and
what `pza a` does with it.

## Not yet

- **Archives and documents inside**: a zip or a PDF inside a zip is coded
  as the bytes its stream holds, its own deflate streams unopened. This is
  where precomp, which opens nested content, is smaller ([[Benchmarks]]).
  In 0.2.1 the same goes for a JPEG or a PNG (above).
- **A zlib stream anywhere but the start** of a file (inside a PDF, a PNG,
  an executable): PDA and PPA take those formats.
- bzip2, LZMA/xz and LZ4 streams.

## Every case is checked

Each stream is rebuilt from its recipe before it is taken, `pza a` decodes
its own output before writing, and `pza x` checks the size and the BLAKE3
hash. CI runs the samples (made from scratch by `scripts/mksamples.py`)
and vendor/ppa's 98 golden streams on five platforms.
