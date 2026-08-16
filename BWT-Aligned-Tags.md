# BWT-Aligned Tags

A **BWT-aligned tag** is an arbitrary array with exactly one value per
BWT row.  Row alignment matters because a query's FM interval is a
contiguous range of rows — so tag values on matching rows are a direct
slice of the tag array.

## What a tag is

```text
BWT rows:       0     1     2     3     ...   N-1
tag array:    [ 12 | 443 | 12 |  87 |  ...  | 19 ]
                ^---- a query interval [2, 4) slices values 12, 87
```

Tags can hold read positions, bins, annotations, or any other
row-aligned quantity, as long as the dtype is a supported primitive
(e.g. `uint8`, `uint32`, `int64`, `float64`).

## Persisted files

```text
bwt_tags.json            tag registry (names, dtypes, shapes, BWT binding)
bwt_tags/tag_<hash>.npy  one file per tag (hash-named by content)
```

The registry is digest-bound to the BWT it annotates, so a stale or
foreign tag file is rejected on load.

## Lifecycle

Tags survive the supported operations:

- **attach** — on a standalone BWT or a merged index;
- **merge** — tags on the inputs are merged using the same interleave
  bits as the BWT (stable interleave merge), so each value stays on its
  row;
- **remove sources** — tag rows are masked to the surviving rows;
- **query** — `tagValues` returns the values on the rows matching a
  pattern, with optional source/subset/group filtering.

A one-sided merge (tag on one input only) is **rejected before the BWT
merge** unless an explicit `missing_value` policy is provided.

## Example

Attach a per-row annotation to a standalone BWT:

```python
import numpy as np
from MUS.BWTTags import attach_tag, BWTTagStore

# one value per BWT row
values = np.arange(bwt_rows, dtype=np.uint32)

attach_tag("data/sample00", "read_pos", values,
           description="position of each row's rotation in its read")

store = BWTTagStore("data/sample00")
store.list_tags()          # -> ["read_pos"]
store.array("read_pos")    # -> the tag array
```

Query tag values on a merged index:

```python
wrapped.tagValues("ACGT", "read_pos")
# -> {"tag": "read_pos", "merged_interval": (low, high),
#     "value_count": high - low, "values": array([...]), ...}
```

Retrofit a merged tag from standalone leaf-aligned arrays without
re-merging the BWT:

```bash
msbwt-bwt-tags retrofit \
    --input data/merged10 \
    --name read_pos \
    --source sample00=sample00_read_pos.npy \
    --source sample01=sample01_read_pos.npy
```

## Command line

```bash
msbwt-bwt-tags list --input data/merged10
msbwt-bwt-tags validate --input data/merged10
msbwt-bwt-tags attach --input data/merged10 --name quality_bin \
    --array quality_bin.npy --description "quality bin per BWT row"
msbwt-bwt-tags remove --input data/merged10 --name read_pos
```

## The main specialized use

The **lossless FASTQ quality sidecar** is implemented as a reserved tag
(`fastq_quality_ascii`) with special semantics — see
[Lossless FASTQ Quality Sidecar](Lossless-FASTQ-Quality-Sidecar).
