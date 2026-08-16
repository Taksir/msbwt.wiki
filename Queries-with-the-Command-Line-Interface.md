# Queries with the Command Line Interface

The command line offers two query modes, both preserved from the
original package:

- **`query`** — one k-mer, printed as its occurrence count;
- **`massquery`** — many k-mers from a file, written as a CSV table.

## Single k-mer

```bash
msbwt query OUT ACGTN
```

The last line of the output is the count.  On the canonical synthetic
fixture used by this project's compatibility tests:

```bash
msbwt query OUT ACGTN   # -> 3
msbwt query OUT AAAAA   # -> 1
msbwt query OUT AGCTA   # -> 0
```

## Many k-mers

```bash
printf 'ACGTN\nAAAAA\nAGCTA\nAA\n' > kmers.txt
msbwt massquery OUT kmers.txt counts.csv
```

`counts.csv` is written in a fixed format:

```text
k-mer,counts
ACGTN,3
AAAAA,1
AGCTA,0
AA,4
```

## Querying a compressed MSBWT

The RLE-compressed format is queried exactly like the byte format — the
reader detects the compressed directory automatically:

```bash
msbwt compress -p 1 OUT OUT.rle
msbwt query OUT.rle ACGTN     # -> 3
msbwt decompress -p 1 OUT.rle OUT.byte
msbwt query OUT.byte ACGTN    # -> 3
```

## What the plain CLI cannot do

The legacy CLI reports only **merged totals**.  Per-source counts,
sparse source listing, source frequency, top-k, metadata groups,
read-level provenance, quality, and LCP are available through the
**Python API** (see
[Queries with the Python API](Queries-with-the-Python-API) and
[Enhanced Features Overview](Enhanced-Features-Overview)) and through
the enhanced console scripts (`msbwt-bwt-tags`, `msbwt-lcp`,
`msbwt-quality-sidecar`, `msbwt-remove-sources`,
`msbwt-retrofit-read-provenance`, `msbwt-benchmark-index`; each
supports `--help`).
