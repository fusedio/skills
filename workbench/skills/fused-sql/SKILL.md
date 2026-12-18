---
name: fused-sql
description: Run DuckDB SQL over parquet in S3 without writing a UDF, with `fused.query_sql` (any query, sources named as quoted `s3://` or `https://` paths), `fused.query_chunks` (SQL over chosen row groups or byte ranges, as table `df`, with `fused.read_footer` to skip footer lookups in a fan-out), and `fused.table.index` / `fused.table.query` (index a folder of parquet once, then read rows by bbox and filters, with optional SQL). Covers the spatial (`ST_*`) and H3 functions, GeoDataFrame results, size and time limits, and which call to pick. Use when asked to count, aggregate, filter, sample or profile parquet in S3, to query a table by bounding box, when `fused.h3.query` needs a filter it has no parameter for, when a canvas widget needs this SQL without Python (the `sql-query` widget), or when code mentions `query_sql`, `query_chunks`, `read_footer` or `fused.table`.
---

# SQL over S3 parquet: `fused.query_sql`, `fused.query_chunks`, `fused.table`

These calls send DuckDB SQL to Fused, which reads only the byte ranges it needs from S3 and returns the result as a DataFrame. They work from any Python session signed in to Fused (a notebook, a script, inside a UDF), and need no UDF, no instance and no local DuckDB. Requires `fused` 2.10 or later.

| You want | Use |
|---|---|
| Any query over parquet files or folders you can name | `fused.query_sql(sql)` |
| A query over row groups or byte ranges you already picked (fan-out over a big file) | `fused.query_chunks(data, sql, footers=None)` |
| Rows of one table inside a bbox and/or matching filters, read many times | `fused.table.index(path)` once, then `fused.table.query(path, bbox, ...)` |
| The same SQL from a canvas widget, with no Python, also on a share link | a `sql-query` widget (see `json-ui-schemas`); its SQL can also read canvas UDFs as `{{udf}}` |
| Rows of an H3 hex dataset by cell, point, bbox or time | `fused.h3.query` (see `fused-h3`); it has no `sql` parameter, so use `query_sql` over the dataset's parquet for other filters |

Every call returns a **GeoDataFrame** when the result has a geometry column and a **DataFrame** otherwise. A query with no rows returns an empty DataFrame **with no columns**, so check `df.empty` before you index columns.

## `fused.query_sql(sql)`

```python
import fused

df = fused.query_sql("""
    SELECT complaint_type, count(*) AS n
    FROM 's3://my-bucket/nyc311/'
    GROUP BY 1 ORDER BY n DESC LIMIT 10
""")
```

- **Name each source as a quoted literal in the SQL**: one file (`'s3://b/data/a.parquet'`), a glob (`'s3://b/data/*.parquet'`, files directly in that folder only), a recursive glob (`'s3://b/data/**/*.parquet'`), or a folder ending in `/`, which reads every parquet file under it. Hive folders (`year=2024/`) become columns. `read_parquet('s3://...')` works as well.
- A quoted `https://` URL is read directly and must be public. A query with no source (`SELECT 1`) runs without reading anything.
- You can only read files your Fused account can read. Each query can address at most 64 GiB of files in total, though only the ranges the query needs are fetched.
- Spatial functions (`ST_Intersects`, `ST_Transform`, `ST_Area`, ...) and the H3 functions (`h3_latlng_to_cell`, `h3_cell_to_parent`, ...) are loaded. Coordinates are x = longitude, y = latitude. Parquet stores geometry as WKB, so wrap it in `ST_GeomFromWKB(geometry)`. A `GEOMETRY` in the result comes back as a GeoDataFrame column.
- The query cannot change DuckDB settings (`SET` fails: the configuration is locked) and cannot `INSTALL`/`LOAD`, `ATTACH`, `COPY ... TO` or read local files. To write a result, return it from a UDF or write the DataFrame yourself.

Profiling a dataset before writing a UDF:

