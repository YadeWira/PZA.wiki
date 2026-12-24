# PZA

**PZA** (**packZIP Algorithm**) recompresses **deflate** streams without
loss: the compression inside **zip** archives (and jar, apk, cbz, docx,
odt, epub, kra...), **gzip** files and bare **zlib** streams. On 75 test files it gives 38% of the zip family's size, 27% of the gzip set's and 51% of a C sources `.tar.gz`, and
`pza x` gives back the original **byte for byte**. It is written in
FreePascal, with a small C part and no libraries, and runs on Linux and
Windows (macOS: in theory, not tested). PZA is the successor of packZIP: a new codec and format of
its own, not compatible with packZIP's `.pz` files.

```sh
pza a site.zip           # -> site.zip.pza
pza x site.zip.pza       # -> site.zip, the same file byte for byte
```

Nothing is written under an output's name unless it verified: `a`
decompresses its own result and compares it with the input first, and `x`
checks the size and the BLAKE3 hash the `.pza` carries.

## The family

PZA belongs to a family of recompressors that share that rule.

| Sibling | Formats | Successor of |
|---|---|---|
| [PJA](https://github.com/YadeWira/PJA) | JPEG, JPEG-LS and JPEG 2000 | [packJPG](https://github.com/YadeWira/packJPG) |
| [PMPA](https://github.com/YadeWira/PMPA) | MPEG audio (MP1, MP2, MP3) | [packMP3](https://github.com/YadeWira/packMP3), [packMP2](https://github.com/YadeWira/packMP2) |
| [PRA](https://github.com/YadeWira/PRA) | raster images (PNM, BMP, TIFF, PSD, HDR, ...) | [packPNM](https://github.com/packjpg/packPNM) |
| [PPA](https://github.com/YadeWira/PPA) | the PNG family (PNG, APNG, MNG, JNG) | [packPNG](https://github.com/YadeWira/packPNG) |
| [PAIA](https://github.com/YadeWira/PAIA) | animated images (GIF, WebP, FLI/FLC, ANI, ...) | (new) |
| [POA](https://github.com/YadeWira/POA) | Ogg (Vorbis, Opus, FLAC, Speex, Theora) | (new) |
| [PDA](https://github.com/YadeWira/PDA) | documents (PDF, Office, OpenDocument, EPUB, CHM, ...) | (new) |
| **PZA** | deflate streams: zip, gzip, zlib | packZIP |
| [PEA](https://github.com/YadeWira/PEA) | executables (PE, ELF, Mach-O), UPX-packed or not | (new) |

| Cousin | What it does | Why a cousin |
|---|---|---|
| [PLZO](https://github.com/YadeWira/plzo) | LZO: a compressor (LZO1X) and a recompressor of LZO streams (lzop, kernels and initramfs, squashfs, ...) | a clean-room LZO, byte for byte with LZO 2.10; not a pack* successor |

## Pages

- [[Installing]]: the release binaries, or from source
- [[Using pza|Using-pza]]: commands, switches, levels, threads
- [[What PZA handles|What-PZA-handles]]: which containers and which encoders' streams, and what goes as bytes
- [[Benchmarks]]: size and speed against precomp, packZIP, general-purpose compressors and archivers
- [[Safety and robustness|Safety-and-robustness]]: damage, full disks, links and kills, measured against the others
- [[Reporting bugs|Reporting-bugs]]: `pza report`, and what it does and does not contain
- [[The zpaq-std plugin|The-zpaq-std-plugin]]: PZA inside zpaq archives
- [[Library and 7-Zip|Library-and-7-Zip]]: libpza and the 7-Zip codec (planned)
- [[Platforms]]: what is built and tested where
- [[Building]]: from source, and running the tests
- [[Source layout|Source-layout]] and [[FreePascal pitfalls|FreePascal-pitfalls]]: for contributors
- [[How it works|How-it-works]]: a short tour
- [[Releases]]: what each version changed
- [[FAQ]]

The repository's own documents go deeper:
[CLI.md](https://github.com/YadeWira/PZA/blob/main/doc/CLI.md) (the
command), the `.pza` layout at the top of
[pzaformat.pas](https://github.com/YadeWira/PZA/blob/main/pas/pzaformat.pas)
and [pzacodec.pas](https://github.com/YadeWira/PZA/blob/main/pas/pzacodec.pas),
and the deflate recipes in
[vendor/ppa/PREFLATE.md](https://github.com/YadeWira/PZA/blob/main/vendor/ppa/PREFLATE.md).

The format is not frozen yet: it may change until a 0.9.x freezes it, and what
a release wrote keeps opening in every later one
([doc/STABILITY.md](https://github.com/YadeWira/PZA/blob/main/doc/STABILITY.md)).
