# Source-Aware and Multi-Source Queries

The core idea: **one merged FM search**, then attribute the matching BWT
rows to sources using the provenance tree.

## Two-source counts

The smallest case — a merged MSBWT of two sources — is served by
`MUS.SourceIndex`:

```python
from MUS.SourceIndex import TwoSourceBWT

ts = TwoSourceBWT.load("merged2", source_names=("normal", "tumor"))
result = ts.countOccurrencesBySource("ACGT")
```

Conceptually:

```text
query: ACGT

merged total = 15

normal = 11
tumor  = 4
```

The returned dict is:

```python
{
    "sequence": b"ACGT",
    "interval": (low, high),
    "total": 15,
    "normal": 11,
    "tumor": 4,
}
```

The FM search runs **once**; the interval is then counted against the
packed merge interleave (rank structure).  A functional form is also
exported: `MUS.SourceIndex.countOccurrencesBySource(msbwt, source_index,
seq, ...)` (alias `count_occurrences_by_source`).

## Multi-source constituent queries

For any number of sources, `MUS.MultiSourceQuery.MultiSourceBWT` is the
entry point:

```python
from MUS.MultiSourceQuery import MultiSourceBWT

wrapped = MultiSourceBWT.load("data/merged10")

wrapped.countOccurrencesForSource("ACGT", "sample_A")   # -> 11
wrapped.countOccurrencesForSource("ACGT", "sample_B")   # -> 0
wrapped.countOccurrencesForSource("ACGT", "sample_C")   # -> 4
```

A query is searched once in the merged BWT; the interval is projected
down the provenance tree to the selected constituent.

## Sparse nonzero-source listing

Instead of a dense vector over every source, `nonzeroSources` returns
only the sources with nonzero counts, with their exact counts:

```python
wrapped.nonzeroSources("ACGT")
```

```text
{
    "sample_A": 11,
    "sample_C": 4,
}
```

Sources with zero occurrences are not listed (and their subtrees are
pruned during the descent).

## Source frequency

How many distinct sources contain the sequence at all:

```python
wrapped.sourceFrequency("ACGT")
# -> 2 sources contain ACGT
```

## Top-k sources

The exact highest-count sources, with deterministic ordering:

```python
wrapped.topSources("ACGT", k=3)
```

Ties are broken by **provenance/input source order** (the order sources
appear in the merge manifest) — this is the production tie rule.

## Subset and metadata-group queries

Sources can be selected directly, by named group, or by metadata
predicate (see [Provenance and Source Metadata](Provenance-and-Source-Metadata)):

```python
# direct subset
wrapped.countSubset("ACGT", ["sample_A", "sample_C"])
wrapped.querySubset("ACGT", ["sample_A", "sample_C"])

# named group
wrapped.countGroup("ACGT", "case")
wrapped.queryGroup("ACGT", "case")

# key/value predicate
wrapped.countWhere("ACGT", {"cohort": "case"})
wrapped.queryWhere("ACGT", {"cohort": "case"})
```

A rich per-source result is available from `querySource`:

```python
wrapped.querySource("ACGT", "sample_A")
# -> source interval, count, merged interval, path depth, ...
```

## Sequence extensions

Source-aware left and right base extension of a seed pattern:

```python
wrapped.extendLeft("ACGT")     # candidates cP for each base c
wrapped.extendRight("ACGT")    # candidates Pc for each base c
```

- **Left extension** (`cP`) uses FM/backward extension: one full search
  plus incremental single-symbol backward steps over the alphabet
  (`ACGNT` by default; `$` is right-only);
- **Right extension** (`Pc`) uses ordinary forward searches per
  candidate base;
- **no reverse FM-index was introduced**.

Each candidate is reported with its exact count, and source/subset/
group/where selection can be applied per candidate.

## The high-level advantage

```text
one merged MSBWT can retain source identity
rather than reducing all queries to a single aggregate count
```

You can merge many samples once, then answer "how many copies in this
sample?", "which samples carry this k-mer?", "which cohort has more?"
without rebuilding or per-sample indexes.

## Complexity note

All operations above perform **one merged FM search** plus a bounded
descent/scan over the provenance tree; no claim beyond that is made
here.  Exact complexity bounds are discussed in the milestone documents
in the main repository (`docs/enhanced-modern2/`).
