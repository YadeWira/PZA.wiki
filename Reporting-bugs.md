# Reporting bugs

PZA checks everything it writes, so a bug usually shows as a refusal, a
file stored when it should have shrunk, a `.pza` that does not extract, or
a run that ends with **"This is a bug in PZA"**. Any of those is worth an
issue. This page says how to make one that can be acted on, and what it
does and does not send.

## The short way

```sh
pza report site.zip -o report.txt
```

That writes a plain-text report and prints a link. Open the link: it is a
[new issue](https://github.com/YadeWira/PZA/issues/new?template=bug_report.yml)
with the report already pasted in. Add the command you ran, what it printed
and what you expected, and submit. A report too long for a link keeps its
start and its end, with a line in place of the rest (`pza report` says so
before the link): paste the whole `report.txt` into the issue as well.

No file to blame? `pza report` alone gives the part about PZA and the
machine.

## What a report contains

- **PZA**: version, the commit it was built from, the build date, the
  FreePascal version, the target, the `.pza` format.
- **The machine**: the system and its version, the processor's name, how
  many processors, how many threads.
- **The command line**, with every path cut to the file's name.
- **The file**: its size and BLAKE3-128 hash, and what `pza a` does with
  it (`takes it: 13941 B -> 5754 B (41.27%), 4 streams`, or stored); for a
  `.pza`, its header and whether it extracts and verifies.

## What it does not contain

- **No contents**: not a byte of the file or of what its streams hold.
- **No entry names**: the names of the files inside a zip or a tar never
  appear.
- **No folders**: your user name or directory layout never appears.

Read the report before sending it: it is plain text.

## Sharing the file

Most bugs need the file itself, but only you decide that:

```sh
pza report --with-file site.zip -o report.txt
```

puts a copy of the file beside the report as `pza-report-site.zip`, ready
to drag into the issue. GitHub takes `.zip` and `.gz` files as they are;
zip a `.pza` or any other kind first. If the file is private, say so in
the issue: a maintainer may ask for a file that shows the same problem.

## Before reporting

- `pza selftest` compresses and extracts the samples built into the
  binary. If it fails, that alone is the bug: report it with `pza report`.
- `pza info site.zip` shows what the report will say about the file.
- `pza t *.pza` checks `.pza` files without writing anything.

## Exit codes

| code | meaning |
|---|---|
| 0 | everything went through |
| 1 | a file failed (damaged, unreadable, unwritable, not a `.pza`) |
| 2 | the command line was wrong |
| 3 | **a bug in PZA**: please report it |

## Speed problems

`pza bench site.zip` times compressing (with and without the
verification) and extracting, and prints the machine's details: paste it
into the issue. `--stats` on `a`, `x` or `t` gives where the time went for
a real run.
