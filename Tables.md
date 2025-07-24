# 📊 Geospatial Performance Benchmark

This document tracks the performance and characteristics of different geospatial software stacks for the use cases defined in the project.

### Use Case 1: Data Ingestion
**Goal:** To measure the one-time cost of preparing OSM data (`.pbf`) for analysis, either by loading it into a database or by creating a smaller subset.

| Operation Performed | Technology | Test Dataset | Key Metrics | Notes / Qualitative Observations |
| :--- | :--- | :--- | :--- | :--- |
| Load entire `.pbf` into a database | `PostGIS + osm2pgsql` | `italy-latest.osm.pbf` | • **Import Time:** ~1840s (~31 min)<br>• **Disk Space:** 19 GB | *Represents the high upfront cost to create a fully indexed, queryable database. Ideal for many subsequent, fast queries.*|
| Extract a regional `.pbf` from a national `.pbf` | `osmium-tool` | `italy-latest.osm.pbf` | • **Execution Time:** ~21s | *Represents the cost of creating a smaller, more manageable file for file-based workflows. A pre-processing step for tools like PyOsmium.* |

*(Note: For file-based tools like QuackOSM, the "ingestion" and "filtering" steps happen simultaneously and their performance is measured in Use Case 2).*

<br>

### Use Case 2: Data Filtering and Extraction
**Goal:** To measure the efficiency of extracting a specific subset of data (buildings in Milan) from a larger source, analyzing the impact of system caches.

| Operation Performed | Technology | Run Type | Test Dataset | Key Metrics | Notes / Qualitative Observations |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Extract buildings from `.pbf` and save to `.geoparquet` | **`DuckDB + QuackOSM`** | Cold Start | `italy-latest.osm.pbf` | • **Execution Time:** ~1.34s <br> • **Output:** 6.97 MB | *Performance is **I/O-bound**. This time reflects a true first-time run, limited by reading the large PBF from disk.* |
| Extract buildings from `.pbf` and save to `.geoparquet` | **`DuckDB + QuackOSM`**| Hot Cache Avg. | `italy-latest.osm.pbf` | • **Execution Time:** ~0.22s <br> • **Runs:** 99 | *Pure in-memory performance. The **~6x speedup** is due to the Operating System's file cache, proving the bottleneck is disk I/O, not CPU.* |
| Extract buildings from database | **`PostGIS`** | Cold Start | `planet_osm_polygon` table | • **Execution Time:** ~1.10s | *Represents a first-time query, limited by reading data pages and indexes from disk into PostgreSQL's internal cache.* |
| Extract buildings from database| **`PostGIS`**| Hot Cache Avg. | `planet_osm_polygon` table | • **Execution Time:** ~0.40s <br> • **Runs:** 99 | *Pure database query performance. The **~2.75x speedup** is due to the database's internal caching mechanism.* |
| Read `.pbf`, build GeoDataFrame and filter by area | **`PyOsmium + GeoPandas`** | Cold Start | `lombardy-latest.osm.pbf` | • **Execution Time:** ~358.9s <br> • **Output:** 7.61 MB | *Performance is heavily **CPU-bound**. This time reflects the high computational cost of the two-pass parsing and geometry construction in Python.* |
| Read `.pbf`, build GeoDataFrame and filter by area | **`PyOsmium + GeoPandas`**| Hot Cache Avg. | `lombardy-latest.osm.pbf` | • **Execution Time:** ~360.1s <br> • **Runs:** 49 | *Nearly identical to the cold start, confirming the bottleneck is CPU processing, not disk I/O. The OS cache provides minimal benefit.* |

<br>

### Use Case 3: Single Table Analysis (Geometric Properties)
**Goal:** Evaluate performance on calculations that do not require joins, but operate on geometries.

| Operation Performed | Technology | Test Dataset | Key Metrics | Notes / Qualitative Observations |
| :--- | :--- | :--- | :--- | :--- |
| 10 different geometric analysis operations | `DuckDB Spatial` | `milan_buildings_...geoparquet` | • **Execution Times:** Ranged from ~0.03s to ~2.4s | *Excellent performance overall. Operations requiring transformation and aggregation on all geometries (e.g., Average Area, Total Buffered Area) are the most expensive (~2s).* |
| (Selected Operations) | `PostGIS` | `pinerolo/milan/rome_buildings` | • Query Time (s) | Test TODO |
| (Selected Operations) | `GeoPandas` | `pinerolo/milan/rome_buildings` | • Execution Time (s) | Test TODO |

<br>

### Use Case 4: Complex Spatial Join
**Goal:** To test performance on computationally intensive join operations on large datasets.

| Operation Performed | Technology | Test Dataset | Key Metrics | Notes / Qualitative Observations |
| :--- | :--- | :--- | :--- | :--- |
| (Selected Operations) | `DuckDB Spatial` | `pinerolo/milan/rome` datasets | • Query Time (s) | Test TODO |
| (Selected Operations) | `PostGIS` | `pinerolo/milan/rome` datasets | • Query Time (s) | Test TODO |
| (Selected Operations) | `GeoPandas` | `pinerolo/milan/rome` datasets | • Execution Time (s) | Test TODO |

