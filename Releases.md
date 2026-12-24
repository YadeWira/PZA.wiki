# Releases

The formats may change until a 0.9.x freezes them; what a release wrote
keeps opening in every later one ([doc/STABILITY.md](https://github.com/YadeWira/PZA/blob/main/doc/STABILITY.md)).

| version | date | what changed |
|---|---|---|
| [0.1.0](https://github.com/YadeWira/PZA/releases/tag/v0.1.0) | 2026-12-24 | the first release: gzip, zip and zlib streams kept as recipes and their bytes (zlib, miniz, libdeflate, zlib-ng and zopfli recognized, any other encoder through a predictor); the model, libzpaq's `-m5` ported (`--fast`: `-m4`, `--best`: 64 MiB blocks); large files in 16 MiB blocks on several threads; zpaq-std's codec `pza1`; `.pza` format 1, codec version 1 |
