# Constructing the MSBWT

> This page documents the classic construction workflow, which is
> shared by both distribution lines.  On the current Python 3 line
> (`msbwt-modern3`), FASTA input is available through the Python API
> (`MUSCython.MultiStringBWTCython.createMSBWTFromFasta` for uniform
> reads, `MUSCython.MultimergeCython.createMSBWTFromFasta` for
> non-uniform reads), and **BAM is explicitly unsupported** (the
> pysam-based entry points reject with an explanatory error).  The BAM
> mention below applies to the frozen Python-2.7 line on Linux only.

The `msbwt` command line builds MSBWTs from FASTQ (or FASTA/BAM through
the Python API).  There are two construction routes, both preserved from
the original package:

- **`pp` + `cfpp`** — preprocess FASTQ files into per-file sequence/offset
  files, then create the MSBWT from the preprocessed files.  The two-step
  route supports the largest inputs and parallel (`-p N`) creation.
- **`cffq`** — create the MSBWT directly from FASTQ files in one step.

Both routes support uniform-length reads (`-u`) and nonuniform reads
(no flag), and plain or gzip-compressed FASTQ.

FASTQ is read as 4-line records.  If a file ends partway through a record
(its line count is not a multiple of 4), construction stops with
`Truncated FASTQ input '<file>' ...` and a nonzero exit code instead of
building from the incomplete data.  Discard the output directory and fix or
re-transfer the input.

Reads must use uppercase `A`, `C`, `G`, `N`, `T`.  Since pymsbwt 0.5.0,
any other symbol (lowercase soft-masking such as `acgt`, IUPAC codes such
as `R` or `Y`) stops construction with a `ValueError` naming the read,
position and symbol.  Uppercase soft-masked input and map IUPAC codes to
`N` before building.  Earlier releases did not check, and such input could
hang `msbwt cffq` or corrupt memory.

## Two-step construction

```bash
# 1. preprocess (writes per-file sequence and offset files)
msbwt pp -u OUT uniform-a.fastq uniform-b.fastq

# 2. create the MSBWT from the preprocessed files
msbwt cfpp -p 1 -u OUT
```

## One-step construction

```bash
msbwt cffq -p 1 -u OUT uniform-a.fastq uniform-b.fastq
```

## What is produced

A construction directory contains the primary BWT column and the
auxiliary reader files:

```text
OUT/
  msbwt.npy          the BWT column (|u1)
  about.npy          per-sequence metadata
  offsets.npy        read offsets
  fmIndex.npy        FM index (derived, reconstructible)
```

For the canonical synthetic fixture in this repository
(`compat/fixtures/synthetic/uniform-a.fastq` + `uniform-b.fastq`), the
resulting primary is:

```text
msbwt.npy
dtype:  |u1
shape:  (48,)
SHA256: dd91d69ee2785c88652790c8c2b892a173e4e1f57b703bfc00f1a2938dc1a15f
```

This hash is part of the committed golden contract; the modernized
implementation reproduces it byte-for-byte.

## Merging existing MSBWTs

```bash
msbwt merge -p 1 OUT.merged A_DIR B_DIR
```

`merge` can take many input directories.  The merged output has the same
format as a constructed MSBWT, so it can be queried, compressed, or
merged further.  (The enhanced track adds provenance to merges so the
sources remain identifiable — see
[Provenance and Source Metadata](Provenance-and-Source-Metadata).)

## Compressing and decompressing

```bash
# compress a byte MSBWT to the RLE format
msbwt compress -p 1 OUT OUT.rle

# decompress back to the byte format
msbwt decompress -p 1 OUT.rle OUT.byte
```

Compressed directories contain `comp_msbwt.npy` and can be queried
directly; the readers auto-detect the compressed format (see
[Converting to msbwt's RLE format](Converting-to-msbwt-RLE-Format)).

## Converting an external BWT text file

If you have a raw text BWT (one symbol per line) generated outside
msbwt, `convert` produces an RLE MSBWT directory:

```bash
msbwt convert -i raw_bwt.txt OUT
```

## Notes on the legacy quirks

Two historical `convert` behaviors are preserved byte-for-byte (they are
documented in the legacy bug tracker in the main repository):

- `convert` silently drops everything after the first newline of the
  input (exit 0);
- `convert` reports an invalid symbol before the first newline as a
  masked `TypeError` (exit 1).  The message text depends on the Python
  version: `cannot concatenate 'str' and 'int' objects` on Python 2,
  `can only concatenate str (not "int") to str` on Python 3.

## Command summary

| Command | Purpose |
|---|---|
| `pp` | pre-process FASTQ files before BWT creation |
| `cffq` | create an MSBWT directly from FASTQ files |
| `cfpp` | create an MSBWT from pre-processed sequences/offsets |
| `merge` | merge many MSBWTs into a single MSBWT |
| `compress` | compress a byte MSBWT to RLE |
| `decompress` | decompress an RLE MSBWT back to byte |
| `convert` | convert a raw text BWT input to RLE |

Global flags preserved: `-V/--version`, `-h/--help`; per-command
`-u/--uniform`, `-c/--compressed`, `-p N`, `-d/--dump-seqs`,
`-r/--rev-comp`, `-i`.
