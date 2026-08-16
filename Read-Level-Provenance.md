# Read-Level Provenance

Source provenance answers "which source?"; **read provenance** answers
"which exact read?" — including the original file and read identity and,
for paired data, the mate link.

## What is stored

Two files in the index directory:

```text
read_provenance.npy    one packed record per read, exactly 20 bytes
read_provenance.json   format metadata + source bookkeeping
```

Each record carries the stable source identity, the origin file ID, the
origin read ID within that file, and the merged mate dollar ID (when
paired).  The 20-byte packed layout is a production format contract:
loading validates the array size, dtype, and BWT identity binding.

## The mapping

```text
BWT row  --(LF walk)-->  dollar ID (read)  --(record)-->  source + file + read
```

- BWT rows `0..R-1` are the `$`-terminated rows, one per read;
- `getSequenceDollarID(row)` maps any row to its read;
- the read-provenance record maps that read to its origin.

## Pattern-containing-read queries

```python
from MUS.MultiSourceQuery import MultiSourceBWT

wrapped = MultiSourceBWT.load("data/merged10")

reads = wrapped.readsContaining("ACGT", include_quality=True)
for rec in reads["reads"]:
    print(rec["source_id"], rec["dollar_id"], rec["sequence"], rec["quality"])
```

`readsContaining` returns unique reads (duplicates preserved as distinct
read identities) with exact occurrence counts, and supports source /
group / where filters (with a source-prefiltered LF walk).  It is exact
but output-sensitive in the number of merged occurrences.

Related APIs:

```python
wrapped.readProvenance(dollar_id)        # one record
wrapped.rowReadProvenance(row_index)     # row -> record (LF walk)
wrapped.readMate(dollar_id)              # mate record or None
```

## Merge propagation

When sources with read provenance are merged, the per-read records are
merged **alongside** the BWT using the same interleave bits, so the
merged index keeps exact read identity with no FASTQ needed.  A
one-sided merge (one input without provenance) is **rejected before the
BWT merge** — that is the production policy, not a silent fallback.

## Retrofit without rebuilding

An already-merged index can be given read provenance after the fact by
replaying the saved provenance interleaves — `msbwt.npy` and
`provenance.json` bytes are never rewritten:

```bash
msbwt-retrofit-read-provenance \
    --merged data/merged10 \
    --source sample00=data/leaves/sample00 \
    --source sample01=data/leaves/sample01 \
    --overwrite
```

## Removal propagation

Removing sources filters the read-provenance table consistently and
remaps mate links to the surviving reads (see
[Source Removal](Source-Removal)).

## Persisted files

```text
read_provenance.npy
read_provenance.json
```

Both are **derived/optional auxiliary layers**: they can be
reconstructed from the original reads (or retrofitted from leaf
provenance), and their absence does not affect legacy queries.

## Limitation

Read provenance records **origin file/read identity** — it is **not** a
lossless archive of the entire original FASTQ textual header or
serialization.  If you need arbitrary original FASTQ header text, keep
the FASTQ files themselves.
