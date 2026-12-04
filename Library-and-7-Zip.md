# Library and 7-Zip

**Not written yet.** libpza, PZA as a C library that is also a 7-Zip
codec in the same file, comes after the command and the zpaq-std plugin,
as in the rest of the family.

What it will be:

- `libpza`: `pza.dll` / `pza.so`, put in 7-Zip's (or
  [7-Zip-zstd](https://github.com/mcmilk/7-Zip-zstd)'s) `Codecs` folder.
- A filter that goes first in the chain: `7z a -m0=PZA -m1=LZMA2 out.7z
  files/` (in 7-Zip's window, **Parameters** `0=PZA 1=LZMA2`). It would
  replace each deflate stream PZA rebuilds by the bytes it holds and its
  recipe, and pass every other byte on, so that LZMA2 (or zstd) sees the
  data instead of deflate's output.
- Method IDs: experimental `03 7F 80` to `03 7F 8F` (the family gives PZA
  the `03 7F 8x` ten) until the family asks 7-Zip for IDs of its own, all
  together, once every format is frozen.

Until then, PZA inside archives is [[the zpaq-std plugin|The-zpaq-std-plugin]].
