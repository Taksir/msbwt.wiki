# Source Removal

Remove one or more sources from an existing multi-source MSBWT **without
rebuilding the surviving collection from FASTQ**.

## What it does

Given a merged, provenance-bearing index, `MUS.SourceRemoval` produces a
new index containing only the retained sources:

- surviving BWT rows keep their existing order;
- the provenance tree is pruned (reusing, collapsing, or filtering
  interleaves as needed);
- read provenance is filtered with mate remapping;
- metadata is pruned to the surviving sources (groups are intersected
  with the retained set);
- the output is built in a temporary sibling directory and atomically
  published only after full validation;
- the input index is never modified.

## Command line

```bash
# remove explicit sources
msbwt-remove-sources \
    --input data/merged10 \
    --output data/merged7 \
    --remove sample00,sample02,sample09

# keep only selected sources (equivalent selection)
msbwt-remove-sources --input data/merged10 --output data/panel \
    --keep sample01,sample05,sample08

# remove a named metadata group
msbwt-remove-sources --input data/merged10 --output data/control \
    --group case --metadata project/source_metadata.json

# remove by metadata predicate (repeat --where for AND)
msbwt-remove-sources --input data/merged10 --output data/ex \
    --where cohort=control
```

An LCP layer on the input is carried into the reduced index (since
pymsbwt 0.5.0).  `--drop-lcp` produces a reduced index without it.  In
0.4.0 and the Python 2.7 line, removal from an LCP-enabled index needs
`--drop-lcp`.  See [LCP Retrofit](LCP-Retrofit).

## Python API

```python
from MUS.SourceRemoval import remove_sources, retain_sources

stats = remove_sources(
    "data/merged10", "data/merged7",
    sources=["sample00", "sample02", "sample09"],
)
# stats: read_provenance_preserved, bwt_tags_preserved,
#        quality_sidecar_preserved, lcp_preserved, output_bwt_rows, ...

stats = retain_sources("data/merged10", "data/panel", ["sample01", "sample05"])
```

## What is verified

For the read-derived ten-source fixture used by this project's tests,
every removal shape produces a reduced `msbwt.npy` whose payload is
**byte-equal to an independent suffix sort of the retained reads**, and
a single-source collapse produces a leaf package byte-identical to the
standalone BWT.  Retained constituents recover to their standalone
BWTs, read provenance survives with remapped mates, and no stale rank
caches are copied.

## Behavior to rely on (and not)

- The reduced index supports the same source-aware queries, read
  provenance, tags, and quality sidecar for the retained sources.
- The LCP layer is kept and equals a fresh LCP construction on the reduced
  index (since 0.5.0); pass `drop_lcp=True` to leave it out.
- The output bytes are verified against independent retained rebuilds on
  the exercised fixtures; treat byte-identity as verified for those
  shapes, not as a universal guarantee beyond what the tests prove.

## Related pages

- [Provenance and Source Metadata](Provenance-and-Source-Metadata)
- [Read-Level Provenance](Read-Level-Provenance)
- [BWT-Aligned Tags](BWT-Aligned-Tags)
- [LCP Retrofit](LCP-Retrofit)
