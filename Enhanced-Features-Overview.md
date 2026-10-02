# Enhanced Features Overview

> What can the enhanced implementation do that the original/basic msbwt
> package could not?

The original msbwt answers **one** question per query: "how many
occurrences does this k-mer have in the whole merged collection?"  The
enhanced implementation answers that same search **once** and can
additionally attribute the result to sources, metadata groups, and
individual reads — because every merge now records *provenance*.

## Capability map

```text
merged MSBWT
    |
    +-- persistent source provenance
    |     (provenance.json + per-merge interleaves)
    |
    +-- source-aware queries
    |     +-- one constituent (per-source count)
    |     +-- nonzero sources (sparse listing)
    |     +-- source frequency (distinct sources)
    |     +-- top-k (highest-count sources)
    |     +-- subset/group queries (metadata)
    |
    +-- read-level provenance
    |     (20-byte/read records; exact owning read)
    |
    +-- source removal
    |     (unmerge without FASTQ rebuild)
    |
    +-- BWT-aligned tags
          |
          +-- lossless FASTQ quality sidecar
              (reserved tag fastq_quality_ascii)
```

LCP retrofit and benchmarking are **orthogonal auxiliary layers**: they
do not change query semantics and do not implement a new backend.

## Feature summary

| Capability | What it provides | Primary interface |
|---|---|---|
| Source-aware counts | Exact per-source occurrence counts from one merged FM search | `MUS.SourceIndex.TwoSourceBWT`, `MUS.MultiSourceQuery.MultiSourceBWT` |
| Multi-source provenance | Persistent identity-preserving merges of any number of sources | `MUS.MultiSourceProvenance.merge_many_balanced` |
| Constituent queries | Query one source inside a multi-merged MSBWT | `countOccurrencesForSource` |
| Sparse source listing | List only sources with nonzero counts, with exact counts | `nonzeroSources` |
| Source frequency | Number of distinct sources containing a sequence | `sourceFrequency` |
| Top-k sources | Highest-count sources with deterministic ordering | `topSources` |
| Metadata/subset queries | Named groups and key/value predicates over sources | `MUS.SourceMetadata`, `countGroup` / `countWhere` |
| Sequence extensions | Source-aware left (`cP`) and right (`Pc`) base extension | `extendLeft` / `extendRight` |
| Read provenance | Exact owning read, origin file/read IDs, mates | `MUS.ReadProvenance`, `readsContaining` |
| Source removal | Unmerge selected sources without FASTQ rebuild | `MUS.SourceRemoval` |
| BWT-aligned tags | Arbitrary row-aligned arrays surviving merge/removal | `MUS.BWTTags` |
| FASTQ quality sidecar | Lossless byte-exact quality, row-aligned | `MUS.QualitySidecar` |
| LCP retrofit | Exact adjacent LCP over the final BWT; kept through source removal (0.5.0) | `MUS.LCP` |
| LCP intervals and maximal repeats (0.5.0) | Repeats with per-sample, group and read support | `maximalRepeats`, `msbwt-lcp repeats` |
| Bidirectional search, experimental (0.5.0) | Reversed-read companion (2BWT) and an FMD screen | `MUS.Bidirectional` |
| Benchmarking/backend contract | Storage, run, structural, and query accounting | `MUS.Benchmarking`, `MUS.BackendContract` |

## Design rules

- **Additive, not invasive.**  Every feature is a pure-Python `MUS.*`
  module.  Legacy construction, merge, readers, FM search, and
  compression/decompression code is untouched; legacy formats and
  golden outputs are preserved byte-for-byte.
- **Provenance is authoritative; metadata is mutable.**  Source identity
  comes from `provenance.json` and never changes; human-readable
  grouping lives in `source_metadata.json` and is user-editable.
- **Sidecars are digest-bound.**  Read provenance, tags, quality, and
  LCP files record the BWT identity they belong to, so stale or foreign
  files are rejected rather than silently consumed.
- **Verified against independent oracles.**  Every feature milestone has
  executed evidence (naive suffix rows, direct bit-array walks, explicit
  LCP computation, raw filesystem byte sums) under
  `packages/msbwt-modern2/evidence/` in the main repository.

## Supported Platforms

- **`msbwt-modern3` (Python 3, current line):** all features above are
  supported on Windows x86-64 and Linux x86-64 with CPython >=3.14.
  BAM input is explicitly unsupported in this line (pysam is not a
  dependency).
- **`enhanced-modern2` (Python 2.7, frozen line):** supports Linux/WSL
  and native 64-bit Windows.

For the frozen Python-2.7 line specifically:

Native Windows supports FASTQ/msBWT construction, querying,
compression/decompression, merge, provenance, source-aware queries,
source removal, LCP, BWT-aligned tags, the lossless quality sidecar,
and benchmarking/backend-contract functionality.

BAM preprocessing is unavailable on native Windows for that line
because the supported CPython 2.7 Windows environment has no compatible
pysam distribution.

## Not included

The following are **not** part of this release and are not claimed:

- production bidirectional search (the 0.5.0 module is an experimental
  correctness prototype), MEM/SMEM, and approximate search;
- succinct or compressed LCP storage;
- a new compressed backend — the benchmark layer measures the index as
  it is but implements no backend;
- performance superiority claims — the naive u32 RLE encoding model
  reported by the benchmark tool was *larger* than the raw BWT payload
  on the toy fixture; that negative result is documented, not hidden.

## Where to go next

- [Source-Aware and Multi-Source Queries](Source-Aware-and-Multi-Source-Queries)
- [Provenance and Source Metadata](Provenance-and-Source-Metadata)
- [Read-Level Provenance](Read-Level-Provenance)
- [Source Removal](Source-Removal)
- [BWT-Aligned Tags](BWT-Aligned-Tags)
- [Lossless FASTQ Quality Sidecar](Lossless-FASTQ-Quality-Sidecar)
- [LCP Retrofit](LCP-Retrofit)
- [LCP Intervals and Maximal Repeats](LCP-Intervals-and-Maximal-Repeats)
- [Bidirectional Search (experimental)](Bidirectional-Search-Experimental)
- [Benchmarking and Backend Contract](Benchmarking-and-Backend-Contract)
- [Persistent Files and Compatibility](Persistent-Files-and-Compatibility)
