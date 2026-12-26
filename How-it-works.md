# How it works

A deflate stream is already compressed, with a fast and old method. A
stronger compressor gets little from it: deflate's output looks random. PZA
undoes deflate, codes what the stream holds with a much stronger model, and
writes the very same deflate bits again when extracting.

1. **Find the streams.** `pzacodec` reads the container only to find where
   streams start: each gzip member, each zip entry of method 8 (local
   headers, data descriptors, zip64 sizes), a zlib stream at the start of
   the file. Everything else (headers, CRCs, directories, stored entries,
   anything not understood) is kept as raw bytes.
2. **Find a recipe, and prove it.** For each stream, `pzadefl` inflates it
   and asks vendor/ppa's engine (PPA's own preflate) for a *recipe*: what
   it takes, beside the inflated bytes, to write that stream again bit for
   bit. Kind 0 is zlib's parameters (level, strategy, window, memLevel: a
   few bytes); others name another encoder (miniz, libdeflate, zlib-ng, zopfli),
   zlib's flushes along the stream, or a predictor and its corrections for
   any other encoder. The recipe is used at once: a stream becomes a
   segment only if rebuilding it gives the original bits. A container read
   wrong costs ratio, never bytes.
   In the next release, the JPEG and PNG images among those bytes are then
   taken out, each through its own codec (PJA's or PPA's), when it comes
   back exactly and smaller ([[What PZA handles|What-PZA-handles]]).
3. **Model and code.** The raw bytes and the streams' contents go, one
   after the other, through `pzazpaq`: libzpaq's context-mixing model
   (zpaq-std's `-m5`, or `-m4` with `--fast`), ported to FreePascal and
   checked against libzpaq block by block. Data above 16 MiB are cut into
   blocks coded on several threads; the cut depends on the size alone.
4. **Verify.** `pza a` decodes its own result and compares it with the
   input before writing anything.
5. **Wrap.** The `.pza` header adds the original's size and its BLAKE3-128,
   so `pza x` refuses damage and size bombs before writing. A file PZA
   cannot shrink is stored as it is.

The model's speed comes from writing it out: for each model PZA uses,
`tools/gen_zpaqspec.py` writes its predictor without loops over components
and its context program (ZPAQL's HCOMP) as Pascal, the way libzpaq's JIT
writes x86 code, but portable and at compile time. An unknown model falls
back to the generic code.

The `.pza` layout is described at the top of `pas/pzaformat.pas` and
`pas/pzacodec.pas`; the recipes in vendor/ppa's `PREFLATE.md`.
