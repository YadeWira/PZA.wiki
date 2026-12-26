# Library and 7-Zip

libpza (since 0.2.0) is one file, `pza.dll` or `pza.so`, that is a C
library and a codec plugin for 7-Zip and
[7-Zip-zstd](https://github.com/mcmilk/7-Zip-zstd). It is in the
[release](https://github.com/YadeWira/PZA/releases/latest)'s
`pza-VERSION-lib-PLATFORM` archives, for the same five platforms as the
command.

## In 7-Zip

Put the file in the `Codecs` folder next to `7z.exe` (on Linux, next to `7z`
and `7z.so`; 7-Zip 23 or later, not p7zip). It must be of 7-Zip's word
size. `7z i` then lists `37F80 PZA1`.

```sh
7z a -mf=off -m0=PZA1 -m1=LZMA2 site.7z site/       # 7-Zip-zstd: -m1=zstd
7z x site.7z
```

`PZA1` goes first in the chain: it replaces the deflate streams of the zip
and gzip files by the bytes they hold and a short recipe, passes every
other byte on, and LZMA2 (or zstd) compresses the data instead of deflate's
output. **Extracting needs the plugin too.** Without `-mf=off` 7-Zip may put
its own filter for executables before it.

| set | 7-Zip alone | 7-Zip + PZA1 |
|---|---|---|
| 60 zip-based files, 17.5 MB | 13,607,466 (2 s) | **12,323,776** (31 s; extracting 1 s) |
| 11 gzip files, 1.7 MB | 1,672,236 (0.2 s) | **1,484,617** (12 s; extracting 0.2 s) |

(7-Zip 25.01, `-mx=9 -mmt=8`, Linux, every file extracted and compared; the
machine was busy, so the times are rough.) It does not open bare zlib
streams (PNG, PDF) or streams of more than 256 MiB.

## As a C library

`pza.h`: `pza_compress` and `pza_decompress` turn a file in memory into a
`.pza` and back (in the next release with the images inside too, as the
command does); `pza_filter_encode` and `pza_filter_decode` are the filter
over a stream given by callbacks. The interface has the shape of the rest
of the family's. The functions, the errors, the filter's format and its
limits are in
[doc/LIBRARY.md](https://github.com/YadeWira/PZA/blob/main/doc/LIBRARY.md).

The method's ID, `03 7F 80`, is an experimental one, until the family asks
7-Zip for IDs of its own.
