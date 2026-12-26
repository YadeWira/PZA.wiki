# Safety and robustness

PZA's first rule is that the original comes back byte for byte, or nothing
is written. Measured on 2026-12-04 against the other recompressors of
deflate, precomp 0.4.8 and packZIP 0.1.0, on the same files and the same
damage:

| | PZA | precomp | packZIP |
|---|---|---|---|
| 2,000 single-bit flips in the compressed file (10 samples): a wrong file given back without an error | **0** | 78 | **0** |
| the same flips: no answer within 10 s | **0** | 975 | **0** |
| disk full: a truncated file under the output's name | **no** | **no** | yes |
| writes through a symbolic link at the output's name | **no** | **no** (refuses) | yes |
| killed while writing: a partial file under the output's name | **no** | yes (one that does not restore) | not seen |

## How it was measured

- **Bit flips**: 10 small samples (7 zip and jar, 3 gzip, 1 to 41 KB),
  each compressed once by each tool, then 200 times one random bit of the
  compressed file flipped (a fixed seed) and the file
  restored. "Without an error": the tool exited 0 and gave a file that is
  not the original. precomp was given 10 s a restore (each runs in well
  under a second on an intact file): 975 of its 2,000 restores did not end
  in that time, and 78 ended with exit 0 and a wrong file. PZA refused
  1,985 of its damaged files and gave the original back for 15 (a flip in
  bits nothing reads); packZIP refused 1,997 and gave the original for 3.
- **Disk full**: a write limit of 64 KiB (`ulimit -f 64`, SIGXFSZ ignored,
  so writes fail with EFBIG) on a 764 KB gzip.
- **Symbolic link**: the output's name a link to another file. PZA
  refuses an existing output without `-f`; with `-f` it replaces the link
  itself, never the file it points to. precomp refuses an existing output;
  packZIP writes through the link into the other file.
- **Killed**: `kill -9` as soon as something appeared under the output's
  name. precomp's was 1.1 MB of a 6 MB output and does not restore.
  packZIP's appeared complete (it writes its output at once), so a kill
  between its first and last write was not caught. PZA writes to
  `.pza-tmp-PID-N` and renames it only once complete.

## By design

- **A stored size and BLAKE3-128**, checked by `pza x` and `pza t` before
  anything is written; a declared size above `--max-output` (256 MB by
  default) is refused before decoding.
- **Memory bounded** (since 0.2.1): `pza a` opens at most 256 MiB plus 16
  times the file's size of what its streams hold, 2 GiB at most; the rest
  stays as it is. `pza x` and `pza t` refuse a `.pza` that holds more, and
  one whose zpaq model PZA does not write. The next release, which opens
  the images inside, limits their pixels in the same way, checked before
  any is decoded
  ([doc/CLI.md](https://github.com/YadeWira/PZA/blob/main/doc/CLI.md)).
- **Verify before writing**: `pza a` decodes its own result and compares
  it with the input (`--no-verify` skips it).
- **Each stream rebuilt before it is taken**: a recipe that does not give
  the same bits leaves the stream as its bytes.
- **Durable writes**: a temporary in the same directory, flushed to the
  disk, renamed without overwriting, then the directory flushed; deleted on
  Ctrl-C, SIGTERM or SIGHUP; `--clean-temps` deletes those a `kill -9` or a
  power cut left.
- **Every format error is a clean refusal**, never a crash: the unit tests
  cut and flip `.pza` payloads at every kind of place, and 1,241 truncated
  and damaged containers went through `pza info` without a bug exit.
- **The same bytes everywhere**: CI compares every sample's `.pza` across
  five platforms.

## What it does not do

- **Repair**: a damaged `.pza` is refused, not mended. Keep backups, or use
  an archiver with recovery records. `--keep-corrupt` keeps what decoded.
- **Authenticate**: the hash catches accidents, not tampering.
- **Encrypt**.
