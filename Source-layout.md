# Source layout

| file or folder | what it does |
|---|---|
| `pas/pza.pas` | the command: arguments, the commands, threads, exit codes |
| `pas/pzapack.pas` | a whole file to a `.pza` and back, with the checks around it (verify before writing, size and hash after decoding) |
| `pas/pzaformat.pas` | the `.pza` header: magic, format, flags, size, BLAKE3-128; coded or stored |
| `pas/pzacodec.pas` | a file to its segments (raw bytes and deflate streams) and the payload, and back; zpaq blocks on several threads |
| `pas/pzadefl.pas` | one deflate stream to the bytes it holds and its recipe, and back, over vendor/ppa's engine |
| `pas/pzaimage.pas` | (next release) the JPEG and PNG images among the data: found, coded with PJA's and PPA's codecs, and back; its C part is built by `pas/build_imgc.sh` |
| `pas/pzazpaq.pas` | libzpaq's context-mixing model and coder, ported: the same blocks byte for byte |
| `pas/pzazpaqc.c` | the model's mixer loops in C, for the compiler's vectorizer |
| `pas/pzazpaqcfg.inc`, `pzazpaqspec.inc`, `pzazpaqtab.inc` | generated: the models' headers, each model's predictor written out, libzpaq's tables |
| `pas/pzapar.pas` | `ParallelFor`: work items on several threads, outputs independent of them |
| `pas/pzathread.pas` | threads joined through an event (FPC's `WaitFor` naps 100 ms) |
| `pas/pzafs.pas` | durable writes: temporary, fsync, rename without overwriting, directory fsync; signals; `--clean-temps` |
| `pas/pzablake3.pas` | BLAKE3 |
| `pas/pzainfo.pas`, `pzainfopza.pas` | `pza info`, and the `.pza` header's description |
| `pas/pzareport.pas`, `pzasysinfo.pas` | `pza report`, `--version` and the machine's details |
| `pas/pzabench.pas`, `pzastage.pas` | `pza bench`, `--stats`: where the time goes |
| `pas/pzaselftest.pas`, `pzaselftest.inc` | `pza selftest` and its samples |
| `pas/pzacpu.pas`, `pzalimits.pas`, `pzaheap.pas` | processors, limits, the libraries' heap on Windows |
| `pas/pzapza1.pas`, `pas/plugin/` | zpaq-std's codec `pza1`: its stream, the plugin, its ZPAQL decoder |
| `pas/tests/` | unit tests and the command line's checks |
| `tools/` | the generators (`gen_*.py`) and `pza1_vm.py` |
| `scripts/` | `mksamples.py` (the samples), `fpc-i386.sh` (a 32-bit FPC for CI) |
| `tests/samples`, `tests/zpaq` | the samples (made from scratch), libzpaq's golden blocks |
| `vendor/ppa` | PPA 0.9.3's deflate engine, and in the next release its PNG codec, copied as they are (`VENDOR.md`) |
| `vendor/pja` | PJA's ZPAQL compiler, pinned, and in the next release PJA 0.9.23's JPEG codec |
| `.github/` | CI on five platforms (`test.sh`; macOS by hand), the issue form |
| `doc/` | `CLI.md`, the command's manual |
