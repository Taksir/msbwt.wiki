# LCP Retrofit

The LCP (longest common prefix) layer is computed **after construction**
from the existing final MSBWT — no FASTQ, no BWT rebuild.

## Persisted files

```text
lcps.npy    the adjacent-LCP array
lcp.json    metadata: format, dtype, BWT identity binding, counts
```

## Convention

The stored convention is the upstream Holt-style adjacent-Suffix-Array
convention:

```text
len(lcps) = N - 1
lcps[i]   = LCP(SA[i], SA[i+1])      for i in [0, N-1)
```

where `N` is the number of BWT rows.  A canonical boundary convention
(`LCP[0] = 0; LCP[i] = lcps[i-1]`) is also provided by the query API.

## Terminator semantics

Each read's `$` acts as a **virtual distinct ordered terminator**:

- terminators are never counted as LCP symbols;
- **duplicate reads** therefore have LCP equal to their biological
  length — never length + 1.

Example (three reads `ACGT`, `ACGT`, `ACG$`-like shorter duplicate):

```text
ACGT$ and ACGT$   -> LCP 4 (the four bases), never 5
```

## Construction

```bash
msbwt-lcp construct --input data/merged10
```

Python:

```python
from MUS.LCP import construct_lcp_from_bwt, LCPIndex

metadata = construct_lcp_from_bwt("data/merged10")
```

The construction recovers the reads through the BWT and runs a
generalized Kasai computation with `O(N)` mmap-backed working storage;
the layer is installed atomically and validated before use.

## Queries

```python
from MUS.LCP import LCPIndex

index = LCPIndex("data/merged10")

index.adjacent(left_row)        # lcps[i] = LCP(SA[i], SA[i+1])
index.boundary(row)             # canonical LCP[row]
index.between_rows(a, b)        # RMQ: min(lcps[a:b]) for a < b
index.max_lcp
index.read_count
```

Or through the multi-source wrapper:

```python
wrapped.lcpAt(100)              # canonical boundary LCP[100]
wrapped.lcpAdjacent(100)        # adjacent convention
wrapped.lcpBetweenRows(10, 20)  # RMQ identity
```

## Validation and safety

```bash
msbwt-lcp validate --input data/merged10
msbwt-lcp inspect --input data/merged10
```

The layer is digest-bound to the BWT it was computed from: if the BWT
bytes change, the stale LCP layer is rejected rather than silently
consumed.

## Interaction with source removal

*Since pymsbwt 0.5.0 (Feature 11B).*  Removing sources keeps the LCP
layer.  When removal makes two surviving rows adjacent, their LCP is the
minimum of the original LCPs between them, so the reduced layer is computed
in one sequential pass with no FASTQ and no read recovery.  It is exactly
the array a fresh `msbwt-lcp construct` would produce on the reduced index.

```bash
msbwt-remove-sources --input data/merged10 --output data/merged7 \
    --remove sample00,sample02            # LCP carried through
msbwt-remove-sources --input data/merged10 --output data/merged7 \
    --remove sample00,sample02 --drop-lcp # reduced index without LCP
```

The input layer is validated first; a stale layer stops the removal and
nothing is written.  The reduced `lcp.json` records
`"algorithm": "point10-survivor-range-minimum"`, the input digest under
`derived_from`, and `"max_read_length_exact": false` (the inherited value
stays a valid upper bound).

In pymsbwt 0.4.0 and in the frozen Python 2.7 line, removal from an
LCP-enabled index fails unless `--drop-lcp` is given.

## Using the LCP layer

LCP intervals, maximal repeats and per-sample repeat support are described
on [LCP Intervals and Maximal Repeats](LCP-Intervals-and-Maximal-Repeats).

## Not included

- Succinct or compressed LCP storage.
- LCP generation during merge; the post-construction retrofit remains the
  reference.

## Related pages

- [Source Removal](Source-Removal)
- [LCP Intervals and Maximal Repeats](LCP-Intervals-and-Maximal-Repeats)
- [Persistent Files and Compatibility](Persistent-Files-and-Compatibility)
