# Queries with the Python API

The Python API is the full interface of the package: construction,
querying, recovery, and — in this fork — the enhanced source-aware
features.  The compiled and pure-Python readers expose the same query
surface (see [BasicBWT API](BasicBWT-API)).

## Loading an MSBWT

```python
from MUSCython import MultiStringBWTCython as MultiStringBWT

bwt = MultiStringBWT.loadBWT("OUT", useMemmap=True)
```

A pure-Python reader with the same interface is also available:

```python
from MUS.MultiStringBWT import loadBWT

bwt = loadBWT("OUT")
```

Compressed (RLE) directories are detected automatically by `loadBWT`.

## Basic queries

```python
# merged interval of matching rows: (low, high)
low, high = bwt.findIndicesOfStr("ACGTN")

# occurrence count
count = bwt.countOccurrencesOfSeq("ACGTN")

# symbol at one BWT row
bwt.getCharAtIndex(0)

# total number of rows
bwt.getTotalSize()
```

## Recovering sequences

The dollar IDs `0..R-1` (where `R` is the number of reads) identify the
reads:

```python
# dollar ID of the read owning a row
dollar_id = bwt.getSequenceDollarID(row_index)

# recover the read as '$' + read
# (bytes from the MUSCython loader, str from the pure-Python MUS loader)
seq = bwt.recoverString(dollar_id)

# with the BWT row indices of each rotation
seq, rows = bwt.recoverString(dollar_id, withIndex=True)
```

## Enhanced source-aware queries

The enhanced layer wraps a merged, provenance-bearing MSBWT:

```python
from MUS.MultiSourceQuery import MultiSourceBWT

wrapped = MultiSourceBWT.load("data/merged10")

# exact count in one constituent source
wrapped.countOccurrencesForSource("ACGT", "sample07")

# sparse listing: sources with nonzero counts
wrapped.nonzeroSources("ACGT")

# source frequency: how many distinct sources contain it
wrapped.sourceFrequency("ACGT")

# exact top-k sources by count (ties by provenance/input order)
wrapped.topSources("ACGT", k=3)

# metadata group / predicate queries
wrapped.countGroup("ACGT", "case")
wrapped.countWhere("ACGT", {"cohort": "case"})

# source-aware left/right extension of a seed
wrapped.extendLeft("ACGT")    # candidates cP
wrapped.extendRight("ACGT")   # candidates Pc

# read-level provenance: which reads contain the pattern
wrapped.readsContaining("ACGT", include_quality=True)

# BWT-aligned tag values / quality on matching rows
wrapped.tagValues("ACGT", "read_pos")
wrapped.qualityValues("ACGT")

# LCP queries (after retrofit)
wrapped.lcpBetweenRows(10, 20)
```

For the two-source case there is also the smaller
`MUS.SourceIndex.TwoSourceBWT` wrapper:

```python
from MUS.SourceIndex import TwoSourceBWT

ts = TwoSourceBWT.load("merged2", source_names=("normal", "tumor"))
ts.countOccurrencesBySource("ACGT")
# -> {'sequence': b'ACGT', 'interval': (low, high),
#     'total': 15, 'normal': 11, 'tumor': 4}
```

Each enhanced method is documented on its wiki page:

- [Source-Aware and Multi-Source Queries](Source-Aware-and-Multi-Source-Queries)
- [Provenance and Source Metadata](Provenance-and-Source-Metadata)
- [Read-Level Provenance](Read-Level-Provenance)
- [BWT-Aligned Tags](BWT-Aligned-Tags)
- [Lossless FASTQ Quality Sidecar](Lossless-FASTQ-Quality-Sidecar)
- [LCP Retrofit](LCP-Retrofit)
- [Benchmarking and Backend Contract](Benchmarking-and-Backend-Contract)

## Note

All example method names above are production APIs of this repository
(`packages/msbwt-modern2/MUS/` and `packages/msbwt-modern3/MUS/`).
On the Python 3 line (`msbwt-modern3`) queries accept byte strings
(`b"ACGT"`) or ASCII `str`; on the frozen Python-2.7 line they accept
byte strings (`b"ACGT"` / `"ACGT"`).
