# 📊 Geospatial Performance Benchmark

This document tracks the performance and characteristics of different geospatial software stacks for the use cases defined in the project.

### Use Case 1: Data Ingestion
**Goal:** To measure the one-time cost of preparing OSM data (`.pbf`) for analysis, either by loading it into a database or by creating a smaller subset.

| Operation Performed | Technology | Test Dataset | Key Metrics | Notes / Qualitative Observations |
| :--- | :--- | :--- | :--- | :--- |
| Load entire `.pbf` into a database | `osm2pgsql + PostGIS` | `italy-latest.osm.pbf` | • **Import Time:** ~1840s (~31 min)<br>• **Disk Space:** 19 GB | *Represents the high upfront cost to create a fully indexed, queryable database. Ideal for many subsequent, fast queries.*|
| Extract a regional `.pbf` from a national `.pbf` | `osmium-tool` | `italy-latest.osm.pbf -> lombardy.geojson -> lombardy-latest.osm.pbf` | • **Execution Time:** ~21s | *Represents the cost of creating a smaller, more manageable file for file-based workflows. A pre-processing step for tools like PyOsmium.* |

*(Note: For file-based tools like QuackOSM, the "ingestion" and "filtering" steps happen simultaneously and their performance is measured in Use Case 2).*

<br>

### Use Case 2: Data Filtering and Extraction
**Goal:** To measure the efficiency of extracting a specific subset of data from a larger source.

| Operation Performed | Technology | Test Dataset | Key Metrics | Notes / Qualitative Observations |
| :--- | :--- | :--- | :--- | :--- |
| Extract buildings from `.pbf` and save to `.geoparquet` | `DuckDB + QuackOSM` | `italy-latest.osm.pbf` (filtered on Milan) | • **Execution Time:** ~349s<br>• **Output Size:** 6.97 MB | *Self-contained workflow. Handles MemoryErrors gracefully. Final building count for Milan: **62,133**.* |
| Extract buildings from DB | `PostGIS` | `planet_osm_polygon` table (query on Milan) | • **Query Time:** ~0.4s | *Extremely fast due to pre-existing spatial indexes created during the Use Case 1 ingestion phase. Final building count for Milan: **62,127**.*|
| Read `.pbf`, build GeoDataFrame, and filter by area | `PyOsmium + GeoPandas` | `lombardy-latest.osm.pbf` (filtered on Milan) | • **Execution Time:** ~316s<br>• **Memory Usage:** Very High | *Pure Python approach. Final building count for Milan: **62,015**. The result is now consistent after implementing an advanced handler that processes complex `relations` (multipolygons).* |

<br>

### Use Case 3: Single Table Analysis (Geometric Properties)
**Goal:** Evaluate performance on calculations that do not require joins, but operate on geometries.

| Operation Performed | Technology | Test Dataset | Key Metrics | Notes / Qualitative Observations |
| :--- | :--- | :--- | :--- | :--- |
| 10 different geometric analysis operations | `DuckDB Spatial` | `milan_buildings_...geoparquet` | • **Execution Times:** Ranged from ~0.03s to ~2.4s | *Excellent performance overall. Operations requiring transformation and aggregation on all geometries (e.g., Average Area, Total Buffered Area) are the most expensive (~2s). Simpler filters or calculations are significantly faster (<0.2s). The query optimizer also intelligently skips unnecessary calculations (e.g., Simplify), resulting in near-instant times.* |
| 10 different geometric analysis operations | `PostGIS` | `planet_osm_polygon` table (filtered on Milan) | • Query Time (s) | Test TODO |
| 10 different geometric analysis operations | `GeoPandas` | `milan_buildings_...geoparquet` | • Execution Time (s)<br>• Memory Usage (MB) | Test TODO |

<br>

### Use Case 4: Complex Spatial Join
**Goal:** To test performance on computationally intensive join operations on large datasets.

| Operation Performed | Technology | Test Dataset | Key Metrics | Notes / Qualitative Observations |
| :--- | :--- | :--- | :--- | :--- |
| Count buildings within 20m of main roads | `DuckDB Spatial` | `rome_roads.parquet`<br>`rome_buildings.parquet` | • Query Time (s)<br>• Result Correctness | Test TODO |
| Count buildings within 20m of main roads | `PostGIS` | `rome_roads`, `rome_buildings` tables with GiST indexes | • Index Creation Time (s)<br>• Query Time (s) | Test TODO |
| Count buildings within 20m of main roads | `GeoPandas` | `rome_roads.gpkg`<br>`rome_buildings.gpkg` | • Execution Time (s)<br>• Memory Usage (MB) | Test TODO |