<br>

## Appendix: Benchmarks on NON-OSM Data Formats

This section will track the performance of the core technologies on standard geospatial data formats, without the complexity of OSM-specific parsing libraries.

### Pure Vector Data (Shapefile)
**Goal:** To measure ingestion and filtering performance on a standard Shapefile dataset, analyzing the impact of system caches.

#### Use Case 1: Ingestion

| Operation Performed | Technology | Run Type | Test Dataset | Key Metrics | Notes / Qualitative Observations |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Read Shapefile using ST_Read | `DuckDB Spatial` | Cold Start | `Com01012025_WGS84.shp`| • **Execution Time:** ~0.44s | *Found 7896 features. Very fast initial read from disk.* |
| Read Shapefile using ST_Read | `DuckDB Spatial` | Hot Cache Avg. | `Com01012025_WGS84.shp`| • **Execution Time:** ~0.33s <br> • **Runs:** 99 | *The OS file cache provides a noticeable, but smaller (~1.3x), speedup.* |
| Load Shapefile into database | `PostGIS + shp2pgsql` | / | `Com01012025_WGS84.shp`| • **Execution Time:** ~21s | *Represents the one-time cost of manual ingestion via CLI. Significantly slower due to DB overhead.* |
| Read Shapefile into GeoDataFrame | `GeoPandas` | Cold Start | `Com01012025_WGS84.shp` | • **Execution Time:** ~0.83s | *Found 7896 features. Performance reflects reading the file from disk.* |
| Read Shapefile into GeoDataFrame | `GeoPandas` | Hot Cache Avg. | `Com01012025_WGS84.shp` | • **Execution Time:** ~0.34s <br> • **Runs:** 99 | *The ~2.4x speedup is due to the OS file cache.* |

<br>

#### Use Case 2: Filtering

| Operation Performed | Technology | Run Type | Test Dataset | Key Metrics | Notes / Qualitative Observations |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Filter table by attribute | `DuckDB Spatial` | Cold Start | `Com01012025_WGS84.shp` | • **Execution Time:** ~0.020s <br> • **Output:** 12.57 MB | *Filtered to 1180 features. Very fast in-memory query.* |
| Filter table by attribute | `DuckDB Spatial` | Hot Cache Avg. | `Com01012025_WGS84.shp` | • **Execution Time:** ~0.019s <br> • **Runs:** 99 | *CPU-bound, with minimal difference between cold and hot runs.* |
| Filter table by attribute | `PostGIS` | Cold Start | `comuni_istat` table | • **Execution Time:** ~0.22s | *Found 1180 features. Represents a query where data is read from disk into the DB cache.* |
| Filter table by attribute | `PostGIS` | Hot Cache Avg. | `comuni_istat` table | • **Execution Time:** ~0.075s <br> • **Runs:** 99 | *The ~2.9x speedup is due to PostgreSQL's internal caching mechanism.* |
| Filter GeoDataFrame by attribute | `GeoPandas` | Cold Start | `Com01012025_WGS84.shp` | • **Execution Time:** ~0.0010s <br> • **Output:** 12.58 MB | *Filtered to 1180 features. In-memory operation is extremely fast.* |
| Filter GeoDataFrame by attribute | `GeoPandas` | Hot Cache Avg. | `Com01012025_WGS84.shp` | • **Execution Time:** ~0.0009s <br> • **Runs:** 99 | *Negligible difference from cold start, confirming the operation is CPU-bound.* |

<br>

### Raster Data (GeoTIFF)
**Goal:** To measure ingestion and analysis performance on a standard raster dataset.

| Operation Performed | Technology | Test Dataset | Key Metrics | Notes / Qualitative Observations |
| :--- | :--- | :--- | :--- | :--- |
| Ingestion | `DuckDB Spatial` | `w49540_s10.tif` | • **Execution Time:** N/A | *DuckDB does not currently offer native, direct support for reading GeoTIFF files. The benchmark for this technology is therefore skipped.* |
| Ingestion | `PostGIS + raster2pgsql` | `w49540_s10.tif` | • **Execution Time:** ~11.1s | *Represents the full one-time cost of using the `raster2pgsql` CLI tool to create a table, load pixel data, and build spatial indexes.* |
| Ingestion | `Python (Rasterio)` | `w49540_s10.tif` | • **Execution Time:** ~0.066s | *Extremely fast operation that only reads file metadata (CRS, bounds, dimensions), without loading the actual pixel data into memory.* |
| Filtering | `DuckDB Spatial` | `w49540_s10.tif` | • **Execution Time:** N/A | *Skipped for the same reason as ingestion.* |
| Filtering | `PostGIS` | `dem_table` table | • **Execution Time:** ~0.160s | *Measures the server-side query time using `ST_Clip` on a pre-loaded raster table.* |
| Filtering | `Python (Rasterio)` | `w49540_s10.tif` | • **Execution Time:** ~0.138s | *Measures the time for the client-side `rasterio.mask.mask` function. Performance is excellent and comparable to `PostGIS`.* |