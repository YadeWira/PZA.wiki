# FAQ

**Is it really lossless?**
Yes, to the byte. `pza x` gives back the very file you compressed: the
zip's headers, timestamps, comments and padding, and every deflate stream
bit for bit. `pza a` checks it before writing, and `pza x` checks the size
and a BLAKE3 hash before writing.

**Isn't a zip already compressed?**
With deflate, a fast method from 1993. PZA undoes it, codes the contents
with a context-mixing model (libzpaq's `-m5`), and writes the same deflate
bits again when extracting: on the test sets, 56 zip files came out at
38% of their size and a `.tar.gz` of C sources at 51% ([[Benchmarks]]).

**Can I open a `.pza` made on another computer?**
Yes. The `.pza` is the same bytes on Linux and Windows, 32 or 64 bits, with
any number of threads; CI compares them on five platforms (macOS: in
theory, not tested).

**What if a file has no deflate stream, or one PZA cannot rebuild?**
It still goes through: every byte PZA does not take as a stream goes
through the same model, and a stream it cannot rebuild exactly is kept as
it is. A file that would not get smaller is stored as it is: a `.pza` is
never more than 30 bytes larger than its original.

**Encrypted zips?**
Their entries go through as they are (they are not deflate to PZA), with
everything else around them.

**What happens with a damaged `.pza`?**
`pza x` refuses it and writes nothing. With `--keep-corrupt` it keeps what
it decoded as `NAME.corrupt`.

**`--fast`, `--best`?**
`--fast` uses zpaq `-m4`'s model: about 3 times as fast, a few percent
larger. `--best` codes data above 16 MiB in 64 MiB blocks instead of
16 MiB: about 3% smaller, on fewer threads. `pza x` reads all of them.

**How many threads does it use?**
All processors, up to 8, unless you pass `-th N`. Several files run at
once; a file above 16 MiB is also split into blocks coded at the same
time. The `.pza` is the same with any number.

**Why is it slow?**
The model is a context-mixing one, the same as zpaq `-m5`: about as fast
to extract as to compress, and much slower than LZMA or zstd. `--fast` is
the quicker choice; [[Benchmarks]] has the times.

**Does it read packZIP's files?**
No. PZA is packZIP's successor, with a codec and format of its own.

**Does it take a zip inside a zip, or a PNG inside a zip?**
Images, from the next release on: a JPEG or a PNG inside goes through PJA's
or PPA's codec ([[What PZA handles|What-PZA-handles]]). 0.2.1 codes them as
the bytes their stream holds. An archive inside an archive is not opened
yet: it is coded that way too.

**Will 0.2.1 open what the next release writes?**
Only the files with no image taken. The others it refuses, saying they are
a later PZA's; nothing is written. The next release opens every earlier
`.pza`.

**Something went wrong. How do I report it?**
`pza report FILE -o report.txt` writes a report without file contents
and prints a link that opens the issue filled in
([[Reporting bugs|Reporting-bugs]]).

**Does it encrypt?**
No. Use a tool made for that.

**macOS says the program cannot be opened.**
macOS support is theoretical, not tested. The binaries are not signed: run `xattr -d com.apple.quarantine pza` once
([[Installing]]).
