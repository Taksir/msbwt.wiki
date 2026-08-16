# Lossless FASTQ Quality Sidecar

The quality sidecar stores the **exact original FASTQ quality ASCII
bytes**, aligned to BWT rows, with **no Phred quantization** and **no
Phred-offset assumption required for storage**.

It is implemented as a specialization of the
[BWT-Aligned Tags](BWT-Aligned-Tags) framework, using a reserved tag:

```text
tag name:       fastq_quality_ascii
dtype:          uint8
storage:        exact ASCII quality byte values
terminal '$':   255 (sentinel: no quality on the terminator row)
```

## What is stored

For every BWT row, one byte:

- the quality character of the base at the start of the row's suffix
  (suffix-start alignment), stored as its exact ASCII code; or
- `255` on the terminal `$` row of each read (the sentinel).

Example:

```text
FASTQ sequence:  ACGT
quality:         I?HG        (ASCII bytes 73 63 72 71)
```

The sidecar stores bytes `73, 63, 72, 71` verbatim — no rounding, no
Phred re-encoding, no assumption about what offset the quality was
produced with.  The sentinel `255` marks the `$` row so recovery can
verify alignment.

## What is NOT stored

- The entire original FASTQ textual serialization (headers, line
  formatting) is **not** preserved — only the quality bytes of the
  sequences indexed.
- There is no lossy quality compression and no quality-aware query
  engine in this release.

## Access

```python
from MUS.MultiSourceQuery import MultiSourceBWT

wrapped = MultiSourceBWT.load("data/merged10")

# quality values on rows matching a pattern (suffix-start aligned)
wrapped.qualityValues("ACGT")

# reads + their exact quality, from read provenance
reads = wrapped.readsContaining("ACGT", include_quality=True)
for rec in reads["reads"]:
    print(rec["sequence"], rec["quality"])
```

Recovery of one read's sequence and quality:

```python
from MUS.QualitySidecar import QualitySidecar

sidecar = QualitySidecar("data/merged10")
bwt = wrapped.bwt
sequence, quality = sidecar.recover_sequence_and_quality(bwt, dollar_id)
```

## Lifecycle

- **Initialization** — from the original FASTQs, per leaf:
  `msbwt-quality-sidecar init-leaf --input data/sample00 --fastq sample00_R1.fastq`
  (sequence verification against the BWT is performed unless disabled).
- **Merge** — the sidecar merges with the BWT through the tag framework;
  a one-sided merge is rejected before the BWT merge.
- **Removal** — source removal masks the sidecar to surviving rows.
- **Retrofit** — an existing merged package can be retrofitted from
  Q1-enabled standalone BWTs without a BWT re-merge:
  `msbwt-quality-sidecar retrofit-merged --input data/merged10 --source sample00=data/sample00 ...`
- **Validation** — `msbwt-quality-sidecar validate --input data/merged10`.

## Command line

```bash
msbwt-quality-sidecar init-leaf --input data/sample00 --fastq sample00_R1.fastq
msbwt-quality-sidecar retrofit-merged --input data/merged10 \
    --source sample00=data/sample00 --source sample01=data/sample01
msbwt-quality-sidecar validate --input data/merged10
msbwt-quality-sidecar recover --input data/merged10 --dollar-id 123
```

## Persisted files

```text
quality_sidecar.json          sidecar metadata (tag name, sentinel, BWT binding)
bwt_tags/tag_<hash>.npy       the reserved fastq_quality_ascii values
```

Both are derived/optional layers: they can be reconstructed from the
original FASTQs, and their absence does not affect legacy queries.
