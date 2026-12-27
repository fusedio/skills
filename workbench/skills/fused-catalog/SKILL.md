---
name: fused-catalog
description: Read satellite and raster collections in a UDF with `fused.catalog`. `fused.catalog.list()` lists the collections (Harmonized Landsat Sentinel-2 `hls2-s30` and `hls2-l30`, Landsat Collection 2, Sentinel-1 RTC, elevation, land cover and more) with their bands, date ranges, cadence, resolution, cloud mask band and whether they can be read; `fused.catalog.imagery()` reads one over a box, a geometry or a GeoDataFrame of polygons and dates as H3 cells (`output="hex"`), pixel chips (`output="chip"`) or zonal statistics per polygon (`output="stats"`: mean, std, min, max, and the mode and pixel counts of land cover classes or of binned values), with cloud masking, a per-scene cloud limit and day, weekly, biweekly, monthly or yearly composites. Use when a UDF needs Sentinel-2 or Landsat reflectance, NDVI or another band index, a cloud-free composite, a per-field time series, or when code mentions `fused.catalog`.
---

# Reading imagery with `fused.catalog`

`fused.catalog.imagery` returns a DataFrame for a collection, area and dates: no STAC search, no COG reads. Call it inside a UDF. `help(fused.catalog.imagery)` is the full reference.

```python
fused.catalog.imagery(
    collection, bounds, time=None, bands=None, mask_clouds=None, h3_res=None, sql=None, *,
    max_cloud_pct=100, composite=None, reducer=None, every=None, output="hex", stats=None, bins=None, scale=True,
    return_timings=False,
)
```

## Collections

`fused.catalog.list()` has one row per collection: `name` (pass it as `collection`), `title`, `bands`, `time_min`, `time_max`, `cadence` (`sub-daily`, `daily`, `weekly`, `monthly`, `yearly` or `static`), `resolution_m`, `mask_band` (the band `mask_clouds` masks by, null when there is none) and `unreadable_reason` (null when `imagery` can read it). `bands` lists a file that stores several bands per pixel as `<asset>_b1` to `<asset>_bN`. Keep the readable ones with `df[df.unreadable_reason.isna()]`.

- `hls2-s30` (Sentinel-2) and `hls2-l30` (Landsat): 30 m, bands such as `red`, `green`, `blue`, `nir`, `swir1`, `swir2` as int16 reflectance scaled by 10,000 (-9999 no data), plus the `fmask` cloud mask.
- Sentinel-2 L2A reflectance is int16 scaled by 10,000 with -9999 for no data, the same in every scene whatever its processing baseline (the baseline offset is already removed).
- Every band of a scene comes on one pixel grid, its finest band's: a coarser band (Sentinel-2's 20 m bands next to its 10 m ones) is sampled at each pixel centre.
- `goes-east-mcmipc` (16 bands, 2 km) and `goes-east-cmipc` (each band at full resolution): the contiguous US every 5 minutes. `time` needs a start and takes UTC times of day; with an open end it reads up to the newest scan, a few minutes old: `time=("2026-12-26T06:00Z", None)`. `C01` to `C06` have no data at night, except strong heat such as a fire. For a daily value use `composite="day", reducer="median"`, not `every="1d"`, which reads one scan a day. A UDF that reads the latest scans needs `@fused.udf(cache_max_age="5m")`, or it keeps returning its first result.
- Always pass `bands=`: the default is every band of the scenes found, sorted by name, the mask band and view angles included. The result has exactly the bands asked as columns, even when no scene is found. A band of a multi-band file is asked as `"<asset>_b<k>"` (from 1); the asset name alone, or a number the file does not have, is refused with the names to use.
- Elevation, land cover and other rasters read the same way: `fused.catalog.imagery("cop-dem-glo-30", bounds)` returns `hex`, `data`.

## Arguments

- `bounds`: a box `(west, south, east, north)` in EPSG:4326, a shapely geometry or a GeoJSON geometry (at most 100,000 vertices). For several polygons, a GeoDataFrame, GeoSeries, list of shapely geometries or GeoJSON FeatureCollection (at most 4,096): every output then works per polygon. A frame in another CRS is reprojected to EPSG:4326 for the call and returned as given.
- `time`: `"2025"`, `"2025-06"`, `"2025-06-03"`, `"2025-04/2025-09"` or a `(start, end)` pair with `None` for an open end; inclusive. A yearly collection (one map a year dated 1 January, such as `usda-cdl`) gives every year the dates touch: `"2019-06-01/2021-06-01"` reads 2019, 2020 and 2021.
- `mask_clouds`: masks cloud and cloud-shadow pixels by the collection's `mask_band`: `fmask` for HLS (cloud, adjacent to cloud, shadow), `SCL` for Sentinel-2 L2A, `qa_pixel` for Landsat Collection 2, `mask` for ALOS PALSAR (layover, shadowing). `SCL` also masks thin cirrus; snow, water and other collections' cirrus are not masked. A mask coarser than the bands (the 20 m `SCL` under 10 m bands) masks them pixel by pixel. Off by default for hex and chip, on for stats. `mask_clouds=True` on a collection with no `mask_band` is an error; stats reads such a collection unmasked.
- `max_cloud_pct`: drops a scene whose masked pixels are more than this percentage of its pixels with data in the area (each polygon on its own). Default 100 keeps every scene.
- `every`: only the earliest pass over each tile in each step, such as `"30min"`, `"6h"` or `"7d"`, counted from the start of `time`. Not with `max_cloud_pct`.
- `composite` and `reducer`: one value per period instead of per scene (see Composites).
- `sql`: DuckDB over the result (table `df`) before it is returned, e.g. `sql="select system_time_start, avg(nir) nir from df group by 1"`.

