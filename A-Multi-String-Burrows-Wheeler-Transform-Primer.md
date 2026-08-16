# A Multi-String Burrows-Wheeler Transform Primer

> A high-level overview of what an MSBWT is and why it is useful in
> bioinformatics.  The scholarly references are Holt & McMillan (2014);
> see [Home](Home) for citations.

## From one string to many

The Burrows–Wheeler Transform (BWT) of a single string is a permutation
of the string produced by sorting all of its cyclic rotations.  The
resulting text is highly compressible and supports fast exact pattern
search via the **FM-index** (Ferragina & Manzini): a pattern's
occurrences are located by a backward search that needs only the BWT
column and small rank/occurrence structures.

A **multi-string BWT (MSBWT)** extends this idea to a *collection* of
strings.  If every string in the collection is terminated with a
distinct sentinel (a special `$` symbol that sorts before all other
characters), the rotations of all strings can be sorted together into
one BWT:

```text
reads:    ACGT$
          ACGTTC$
          GATTACA$

MSBWT = the last column of the sorted rotation table,
        plus an FM index over the combined text
```

The sentinel keeps every rotation inside its own string, so the
collection's BWT is exactly the BWT of the concatenated, separately
terminated text.

## Why merging matters

Constructing the BWT of a very large collection (for example, all reads
of a sequencing run) is memory intensive.  The key insight of the
original MSBWT project is that **two MSBWTs can be merged into one**
without ever materializing the strings they were built from: the merge
interleaves the two sorted rotation orders by comparing their rotation
columns, producing a new MSBWT whose size is the sum of the two inputs.

This makes a divide-and-conquer construction strategy natural: build
many small MSBWTs (per file, per sample), then merge them pairwise into
a single index.  This repository's enhanced track adds persistent
*provenance* to those merges (see
[Provenance and Source Metadata](Provenance-and-Source-Metadata)), so
the merged index can still answer "which input source does this
occurrence belong to?".

## Querying an MSBWT

A query is answered by **backward (FM) search** over the merged BWT:

```text
query: ACGT
steps: search T, then GT, then CGT, then ACGT
       (each step narrows the interval of matching rotations)
```

The result is an interval of BWT rows.  The interval length is the
occurrence count.  Because every row corresponds to one rotation of one
read, the interval can also be projected onto *sources* (which input
each row came from) or onto *reads* (which read each row belongs to) —
this is exactly what the enhanced source-aware query layer does.

## Why source identity is useful

The original package answers one question: "how many occurrences does
this k-mer have in the whole collection?"  The enhanced implementation
answers the same search *once* and additionally reports:

- how many occurrences belong to each source (sample, file, individual);
- which sources contain the k-mer at all (sparse listing);
- how many distinct sources contain it (frequency);
- which sources have the most copies (top-k);
- which exact reads contain it (read-level provenance);
- the quality of the matched bases (lossless quality sidecar).

See [Enhanced Features Overview](Enhanced-Features-Overview) for the
full picture.

## Terminology used in this wiki

| Term | Meaning |
|---|---|
| MSBWT / msBWT | a multi-string Burrows–Wheeler transform |
| BWT row | one row of the sorted rotation table; identified by a row index |
| source | one input constituent (sample/file/individual) merged into the index |
| constituent | a source's own BWT/interval inside the merged index |
| provenance | persistent record of which source each row came from |
| metadata | user-editable labels/groups attached to sources |
| read provenance | record mapping rows back to exact original reads |
| tag | an arbitrary array aligned to BWT rows |
| LCP | longest common prefix of adjacent suffix-array rows |

## References

- Holt, J., & McMillan, L. (2014). Merging of multi-string BWTs with applications. *Bioinformatics*, btu584.
- Holt, J., & McMillan, L. (2014). Constructing Burrows-Wheeler transforms of large string collections via merging. *ACM BCB 2014*, pp. 464–471.
