# Benchmarking and Backend Contract

`MUS.Benchmarking` and `MUS.BackendContract` provide **accounting and
contracts** for an index — they measure and describe, they do not
change.

## What it measures

- **Storage accounting** — layer-by-layer physical bytes and payload
  bytes (`disk_breakdown`), with totals verified against an independent
  raw filesystem byte sum on the project's fixtures.
- **BWT structural statistics** — `N` (rows), run count `r`,
  `r/N`, mean run length, BWT dtype, symbol counts (`bwt_run_metrics`).
- **Auxiliary layers** — bytes attributable to provenance, read
  provenance, tags, quality, and LCP, each counted once.
- **Run-encoding model** — a naive u32 RLE encoding estimate.
- **Query benchmarking** — repeated per-operation timing over patterns,
  with warmup (`benchmark_queries`).
- **Build/operation timing** — construction and merge operation timing
  hooks (`benchmark_build_operation`).
- **Comparison** — side-by-side reports across indexes
  (`compare_reports`).

## Backend contract

`MUS.BackendContract` publishes machine-readable contracts:

```text
contract_document()          the full contract (versions, tiers, capabilities)
inspect_backend(adapter)     what primitives an adapter object actually provides
inspect_framework(msbwt)     which enhanced capabilities a loaded index has
assert_backend_tier(adapter, tier_name)
```

`LegacyBWTAdapter` wraps a legacy BWT object to expose the primitive
backend surface (`count`, intervals, ranks) uniformly.

## Command line

```bash
msbwt-benchmark-index inspect --input data/merged10 --output bench.json
msbwt-benchmark-index compare --index ten=data/merged10 --index seven=data/merged7 \
    --output comparison.json
msbwt-benchmark-index contract --output backend_contract.json
msbwt-benchmark-index query --input data/merged10 --patterns ACGT,ACGTN \
    --source sample07 --repeats 20 --output query.json
```

Python:

```python
from MUS.Benchmarking import inspect_index, full_benchmark_document, disk_breakdown

report = inspect_index("data/merged10")          # full structural + storage report
doc = full_benchmark_document("data/merged10")   # complete document
breakdown = disk_breakdown("data/merged10")      # per-layer accounting
```

## What it does NOT do

> The benchmark/backend-contract layer does not itself implement or
> select a new compressed backend.

- No new compressed format is introduced; the byte and RLE formats are
  the historical ones.
- The naive u32 RLE encoding model reported by the tool is an
  *estimate*: on the toy fixture used by this project's tests it was
  **larger** than the raw BWT payload.  That negative result is
  documented in the Feature-13A milestone evidence — do not present it
  as evidence of a production compression improvement.
- No performance superiority claim is made for any feature in this
  release.

## Related pages

- [Enhanced Features Overview](Enhanced-Features-Overview)
- [Persistent Files and Compatibility](Persistent-Files-and-Compatibility)