## Pick an output

| `output=` | One row per | Use for |
|---|---|---|
| `"hex"` (default) | H3 cell and scene | maps, joins and aggregation on H3 |
| `"chip"` | scene | pixel arrays (numpy) |
| `"stats"` | polygon, with a list per date | per-field time series |

## H3 cells

```python
@fused.udf
def udf(bounds: fused.types.Bounds = [-95.32, 40.68, -95.30, 40.70]):
    df = fused.catalog.imagery(
        "hls2-s30", bounds, time="2025-04/2025-09", bands=["red", "nir"],
        mask_clouds=True, composite="month", reducer="median",
    )
    df["ndvi"] = (df.nir - df.red) / (df.nir + df.red)
    return df
```

- With `composite`: `hex`, `system_time_start` (the 1st of each month here) and float32 bands; about 72k rows for this 2 km box and six months.
- Without: one row per cell and scene, `hex`, the bands as stored (int16) and `system_time_start` (the scene time, only when `time` is given). Masked cells are dropped.
- Each cell takes the pixel under its centre, not an average. `h3_res` defaults to the pixel size (12 for 30 m); a coarser `h3_res=10` samples, so aggregate finer cells to average.

## Pixel chips

```python
@fused.udf
def udf(bounds: fused.types.Bounds = [-95.32, 40.68, -95.30, 40.70]):
    import numpy as np
    chips = fused.catalog.imagery(
        "hls2-s30", bounds, time="2025-06", bands=["red", "nir"],
        output="chip", mask_clouds=True, max_cloud_pct=20,
    )
    row = chips.iloc[0]
    red, nir = (np.frombuffer(row[b], "<i2").reshape(row.h, row.w).astype("f4") for b in ("red", "nir"))
    return np.where(red == -9999, np.nan, (nir - red) / (nir + red))
```

