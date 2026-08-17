# msBWT Wiki

Welcome to the msbwt wiki — documentation for the **enhanced-modern2**
line of [msbwt](https://github.com/Taksir/msbwt), a maintenance fork of
the original Holt/McMillan [`holtjma/msbwt`](https://github.com/holtjma/msbwt)
project.

This wiki covers the original multi-string Burrows–Wheeler transform
(MSBWT) concepts and the original command-line/Python interfaces
(preserved byte-for-byte where the legacy contract requires it), plus the
verified **enhanced source-aware features** added by this fork:
persistent multi-source provenance, per-source queries, read-level
provenance, source removal, BWT-aligned tags, a lossless FASTQ quality
sidecar, post-construction LCP, and a whole-index benchmarking harness.

## Supported Platforms

`enhanced-modern2` supports Linux/WSL and native 64-bit Windows.

- **Linux / WSL2**: Full feature support across all legacy and enhanced capabilities.
- **Native 64-bit Windows**: Supports FASTQ/msBWT construction, querying, compression/decompression, merge, provenance, source-aware queries, source removal, LCP, BWT-aligned tags, the lossless quality sidecar, and benchmarking/backend-contract functionality. (BAM preprocessing is unavailable on native Windows because the supported CPython 2.7 Windows environment has no compatible pysam distribution).

## Getting Started

1. [A Multi-String Burrows-Wheeler Transform Primer](A-Multi-String-Burrows-Wheeler-Transform-Primer) — a high-level overview of what an MSBWT is and why it is useful in bioinformatics
2. [Installation](Installation) — installing the `msbwt` command-line interface and Python API from the built distribution
3. [Constructing the MSBWT](Constructing-the-MSBWT) — building an MSBWT with the `msbwt` package
4. [Queries with the Command Line Interface](Queries-with-the-Command-Line-Interface) — retrieving k-mer frequencies from the command line
5. [Queries with the Python API](Queries-with-the-Python-API) — basic Python commands for MSBWT queries
6. [BasicBWT API](BasicBWT-API) — the common query surface shared by the byte and RLE readers
7. [Converting to msbwt's RLE format](Converting-to-msbwt-RLE-Format) — converting externally generated MSBWTs to the RLE format

## Enhanced msBWT Features

1. [Enhanced Features Overview](Enhanced-Features-Overview) — what the enhanced implementation adds over the original package
2. [Source-Aware and Multi-Source Queries](Source-Aware-and-Multi-Source-Queries) — per-source counts, sparse listing, frequency, top-k, subsets and groups
3. [Provenance and Source Metadata](Provenance-and-Source-Metadata) — persistent source identity vs. user-editable metadata
4. [Read-Level Provenance](Read-Level-Provenance) — mapping BWT rows back to exact original reads
5. [Source Removal](Source-Removal) — unmerging selected sources without rebuilding from FASTQ
6. [BWT-Aligned Tags](BWT-Aligned-Tags) — arbitrary row-aligned tag arrays
7. [Lossless FASTQ Quality Sidecar](Lossless-FASTQ-Quality-Sidecar) — byte-exact quality, row-aligned
8. [LCP Retrofit](LCP-Retrofit) — exact post-construction LCP without a rebuild
9. [Benchmarking and Backend Contract](Benchmarking-and-Backend-Contract) — storage, run, structural, and query accounting
10. [Persistent Files and Compatibility](Persistent-Files-and-Compatibility) — what each on-disk file is, and what is safe to reconstruct

## References

- Holt, J., & McMillan, L. (2014). **Merging of multi-string BWTs with applications.** *Bioinformatics*, btu584.
- Holt, J., & McMillan, L. (2014, September). **Constructing Burrows-Wheeler transforms of large string collections via merging.** In *Proceedings of the 5th ACM Conference on Bioinformatics, Computational Biology, and Health Informatics* (pp. 464–471). ACM.
- Bauer, C., Beller, T., & Ohlebusch, E. (2013). **Lightweight BWT construction for very large string collections.** In *CPM 2013*.

## Project / Attribution

This fork is a modernization and maintenance effort by Taksir
([`github.com/Taksir/msbwt`](https://github.com/Taksir/msbwt)).  The
original MSBWT implementation, algorithms, authorship, and MIT license
belong to James Holt and collaborators at UNC-Chapel Hill; the original
project is [`holtjma/msbwt`](https://github.com/holtjma/msbwt).  This
project does not claim authorship of the original MSBWT algorithms.