```python
path = "'s3://my-bucket/my-table/'"
fused.query_sql(f"DESCRIBE SELECT * FROM {path}")                    # schema
fused.query_sql(f"SELECT count(*) AS n FROM {path}")                 # row count
fused.query_sql(f"SELECT * FROM {path} USING SAMPLE 100 ROWS")       # sample
fused.query_sql(f"SELECT * FROM parquet_metadata({path}) LIMIT 20")  # row groups
```

## `fused.query_chunks(data, sql, footers=None)`

Reads only the row groups or byte ranges you select. The selected rows from all files are stacked into one table, `df`. All selected files must have the same columns and types.

```python
df = fused.query_chunks(
    [("s3://my-bucket/a.parquet", [0, 1]), ("s3://my-bucket/b.parquet", [2])],
    "SELECT count(*) AS n FROM df",
)
```

A selector is a list of row-group numbers, an HTTP `Range` string (`"bytes=4-63648,1179600-1250000"`, end inclusive), or a list of `(offset, length)` pairs. A byte range must hold whole column chunks: a range that cuts through a column, or holds no complete column, is refused.

Limits per call: 256 files, 4096 row groups, and 1 GiB of selected column chunks. Split bigger work into several calls, e.g. one per worker in a `udf.map()` fan-out.

When the same file is queried many times, read its footer once and pass it along, so each call skips the footer lookup. A `fused.Footer` carries the file's ETag, so a call fails rather than reading a file that changed after the footer was read:

```python
path = "s3://my-bucket/a.parquet"
footer = fused.read_footer(path)   # reads the file's tail with your own credentials
dfs = [
    fused.query_chunks([(path, [rg])], "SELECT avg(value) AS v FROM df", footers={path: footer})
    for rg in range(4)
]
```

`footers` also takes the raw footer `bytes` or a `pyarrow.parquet.FileMetaData`.

## `fused.table`: index once, query by bbox and filters

For a table you read repeatedly by area, index it once. Indexing records where each row group sits and its bounding box (plus value ranges for `columns`), so later queries skip row groups that can't match.

```python
run = fused.table.index("s3://my-bucket/my-table/", columns=["year"])  # returns once the run starts
run.wait().result()                    # one-row summary: files, row_groups, rows, seconds
fused.table.index_status("s3://my-bucket/my-table/")

gdf = fused.table.query(
    "s3://my-bucket/my-table/",
    (-122.5, 37.5, -122.0, 38.0),          # or a shapely geometry / GeoDataFrame
    filters=[["year", ">=", 2020], ["kind", "in", ["a", "b"]]],
    columns=["id", "kind", "geometry"],    # geometry is returned only when listed
    sql="SELECT kind, count(*) AS n FROM df GROUP BY 1",  # optional; df geometry is WKB
)
```

- `index` options: `bbox="auto"` (use the GeoParquet bbox column) or `[xmin, ymin, xmax, ymax]` column names or `None`; `redo=True` re-reads every file; `engine="medium"` for a large folder. Re-running is incremental. Files starting with `_` or `.` are skipped.
- `query` returns a row when its bounding box intersects `bbox`, with its whole geometry. Pass `clip=True` to cut geometries at the box edge. Filter `op`s: `==`, `=`, `!=`, `<`, `<=`, `>`, `>=`, `in`, `not in`. Columns can be dotted struct paths. Use `subpath="2022/"` to read only files under that prefix (a plain string prefix). Use `return_timings=True` to also get per-step milliseconds.
- `fused.table.delete_index(path)` drops the index. The files are untouched.

## Limits and errors

- A request has roughly 50 seconds. A query that runs longer fails with a deadline error. Aggregate or filter in the SQL, narrow the sources, or split the work.
- No result size is fixed, but a query that would exhaust the service's memory or temporary disk fails, and the message says which. Return aggregates, not raw rows, when the input is large.
- A type mismatch between files (same column, different types) fails with a schema-mismatch error. Cast in the SQL, or select files with matching schemas.
- Results larger than about 32 MiB come back through a temporary download link instead of in the response. The SDK follows that link for you.