<br>

## Appendix: Benchmarks on NON-OSM Data Formats

This section will track the performance of the core technologies on standard geospatial data formats, without the complexity of OSM-specific parsing libraries.

### Pure Vector Data (Shapefile)
**Goal:** To measure ingestion and filtering performance on a standard Shapefile dataset.

| Operation Performed | Technology | Test Dataset | Key Metrics | Notes / Qualitative Observations |
| :--- | :--- | :--- | :--- | :--- |
| Ingestion | `DuckDB Spatial` | `Com01012025_WGS84.shp` | • **Execution Time:** ~0.399s | *Excellent performance using `ST_Read` to load the data into an in-memory table.* |
| Ingestion | `PostGIS + shp2pgsql` | `Com01012025_WGS84.shp` | • **Execution Time:** ~21s | *Significantly slower than file-based methods due to the overhead of creating a database table, indexes, and writing to disk.* |
| Ingestion | `GeoPandas` | `Com01012025_WGS84.shp` | • **Execution Time:** ~0.462s | *Very fast loading of the entire Shapefile into an in-memory GeoDataFrame.* |
| Filtering | `DuckDB Spatial` | In-memory Table | • **Execution Time:** ~0.027s<br>• **Output Size:** 12.57 MB | *Very fast, but slightly slower than the pure in-memory Pandas filter.* |
| Filtering | `PostGIS` | `comuni_istat` table | • **Execution Time:** ~0.099s | *Fast, but the slowest of the three due to the client-server communication overhead for a simple query.* |
| Filtering | `GeoPandas` | In-memory GeoDataFrame | • **Execution Time:** ~0.001s<br>• **Output Size:** 12.58 MB | *Extremely fast. Filtering an in-memory DataFrame by an attribute is a highly optimized operation.* |

<br>

### Raster Data (GeoTIFF)
**Goal:** To measure ingestion and analysis performance on a standard raster dataset.

| Operation Performed | Technology | Test Dataset | Key Metrics | Notes / Qualitative Observations |
| :--- | :--- | :--- | :--- | :--- |
| Ingestion | `DuckDB Spatial` | `w49540_s10.tif` | • **Execution Time:** N/A | *DuckDB does not currently offer native, direct support for reading GeoTIFF files. This capability is planned for future releases. The benchmark for this technology is therefore skipped.* |
| Ingestion | `PostGIS + raster2pgsql` | `w49540_s10.tif` | • **Execution Time:** ~11.1s | *Represents the full one-time cost of using the `raster2pgsql` CLI tool to create a table, load pixel data, and build spatial indexes. This makes the data ready for fast server-side queries.* |
| Ingestion | `rasterio (Pure Python)` | `w49540_s10.tif` | • **Execution Time:** ~0.066s | *Extremely fast operation that only reads file metadata (CRS, bounds, dimensions) and opens a file handle, without loading the actual pixel data into memory.* |
| Filtering | `DuckDB Spatial` | `w49540_s10.tif` | • **Execution Time:** N/A | *Skipped for the same reason as ingestion. Without native raster support, server-side raster clipping is not possible.* |
| Filtering | `PostGIS` | `dem_table` table | • **Execution Time:** ~0.160s | *Measures the server-side query time using `ST_Clip` on a pre-loaded and indexed raster table. The performance benefits from data locality within the database.* |
| Filtering | `rasterio (Pure Python)` | `w49540_s10.tif` | • **Execution Time:** ~0.138s | *Measures the time for the client-side `rasterio.mask.mask` function. Performance is excellent and comparable to `PostGIS`, but requires loading the necessary data chunks into memory.* |
| Zonal Statistics | `Python Stack (rasterstats)` | Vector Zones + Raster | • **Execution Time:** | Test TODO |
| Zonal Statistics | `PostGIS` | Vector Zones + Raster Table | • **QueryTime:** | Test TODO |

*(Note: DuckDB needs to be explored more to understand how to manage raster data).*
