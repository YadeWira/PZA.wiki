# Building

It needs FreePascal 3.2, a C compiler (gcc or clang) and Python 3 for the
generators' checks.

```sh
git clone https://github.com/YadeWira/PZA.git && cd PZA
./build.sh                  # -> build/pza (release) and build/tests/* (checked)
sh .github/test.sh          # what CI runs: every test below
```

`build.sh` builds the C part first (`pas/build_c.sh`: vendor/ppa's deflate
engine and `pas/pzazpaqc.c`, the model's mixer loops), checks with `nm`
that the objects call no library (the next release adds
`pas/build_imgc.sh`, the C part of the image codecs), then the command with `-O3 -dPPA_FAST`, and the tests with `-O1` and every check on. It takes the
commit from git for `pza --version` (or `PZA_COMMIT`).

Every unit demands range and overflow checks (`{$R+}`, `{$Q+}`); a unit
compiled without them stops the build. Two places turn them off, on
purpose and in every build: the model (`pzazpaq`), whose arithmetic wraps
at 32 bits by the ZPAQ specification and whose every table index is masked
or bounded by the model's header, checked when it is read; and BLAKE3's
rounds. `-dPPA_FAST` turns them off in vendor/ppa's inner loops (and, in the next release, `-dPJA_FAST` in
vendor/pja's); its
golden vectors hold both builds to the same bytes.

The C part is small and never dominates: vendor/ppa's zlib, miniz,
libdeflate, zlib-ng and zopfli choices (the encoders a recipe may name),
and the model's mixer, written in C only so that the compiler vectorizes it (the
same results as the Pascal it replaces, bit for bit). It calls no library,
so a cross compiler works the same: `CC=x86_64-w64-mingw32-gcc`,
`CC=i686-w64-mingw32-gcc`, `CC="gcc -m32"`, `CC="clang -m32"`.

## 32-bit and Windows

- **Linux x86:** `FPC="fpc -Pi386" CC="gcc -m32" ./build.sh build32`.
  `scripts/fpc-i386.sh DIR` installs a 32-bit FreePascal from Debian's
  packages when the system has none (CI uses it).
- **Windows:** CI builds natively with FreePascal's win32/win64 compilers
  and MSYS2's MinGW-w64 gcc (`.github/workflows/ci.yml`); FPC is given
  paths relative to the repository, since Git Bash's `/d/...` paths reach
  it mangled.

## The zpaq-std plugin

`pas/plugin/build.sh DIR` builds `pza.so` (on Windows, or with `FPC` and
`CC` set to cross compilers, `pza.dll` or `pza32.dll`). Its ZPAQL decoder is generated:
`tools/gen_pzadec.py` compiles `pas/plugin/zpaql/pzadec.zl` and
vendor/ppa's `deflate.zl` with PJA's pinned compiler (vendor/pja) into
`pas/plugin/pza1zpaql.inc`; `--check` fails when the file is not what its
sources give.

## Generated files

| file | written by | from |
|---|---|---|
| `pas/pzazpaqtab.inc` | `tools/gen_zpaqtab.py` | libzpaq's constant tables |
| `pas/pzazpaqcfg.inc` | `tools/gen_zpaqcfg.py` | the compiled ZPAQL headers of zpaq-std's `-m4` and `-m5` |
| `pas/pzazpaqspec.inc` | `tools/gen_zpaqspec.py` | those headers: each model's predictor and context program written out in Pascal |
| `pas/pzaselftest.inc` | `tools/gen_selftest.py` | `tests/samples` |
| `pas/plugin/pza1zpaql.inc` | `tools/gen_pzadec.py` | the ZPAQL sources |
| `tests/samples` | `scripts/mksamples.py` | nothing: made from scratch with Python's zlib |

CI runs each generator's `--check` where it has one.

## Tests

`.github/test.sh` runs, on every platform:

- `test_blake3`: BLAKE3 against the official vectors.
- `test_zpaq golden`: the model's blocks against 24 blocks libzpaq wrote
  (`tests/zpaq/golden.txt`), with the written-out predictors and with the
  generic one.
- `pas/tests/cli.sh`: the command line (34 checks: exit codes, names,
  refusals, `--json`, `t`, `list`, `info`, `--fast`, `--best`, `-n`,
  `--clean-temps`, `report`, `selftest`).
- `pza selftest`, and every sample through `pza a` and `pza x`.
- `test_format`: the container and its checks: edge cases, a file in
  several zpaq blocks (the same payload on 1 and 3 threads, decoded on 1
  to 4), and damage of every kind refused.
- `test_pza1` and `tools/pza1_vm.py`: the zpaq-std codec's stream, and its
  PCOMP run in PJA's ZPAQL virtual machine.
- vendor/ppa's recipe golden vectors.
- the SHA-256 of every `.pza`, compared across the five platforms CI runs on.

[[FreePascal pitfalls|FreePascal-pitfalls]] lists the traps found along the way.
