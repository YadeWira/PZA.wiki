# FreePascal pitfalls

Traps met while writing PZA, each with how it showed and the fix. The
family shares many of them (PJA's page has the full list); these are the
ones PZA hit or guards against.

- **LongWord sums are evaluated in 64 bits.** ZPAQ's arithmetic wraps at
  32 bits, so with `{$R+}` every wrap raised a range error. `pzazpaq` turns
  the checks off in that unit only, masks every table index by hand, and
  checks the model's header when it reads it.
- **A negative literal is a signed constant.** Generated code that assigned
  `not 255` or a large immediate to a `LongWord` broke under `{$R+}`;
  `tools/gen_zpaqspec.py` writes every immediate as `LongWord(n)`.
- **`goto` needs `{$goto on}`**, also in an include file: the written-out
  ZPAQL programs (`pzazpaqspec.inc`) jump, so the generator puts the switch
  at its top.
- **`AcquireExceptionObject` returns a `Pointer`.** Keeping a worker
  thread's exception to raise it again on the caller needs
  `TObject(AcquireExceptionObject)` (`pzapar`).
- **`TThread.WaitFor` naps 100 ms at a time on Unix** when called from the
  main thread: `pzathread` joins threads through an event.
- **`System.ProcessorCount` is 1 on Unix** in FPC 3.2.2: `pzacpu` counts
  the processors itself.
- **With `{$Q+}`, `for i := 0 to n - 1` with unsigned `n = 0` overflows.**
  Lengths and indices are `SizeInt`, and loops over arrays use `High()`.
- **`{$R+}` does not check pointer accesses**: validation works on arrays
  only, so PZA indexes arrays, not `PByte`s.
- **Git Bash's absolute paths reach FPC mangled on Windows** (`/d/a/...`):
  `build.sh` gives FPC paths relative to the repository.
- **Not FreePascal, but linked with it: no 64-bit division in the C on
  32-bit x86.** `clang -m32` calls libgcc's `__divdi3`, which FPC does not
  link; `build.sh` fails when `nm -u` finds a symbol the objects do not
  define.
- **The signal handler's type is `SigActionHandler`**; `SigActionHandler_t`
  exists on Linux only.
