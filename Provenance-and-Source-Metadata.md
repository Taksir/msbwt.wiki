# Provenance and Source Metadata

Two different things live next to each other in a merged MSBWT
directory, and keeping them separate is by design:

| File | Role | Mutability |
|---|---|---|
| `provenance.json` | **authoritative source identity** and the merge tree | immutable (changes only by re-merging or source removal) |
| `provenance/interleaves/*.npy` | the bit interleaves of every merge node; the row → source mapping | immutable |
| `source_metadata.json` | **user-editable** labels, groups, and key/value fields per source | mutable (project bookkeeping) |

```text
source identity = authoritative / stable
metadata        = user-editable descriptive grouping
```

## Source identity (provenance)

Every standalone BWT can be given a stable identity before merging:

```python
from MUS.MultiSourceProvenance import initialize_leaf_provenance, merge_many_balanced

# leaves are standalone BWT directories
initialize_leaf_provenance("data/sample00", source_id="sample00")
initialize_leaf_provenance("data/sample01", source_id="sample01")

# identity-preserving balanced merge
merge_many_balanced(["data/sample00", "data/sample01"], "data/merged10")
```

`merge_many_balanced` accepts any number of inputs and builds a balanced
merge tree, recording at every node:

- which two children were merged;
- the interleave bits that decide row order;
- each source's stable ID, name, row count, and BWT digest.

Because source IDs are stable strings recorded in the manifest, later
operations (queries, removal, read provenance, tags) address sources by
their ID or name, never by position.

Merges are **digest-validated**: the manifest records each input BWT's
hash, and loading validates the stored interleaves against the manifest
so a corrupted or foreign file cannot be silently consumed.

## Source metadata

Metadata is completely separate from identity.  It is user-editable and
lives in `source_metadata.json` inside the index directory:

```python
from MUS.SourceMetadata import SourceMetadataCatalog

# source_records: the sources from the manifest
meta = SourceMetadataCatalog(source_records)

# named group
meta.define_group("case", ["sample00", "sample01", "sample02"])

# per-source key/value fields
meta.set_source_metadata("sample00", cohort="case", tissue="blood")
meta.set_source_metadata("sample07", cohort="control", tissue="blood")

meta.save("data/merged10")     # writes source_metadata.json
```

Groups and predicates are then used directly in queries:

```python
wrapped.countGroup("ACGT", "case")
wrapped.countWhere("ACGT", {"cohort": "case"})
```

Editing metadata never touches `provenance.json` or `msbwt.npy`.

## Representative use cases

- **Cohort / case-control grouping**: `define_group("case", [...])`,
  then `countGroup(seq, "case")` vs `countGroup(seq, "control")`.
- **Tissue / project labels**: `set_source_metadata(sid, tissue=...)`,
  then `countWhere(seq, {"tissue": "blood"})`.
- **Clean separation of concerns**: pipeline scripts may rewrite
  metadata freely without invalidating any digest-bound sidecar.

## Related pages

- [Source-Aware and Multi-Source Queries](Source-Aware-and-Multi-Source-Queries)
- [Source Removal](Source-Removal)
- [Persistent Files and Compatibility](Persistent-Files-and-Compatibility)
