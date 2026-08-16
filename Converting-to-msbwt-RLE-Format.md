# Converting to msbwt's RLE format

The RLE (run-length-encoded) format is msbwt's compressed MSBWT
representation.  It stores each BWT column symbol as a **3-bit letter**
followed by a **5-bit run-length digit** (base 32), least-significant
digit first — the historical layout is preserved byte-for-byte in this
fork.

## Converting an external BWT text file

If you generated a raw BWT outside msbwt (one symbol per line), `convert`
wraps it into an RLE msbwt directory:

```bash
msbwt convert -i raw_bwt.txt OUT
```

This produces a directory with a `comp_msbwt.npy` primary that can be
queried like any other msbwt directory.

> Historical quirks preserved byte-for-byte: `convert` silently drops
> everything after the first newline (exit 0), and an invalid symbol
> before the first newline surfaces as a masked
> `TypeError: cannot concatenate 'str' and 'int' objects` (exit 1).
> These are documented in the legacy bug tracker in the main repository.

## Compressing an existing byte MSBWT

```bash
msbwt compress -p 1 OUT OUT.rle
```

The compressed directory contains `comp_msbwt.npy` (plus compressed
reader indexes `comp_fmIndex.npy`, `comp_refIndex.npy`) and is queried
identically:

```bash
msbwt query OUT.rle ACGTN
```

## Decompressing back to byte format

```bash
msbwt decompress -p 1 OUT.rle OUT.byte
```

The decompressed `msbwt.npy` payload is byte-equal to the authoritative
byte BWT.  (The historical decompressor crashed on every input due to a
documented float64 index bug; the modernized implementation fixes that
defect — see the legacy bug tracker and `COMPATIBILITY.md` in the main
repository.)

## Notes

- The committed golden RLE artifacts contain only single-digit runs; the
  multi-digit RLE path is covered by the audit corpus and regression
  tests.
- RLE directories are auto-detected by the readers; no special flag is
  needed for queries.
- This format is unchanged from the original package — the enhanced
  feature layers never rewrite it.
