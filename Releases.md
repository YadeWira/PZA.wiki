# Releases

The formats may change until a 0.9.x freezes them; what a release wrote
keeps opening in every later one ([doc/STABILITY.md](https://github.com/YadeWira/PZA/blob/main/doc/STABILITY.md)).

| version | date | what changed |
|---|---|---|
| next | not released | the JPEG and PNG images inside a file go through PJA's and PPA's codecs: 11.2% smaller than 0.2.1 on 83 zip-based files, half of them with images. A `.pza` with an image taken is codec version 2, which 0.2.1 and earlier refuse; without one, the same `.pza` as 0.2.1's. The formats of `pza1` and the 7-Zip method do not change |
| [0.2.1](https://github.com/YadeWira/PZA/releases/tag/v0.2.1) | 2026-12-26 | the `pza` command and libpza no longer take all the memory on files made for it (a small zip that holds gigabytes, streams of millions of empty blocks), and refuse at once a `.pza` with a zpaq model PZA does not write (one made by hand could never end, or ask for 4 GiB); formats unchanged, and ordinary files give the same `.pza` as 0.2.0 |
| [0.2.0](https://github.com/YadeWira/PZA/releases/tag/v0.2.0) | 2026-12-26 | libpza: a C library that is also a plugin for 7-Zip and 7-Zip-zstd (method `PZA1`); pza1's plugin holds at most 256 MiB of what a file holds (0.1.0's could take gigabytes of memory on a small file made of zeros), gives zpaq-std each file's weight and the codecs for what it does not take, and has a source tarball zpaq-std can vendor; formats unchanged |
| [0.1.0](https://github.com/YadeWira/PZA/releases/tag/v0.1.0) | 2026-12-24 | the first release: gzip, zip and zlib streams kept as recipes and their bytes (zlib, miniz, libdeflate, zlib-ng and zopfli recognized, any other encoder through a predictor); the model, libzpaq's `-m5` ported (`--fast`: `-m4`, `--best`: 64 MiB blocks); large files in 16 MiB blocks on several threads; zpaq-std's codec `pza1`; `.pza` format 1, codec version 1 |
