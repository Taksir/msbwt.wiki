# Installation

> **Quick start:** `pip install pymsbwt` (CPython 3.14 or newer).  The
> 2016 instructions for the original package (Cython 0.x, Python 2) no
> longer apply.

## Current line: msbwt-modern3 (Python 3, preferred)

The Python 3 distribution is published on PyPI as **`pymsbwt`** (the source
tree and internal name is `msbwt-modern3`).  It preserves the
legacy `MUS` / `MUSCython` import namespaces and the full `msbwt`
command-line interface (`cffq`, `pp`, `cfpp`, `merge`, `query`,
`massquery`, `compress`, `decompress`, `convert`) and installs the same
six enhanced console scripts as the Python-2.7 line.

### Requirements

| Component | Requirement |
|---|---|
| CPython | >= 3.14 (validated on CPython 3.14) |
| NumPy | >= 2.5, < 3 (installed automatically as the only runtime dependency) |
| Prebuilt wheels | Linux x86-64 and ARM64 (manylinux), Windows x86-64, macOS Apple silicon; CPython 3.14 only |
| Other platforms | install from the source distribution (needs a C compiler; takes a few minutes) |

**BAM/SAM input is explicitly unsupported** in this line: the legacy
pysam-based entry points reject with an explanatory error, and pysam is
not a dependency.  Build indexes from FASTA/FASTQ instead.

### Install from PyPI

```bash
pip install pymsbwt
```

Use a Python 3.14 environment (`python -m venv .venv`, then activate it).  pip
picks the matching prebuilt wheel automatically.  Each wheel is installed into a
clean environment and exercised in CI (a small index is built from FASTQ,
queried, compressed and decompressed); the full compatibility test suite runs on
Linux x86-64.  If no wheel matches your platform, pip builds from the source
distribution instead, which requires a C compiler and downloads Cython and NumPy
as build requirements.

### Install from a repository checkout

```bash
git clone https://github.com/Taksir/msbwt
pip install ./msbwt/packages/msbwt-modern3
```

### Verify

```bash
msbwt -V
# -> msbwt 0.4.0 in MSBWT 0.4.0
python -c "import MUS, MUSCython; print(MUS.__file__)"
msbwt-bwt-tags --help
```

### Known limitations of the current line

- BAM/SAM input explicitly unsupported (see above).
- LZW-compressed indexes cannot be created by this release, and LZW
  round-trip behavior is unvalidated.
- A single read longer than 2^32 bases is unsupported by the Multimerge
  engine (total index sizes beyond 2^32 symbols are supported).
- On a cold interpreter, import `MUSCython.MultiStringBWTCython` before
  importing `ByteBWTCython`/`RLE_BWTCython`/`LZW_BWTCython` directly.
- The pure-Python fallback construction/compression functions are
  reference-only; use the compiled paths.

---

## Frozen line: msbwt-modern2 (Python 2.7)

The `msbwt-modern2` distribution is the verified frozen Python-2.7
line.  It is built from a **pinned, reproducible Python-2.7
environment** and remains available unchanged.

### What you get

The `msbwt-modern2` distribution preserves the legacy `MUS` /
`MUSCython` import namespaces and the `msbwt` command-line interface,
and adds the enhanced feature modules plus six console-script tools:

```text
msbwt                          legacy CLI (pp/cffq/cfpp/merge/query/massquery/
                               compress/decompress/convert)
msbwt-bwt-tags                 BWT-aligned tag arrays
msbwt-lcp                      post-construction LCP
msbwt-quality-sidecar          lossless FASTQ quality sidecar
msbwt-remove-sources           source removal / unmerge
msbwt-retrofit-read-provenance read-provenance retrofit
msbwt-benchmark-index          whole-index benchmarking / backend contract
```

## Supported platforms

`enhanced-modern2` supports **Linux/WSL** and **native 64-bit Windows**.

### 1. Linux x86-64 (WSL2 / Ubuntu)

The verified reference profile is:

| Component | Version |
|---|---|
| CPython | 2.7.18 (`cp27mu`/UCS4) |
| Cython | exactly 3.0.12 (Cython 3.1+ is not supported) |
| NumPy | 1.16.6 |
| pysam | 0.15.4 |
| pip / setuptools / wheel | 20.3.4 / 44.1.1 / 0.37.1 |
| compiler | GCC 7.3.0 `x86_64-conda_cos6-linux-gnu` |

### 2. Native 64-bit Windows

The verified Windows profile is CPython 2.7.18 on 64-bit Windows with Microsoft Visual C++ 2008 / Windows SDK 7.0 (or pre-compiled extensions).

- **Available**: FASTQ/msBWT construction, querying, compression/decompression, merge, multi-source provenance, source-aware queries, source removal, LCP, BWT-aligned tags, lossless FASTQ quality sidecar, and whole-index benchmarking / backend contract.
- **Unavailable**: BAM preprocessing is unavailable on native Windows because the supported CPython 2.7 Windows environment has no compatible pysam distribution.
- **Packaging**: The package specification declares `'pysam; sys_platform != "win32"'` as an environment marker, allowing standard installation on Windows without dependency conflicts or custom shims.

This Python-2.7 distribution is frozen; the Python-3 line
(`msbwt-modern3`) is the current, preferred installation route (see the
top of this page).

## Step 1 — bootstrap the pinned environment

The distribution is not published on PyPI; you install it from the built
artifacts.  First create a fresh, isolated Python-2.7 environment with
the hash-verified bootstrap script:

```bash
bash packages/msbwt-modern2/environment/bootstrap-modern2.sh \
  --micromamba /absolute/path/to/micromamba-2.8.1 \
  --prefix /new/absolute/prefix
```

The script downloads and hash-verifies every conda artifact and wheel it
installs (locks are in `packages/msbwt-modern2/environment/locks/`).

## Step 2 — install the artifacts

With the release artifacts built (see the release notes in the main
repository), install with `--no-deps` into the pinned environment:

```bash
<prefix>/bin/pip install --no-deps msbwt_modern2-0.3.0-cp27-cp27mu-linux_x86_64.whl
# or, from the source distribution (compiles the extensions in the pinned environment):
<prefix>/bin/pip install --no-deps msbwt-modern2-0.3.0.tar.gz
```

The wheel is specific to the Python-2.7/Linux x86-64 profile
(`cp27mu`); it is not a universal wheel.  The sdist contains the `MUS`
sources (including the enhanced modules), all `MUSCython`
`.pyx`/`.pxd` sources, the committed Cython-3.0.12-generated `.c`, the
`msbwt` script, the `tools/` CLI package, and README/LICENSE/AUTHORS.

## Step 3 — verify

```bash
<prefix>/bin/msbwt -V
# -> msbwt 0.3.0 in MSBWT 0.3.0
<prefix>/bin/python -c "import MUS, MUSCython; print(MUS.__file__)"
<prefix>/bin/msbwt-bwt-tags --help
```

## Building from source

```bash
bash packages/msbwt-modern2/environment/build-modern2.sh \
  --prefix /absolute/prefix --source /absolute/packages/msbwt-modern2
```

The release artifacts themselves are built with:

```bash
python setup.py sdist
python setup.py bdist_wheel
```

## Notes

- The original Python-2/Cython-0.x source tree at the repository root
  (`MUS/`, `MUSCython/`, root `setup.py`) is kept for oracle/reference
  work only and is not a normal installation target — use
  `packages/msbwt-modern2/`.
- Enhanced console scripts are installed as conventional entry points;
  each supports `--help`.