- Columns `id`, `system_time_start`, `tile`, `crs` (the grid's coordinate system: `"EPSG:<code>"` or the PROJ string of a user-defined system, for `pyproj.CRS`; there is no `epsg` column), `geotransform` (GDAL order, in `crs`), `corners` (lon/lat of the top-left, top-right, bottom-right and bottom-left corners, eight floats), `h`, `w`, and one bytes column per band. Masked pixels and pixels outside a geometry are no data (-9999 for reflectance); with masking, scenes with no clear pixel are dropped. Every scene of one tile has the same window, on the grid of its finest band.
- With `composite="all", reducer="median"` (a cloud-free median), the rows are per `system_time_start` and grid and the bands decode with `"<f4"`, NaN for no data.

## Zonal statistics

```python
@fused.udf
def udf(bounds: fused.types.Bounds = [-95.32, 40.68, -95.30, 40.70]):
    return fused.catalog.imagery(
        "hls2-s30", bounds, time="2025-06", bands=["red", "nir"], output="stats", stats=["mean"],
    )
```

A one-row GeoDataFrame: `geometry`, then lists in date order: `system_time_start`, `n_px` (the polygon's pixels) and `<band>_<stat>` (NaN on a date with no clear pixel), in physical units (reflectance from 0 to 1 here; `scale=False` keeps the stored values). Defaults: `composite="day"`, `reducer="median"`, `stats` of `"mean"`, `"std"`, `"min"`, `"max"`; when every band read has classes (land cover, crop type), `reducer="last"` and `stats` of `"mode"`, `"counts"`.

Several polygons, one row each with the caller's columns:

```python
@fused.udf
def udf():
    import geopandas as gpd
    from shapely.geometry import box
    fields = gpd.GeoDataFrame({"field": ["A", "B", "C"]}, geometry=[
        box(-95.3144, 40.6860, -95.3032, 40.6985),
        box(-95.6517, 40.8548, -95.6473, 40.8580),
        box(-95.7258, 40.5847, -95.7164, 40.5936)], crs=4326)
    df = fused.catalog.imagery(
        "hls2-s30", fields, time="2025-06", bands=["red", "nir"],
        output="stats", stats=["mean"], max_cloud_pct=20,
    )
    lists = ["system_time_start", "n_px", "red_mean", "nir_mean"]
    long = df.drop(columns="geometry").explode(lists, ignore_index=True).infer_objects()
    long["ndvi"] = (long.nir_mean - long.red_mean) / (long.nir_mean + long.red_mean)
    return long
```

The `explode` makes one row per field and date.

`"mode"` and `"counts"` count pixel values; `<band>_counts` holds per date a list of `(value, pixels)` pairs, `dict()` makes it a mapping. Land cover classes:

```python
df = fused.catalog.imagery(
    "usda-cdl", fields, time="2021", bands=["cropland"], output="stats",
)
```

Class bands get `stats=["mode", "counts"]` and `reducer="last"` by default (a median can average two codes into one the data does not have), and their codes come back as `int`. A read that mixes in value bands (`esa-worldcover` without `bands=["map"]`) keeps the value defaults. For value bands such as reflectance pass `bins=20` (or `{"red": 20}`): each band gets one bin width for every polygon and date, a power of two in stored units, and each count is keyed by its bin's lower edge. `df.attrs["bin_width"]` gives the widths in the result's units, e.g. `{"red": 0.0128}`.

On a canvas, the `analytics` widget runs this over an upstream node's polygons (`json-ui-schemas`).

## Composites

`composite` reduces the scenes of each period to one value per cell, pixel or polygon. `system_time_start` is a UTC timestamp of the period's start, as Earth Engine's `system:time_start`:

| `composite` | `system_time_start` |
|---|---|
| `"none"` (default for hex and chip) | the scene time |
| `"day"` (default for stats) | midnight UTC |
| `"weekly"` | the ISO week's Monday |
| `"biweekly"` | the first Monday of a pair of ISO weeks (W01 and W02, ...; W53 alone) |
| `"month"` | the 1st |
| `"year"` | 1 January |
| `"all"` | null |

`reducer`: `"first"` (default) or `"last"` take all bands from one scene; `"median"` (stats default; `"last"` for class bands), `"mean"`, `"min"` and `"max"` combine each band. It needs `composite` except with stats. A scene counts only where every requested band is valid. With stats, `"none"` takes per date the scene whose tile holds most of the polygon.

## Gotchas

- `max_cloud_pct` below 100 needs masking: hex and chip raise `ValueError` without `mask_clouds=True`; stats masks by default.
- A scene over `max_cloud_pct` is dropped before any composite. Where HLS tiles overlap, each satellite pass counts once in a composite, from another tile's copy if one was dropped. Without a composite, hex and chip give a row per tile there.
- A period's `system_time_start` can be before the start of `time` (the ISO week of 1 April 2025 starts 31 March); only scenes inside `time` are read.
- Without `time`, hex reads every date and has no `system_time_start` column.
- Several polygons give a GeoDataFrame for every output: one row per polygon, in order, its own columns (a name clash gets `_input`), then each output column as a list. Each must be a Polygon: `explode()` multi-part ones first. `sql` there sees `system_index`, the polygon's position: keep it in the select to get the lists back per polygon; without it the result is one plain DataFrame.
- Rows add up: one per cell per scene. Narrow `time`, use `composite`, or aggregate with `sql=` to stay inside the UDF time limit.
- One call is one request. A call too large for one (over 4,096 polygons, about 6 MB of polygons, or for HLS stats a large area over a long range) is refused before sending, with how many groups, or how long a date range, fits. To split, sort the fields by `hilbert_distance()`, `np.array_split` their positions into that many groups, read each group in its own thread or `udf.map` job, then `pd.concat(parts, ignore_index=True)`: each call resets the index, and rows keep their own columns. 500 fields over two years: 3 groups in threads, 32 s.

## Rebuilding the index

New imagery, except GOES-East's, shows up in `list()` and `imagery()` only after the catalog's index is rebuilt. Only platform administrators can run or read it; anyone else gets an error.

```python
run = fused.catalog.index()        # starts a run and returns at once
run.tail()                         # follow its logs
run.wait().result()                # one row: generation, files, row_groups, rows, reused_files, index_bytes, seconds
fused.catalog.index_status()       # one row: path, status ("indexing" or "ready"), indexing, job_id, generation, files, row_groups, rows, bbox_columns, columns, last_run_finished_at
```

- A rerun is incremental: files unchanged since the last run are not read again. `redo=True` reads every file again.
- `engine="realtime"` or a batch instance type such as `engine="medium"` for a large folder; the server's default otherwise.
- `index_status()` is empty (same columns) when the catalog has never been indexed and no run is in progress; while the first run is in progress, the fields describing the index are None.

To browse collections on a canvas and copy a working call, use the `data-catalog` widget (`json-ui-schemas`).
