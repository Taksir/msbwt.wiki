# Persistent Files and Compatibility

An MSBWT directory is a set of NumPy/JSON files.  This page classifies
each file so you know what is authoritative, what is a derived cache,
and what is an optional auxiliary layer.

Legend:

```text
authoritative  required for the index to work; changes alter the index
derived/cache  reconstructed automatically when missing/incompatible
optional       an added layer; absence does not affect legacy behavior
```

## Legacy construction and reader files

| File | Class | Notes |
|---|---|---|
| `msbwt.npy` | authoritative | the byte BWT column (`|u1`); primary construction/merge/ decompression output |
| `comp_msbwt.npy` | authoritative | the RLE-compressed primary (3-bit letter, 5-bit run digits, LSB first) in a compressed directory |
| `about.npy` | authoritative | per-sequence construction metadata |
| `offsets.npy` | authoritative | read offsets from preprocessing |
| `fmIndex.npy` | derived/cache | byte-reader FM index; rebuilt by the reader (verified by the Q1 audit's cache-regeneration family) |
| `comp_fmIndex.npy` | derived/cache | compressed-reader FM index; rebuilt on demand |
| `comp_refIndex.npy` | derived/cache | compressed-reader reference index; rebuilt on demand |
| `totalCounts.p` | derived/cache | per-symbol totals, stored as a pickle of a 1-D NumPy array (integers for byte indexes, float64 for RLE); rebuilt when missing.  `msbwt-modern3` loads it with a restricted reader that refuses anything but a plain numeric array, so an untrusted or tampered file is rejected with an error rather than executed; delete it to have it regenerated |

## Two-source provenance (Feature 1)

| File | Class | Notes |
|---|---|---|
| `inter0.npy` | authoritative | packed row-provenance bitvector of a two-source merge; consumed by `MUS.SourceIndex` |
| `inter0_rank.npz` | derived/cache | saved rank samples over `inter0.npy`; used only when byte-identical parameters match, otherwise silently rebuilt |

## Multi-source provenance (Feature 2)

| File | Class | Notes |
|---|---|---|
| `provenance.json` | authoritative | the merge tree: stable source IDs/names, row counts, BWT digests, interleave references; source identity lives here |
| `provenance/interleaves/*.npy` | authoritative | one packed interleave per merge node; the row → source mapping for the whole tree |

Deleting these loses all source identity for the merged index;
reconstruction requires re-merging from the leaves.

## Enhanced auxiliary layers

| File | Class | Notes |
|---|---|---|
| `source_metadata.json` | optional | user-editable groups/labels per source (Feature 7); safe to edit, delete, or recreate |
| `read_provenance.npy` | optional | 20-byte/read records (Feature 9); reconstructible by retrofit from leaf provenance or `about.npy` |
| `read_provenance.json` | optional | read-provenance metadata; goes with the array |
| `bwt_tags.json` | optional | tag registry (Feature 12); reconstructible by re-attaching tags |
| `bwt_tags/tag_*.npy` | optional | one array per tag; reconstructible from source data |
| `quality_sidecar.json` | optional | quality-sidecar metadata (Q1) |
| reserved tag `fastq_quality_ascii` | optional | the quality values (a tag under `bwt_tags/`); reconstructible from the original FASTQs |
| `lcps.npy` | optional | adjacent-LCP array (Feature 11A); recomputable with `msbwt-lcp construct` |
| `lcp.json` | optional | LCP metadata; goes with the array.  A layer carried through source removal (0.5.0) adds `derived_from` and `max_read_length_exact` |
| `reverse_companion.json` + companion `msbwt.npy` | optional, experimental | separate directory from `MUS.Bidirectional.build_reverse_companion` (0.5.0); rebuildable from the forward index |
| `fmd_index.json` + FMD `msbwt.npy` | optional, experimental | separate directory from `build_fmd_index` (0.5.0); counts both strands; not a replacement for the forward index |

## Compatibility rules

- **Legacy formats are unchanged.**  The byte and RLE MSBWT formats,
  reader files, and construction outputs are byte-compatible with the
  frozen original where the legacy contract is byte-level; golden hashes
  are committed in the repository (`compat/goldens/`).
- **Sidecars are digest-bound.**  Read provenance, tags, quality, and
  LCP layers record the identity (digest) of the BWT they belong to.  A
  same-length replaced BWT cannot silently consume a stale sidecar;
  loading rejects mismatched layers instead.
- **Deletion safety.**  Derived caches and optional layers may be
  deleted and reconstructed when the corresponding reconstruction path
  is verified (reader index rebuild, rank-cache rebuild, LCP
  reconstruction, quality retrofitting).  Authoritative files
  (`msbwt.npy`, `comp_msbwt.npy`, `about.npy`, `offsets.npy`,
  `provenance.json`, `provenance/interleaves/*.npy`, `inter0.npy`)
  are required as-is; do not delete them expecting automatic recovery.
- **Cross-platform reference profiles.**  Formats are the historical
  NumPy-based MSBWT files, byte-identical across Linux/WSL and native
  64-bit Windows environments as described on the
  [Installation](Installation) page.

## Out of scope

- A new compressed backend — none is implemented; the RLE format is the
  historical one.
- Succinct or compressed LCP storage.  (Since 0.5.0, source removal keeps
  the LCP layer exactly; earlier releases drop it only with `--drop-lcp`.)
