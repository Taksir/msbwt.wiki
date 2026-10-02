# BasicBWT API

`BasicBWT` is the common query surface shared by the byte reader
(`MultiStringBWT`), the RLE reader (`RLE_BWT`), and the construction
code.  Everything documented here is a production method of
`MUSCython/BasicBWT.pyx` in this repository.

## Loading

Compiled readers are loaded through `MUSCython`:

```python
from MUSCython import MultiStringBWTCython as MultiStringBWT

# byte format (or compressed, auto-detected)
bwt = MultiStringBWT.loadBWT("OUT", useMemmap=True)
```

The pure-Python readers in `MUS.MultiStringBWT` expose the same methods
(`loadBWT(bwtDir, logger=None)` returns `MultiStringBWT` or
`CompressedMSBWT` depending on the directory contents).

## Core methods

| Method | Description |
|---|---|
| `getTotalSize()` | number of BWT rows (rotations) |
| `getSymbolCount(symbol)` | count of a symbol in the BWT column |
| `findIndicesOfStr(seq, givenRange=None)` | FM backward search; returns the row interval `(low, high)` |
| `countOccurrencesOfSeq(seq, givenRange=None)` | `high - low` of the interval |
| `getCharAtIndex(index)` | BWT column symbol at one row |
| `getOccurrenceOfCharAtIndex(sym, index)` | occurrence/rank of `sym` up to `index` |
| `getSequenceDollarID(strIndex, returnOffset=False)` | dollar ID (read ID) owning a row; optionally the offset within the read |
| `recoverString(strIndex, withIndex=False)` | recover `'$' + read` for a dollar ID (`bytes` from the `MUSCython` loader, `str` from the pure-Python `MUS` loader); with `withIndex=True` also returns the BWT row indices of the rotations |

## Example

```python
bwt = MultiStringBWT.loadBWT("OUT", useMemmap=True)

low, high = bwt.findIndicesOfStr("ACGT")
print(high - low)          # merged occurrence count

for row in range(low, high):
    dollar_id = bwt.getSequenceDollarID(row)
    print(bwt.recoverString(dollar_id))
```

## Interval semantics

`findIndicesOfStr` returns a half-open interval `[low, high)` of BWT
rows whose rotations start with the query.  `givenRange` narrows an
already-computed interval by one symbol (used by iterative/backward
extension code, including the enhanced `extendLeft`).

## Relation to the enhanced layer

The enhanced source-aware query layer uses the same FM search
semantics, but projects the resulting interval through the provenance
tree so that counts can be attributed to sources and reads.  See:

- [Queries with the Python API](Queries-with-the-Python-API)
- [Source-Aware and Multi-Source Queries](Source-Aware-and-Multi-Source-Queries)
- [Read-Level Provenance](Read-Level-Provenance)
