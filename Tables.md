# 📊 Geospatial Performance Benchmark

This document tracks the performance and characteristics of different geospatial software stacks for the use cases defined in the project.

### Use Case 1: Data Ingestion
**Goal:** To measure the one-time cost of preparing OSM data (`.pbf`) for analysis, either by loading it into a database or by creating a smaller subset.

| Operation Performed | Technology | Test Dataset | Key Metrics | Notes / Qualitative Observations |
| :--- | :--- | :--- | :--- | :--- |
| Load entire `.pbf` into a database | `PostGIS + osm2pgsql` | `italy-latest.osm.pbf` | • **Import Time:** ~1840s (~31 min)<br>• **Disk Space:** 19 GB | *Represents the high upfront cost to create a fully indexed, queryable database. Ideal for many subsequent, fast queries.*|
| Extract a regional `.pbf` from a national `.pbf` | `osmium-tool` | `italy-latest.osm.pbf` | • **Execution Time:** ~21s | *Represents the cost of creating a smaller, more manageable file for file-based workflows. A pre-processing step for tools like PyOsmium.* |

*(Note: For file-based tools like QuackOSM, the "ingestion" and "filtering" steps happen simultaneously and their performance is measured in Use Case 2)*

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
**Goal:** Evaluate performance on calculations that do not require joins, but operate on geometries, scaling across different data sizes.

| Operation Performed | Technology | Run Type | Test Dataset | Key Metrics | Notes / Qualitative Observations |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **3.1.** Top 10 Largest Areas (Pinerolo) | `DuckDB Spatial` | Cold Start | `pinerolo_buildings.geoparquet` | • **Execution Time:** ~0.028s | *Found **10 results**. Minimal time difference from hot run.* |
| **3.1.** Top 10 Largest Areas (Pinerolo) | `DuckDB Spatial` | Hot Cache Avg. | `pinerolo_buildings.geoparquet` | • **Execution Time:** ~0.014s <br> • **Runs:** 99 | *The **~2x speedup** on the small dataset suggests a file metadata caching benefit.* |
| **3.2.** Total Buffered Area (Pinerolo) | `DuckDB Spatial` | Cold Start | `pinerolo_buildings.geoparquet` | • **Execution Time:** ~0.117s | *Calculated total area. Performance is **CPU-bound**.* |
| **3.2.** Total Buffered Area (Pinerolo) | `DuckDB Spatial` | Hot Cache Avg. | `pinerolo_buildings.geoparquet` | • **Execution Time:** ~0.115s <br> • **Runs:** 99 | *Negligible difference from cold start, confirming the bottleneck is the `ST_Buffer` computation.* |
| **3.3.** Restaurants NOT near Bus Stops (Pinerolo) | `DuckDB Spatial` | Cold Start | `pinerolo_restaurants.geoparquet` and `pinerolo_bus_stops.geoparquet` | • **Execution Time:** ~0.025s | *Found **16 results**. Spatial anti-join operation.* |
| **3.3.** Restaurants NOT near Bus Stops (Pinerolo) | `DuckDB Spatial` | Hot Cache Avg. | `pinerolo_restaurants.geoparquet` and `pinerolo_bus_stops.geoparquet` | • **Execution Time:** ~0.007s <br> • **Runs:** 99 | *The **~3.5x speedup** on this small join is likely due to caching of the smaller input files.* |
| **3.1.** Top 10 Largest Areas (Milan) | `DuckDB Spatial` | Cold Start | `milan_buildings.geoparquet` | • **Execution Time:** ~0.196s | *Found **10 results**. Operation is now **CPU-bound** on a larger dataset.* |
| **3.1.** Top 10 Largest Areas (Milan) | `DuckDB Spatial` | Hot Cache Avg. | `milan_buildings.geoparquet` | • **Execution Time:** ~0.189s <br> • **Runs:** 99 | *Minimal speedup, as the `ST_Area` calculation on all geometries is the dominant cost.* |
| **3.2.** Total Buffered Area (Milan) | `DuckDB Spatial` | Cold Start | `milan_buildings.geoparquet` | • **Execution Time:** ~1.98s | *Calculated total area. Time scales linearly with the number of features.* |
| **3.2.** Total Buffered Area (Milan) | `DuckDB Spatial` | Hot Cache Avg. | `milan_buildings.geoparquet` | • **Execution Time:** ~1.99s <br> • **Runs:** 99 | *Performance is consistently **CPU-bound**, with no benefit from caching.* |
| **3.3.** Restaurants NOT near Bus Stops (Milan) | `DuckDB Spatial` | Cold Start | `milan_restaurants.geoparquet` and `milan_bus_stops.geoparquet` | • **Execution Time:** ~5.27s | *Found **2384 results**. The spatial join is significantly more expensive on this dataset.* |
| **3.3.** Restaurants NOT near Bus Stops (Milan) | `DuckDB Spatial` | Hot Cache Avg. | `milan_restaurants.geoparquet` and `milan_bus_stops.geoparquet` | • **Execution Time:** ~5.11s <br> • **Runs:** 99 | *Very little caching benefit, confirming the operation is **CPU-bound**.* |
| **3.1.** Top 10 Largest Areas (Rome) | `DuckDB Spatial` | Cold Start | `rome_buildings.geoparquet` | • **Execution Time:** ~0.56s | *Found **10 results**. The performance scales predictably.* |
| **3.1.** Top 10 Largest Areas (Rome) | `DuckDB Spatial` | Hot Cache Avg. | `rome_buildings.geoparquet` | • **Execution Time:** ~0.54s <br> • **Runs:** 99 | *Still **CPU-bound** on the largest dataset.* |
| **3.2.** Total Buffered Area (Rome) | `DuckDB Spatial` | Cold Start | `rome_buildings.geoparquet` | • **Execution Time:** ~6.08s | *Calculated total area. The most expensive single-table operation.* |
| **3.2.** Total Buffered Area (Rome) | `DuckDB Spatial` | Hot Cache Avg. | `rome_buildings.geoparquet` | • **Execution Time:** ~6.27s <br> • **Runs:** 99 | *Performance remains stable, confirming it is **CPU-bound**.* |
| **3.3.** Restaurants NOT near Bus Stops (Rome) | `DuckDB Spatial` | Cold Start | `rome_restaurants.geoparquet` and `rome_bus_stops.geoparquet` | • **Execution Time:** ~22.9s | *Found **2562 results**. By far the most computationally intensive query.* |
| **3.3.** Restaurants NOT near Bus Stops (Rome) | `DuckDB Spatial` | Hot Cache Avg. | `rome_restaurants.geoparquet` and `rome_bus_stops.geoparquet` | • **Execution Time:** ~17.2s <br> • **Runs:** 99 | *A minor speedup (**~1.3x**) is observed, but the operation remains heavily **CPU-bound**.* |
| (Selected Operations) | `PostGIS` | - | `pinerolo/milan/rome` datasets | • Query Time (s) | Test TODO |
| (Selected Operations) | `GeoPandas` | - | `pinerolo/milan/rome` datasets | • Execution Time (s) | Test TODO |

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
| Read Shapefile using ST_Read | `DuckDB Spatial` | Cold Start | `Com01012025_WGS84.shp`| • **Execution Time:** ~0.44s | *Found Execution **7896 features**. Very fast initial read from disk.* |
| Read Shapefile using ST_Read | `DuckDB Spatial` | Hot Cache Avg. | `Com01012025_WGS84.shp`| • **Execution Time:** ~0.33s <br> • **Runs:** 99 | *The OS file cache provides a noticeable, but smaller (**~1.3x**), speedup.* |
| Load Shapefile into database | `PostGIS + shp2pgsql` | // | `Com01012025_WGS84.shp`| • **Execution Time:** ~21s | *Represents the one-time cost of manual ingestion via CLI. Significantly slower due to database overhead.* |
| Read Shapefile into GeoDataFrame | `GeoPandas` | Cold Start | `Com01012025_WGS84.shp` | • **Execution Time:** ~0.83s | *Found **7896 features**. Performance reflects reading the file from disk.* |
| Read Shapefile into GeoDataFrame | `GeoPandas` | Hot Cache Avg. | `Com01012025_WGS84.shp` | • **Execution Time:** ~0.34s <br> • **Runs:** 99 | *The **~2.4x speedup** is due to the OS file cache.* |

<br>

#### Use Case 2: Filtering

| Operation Performed | Technology | Run Type | Test Dataset | Key Metrics | Notes / Qualitative Observations |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Filter table by attribute | `DuckDB Spatial` | Cold Start | `Com01012025_WGS84.shp` | • **Execution Time:** ~0.020s <br> • **Output:** 12.57 MB | *Filtered to **1180 features**. Very fast in-memory query.* |
| Filter table by attribute | `DuckDB Spatial` | Hot Cache Avg. | `Com01012025_WGS84.shp` | • **Execution Time:** ~0.019s <br> • **Runs:** 99 | ***CPU-bound**, with minimal difference between cold and hot runs.* |
| Filter table by attribute | `PostGIS` | Cold Start | `comuni_istat` table | • **Execution Time:** ~0.22s | *Found **1180 features**. Represents a query where data is read from disk into the database cache.* |
| Filter table by attribute | `PostGIS` | Hot Cache Avg. | `comuni_istat` table | • **Execution Time:** ~0.075s <br> • **Runs:** 99 | *The **~2.9x speedup** is due to PostgreSQL's internal caching mechanism.* |
| Filter GeoDataFrame by attribute | `GeoPandas` | Cold Start | `Com01012025_WGS84.shp` | • **Execution Time:** ~0.0010s <br> • **Output:** 12.58 MB | *Filtered to **1180 features**. In-memory operation is extremely fast.* |
| Filter GeoDataFrame by attribute | `GeoPandas` | Hot Cache Avg. | `Com01012025_WGS84.shp` | • **Execution Time:** ~0.0009s <br> • **Runs:** 99 | *Negligible difference from cold start, confirming the operation is **CPU-bound**.* |

<br>

### Raster Data (GeoTIFF)
**Goal:** To measure ingestion and filtering performance on a large-scale raster dataset (GHS-POP), analyzing the impact of system caches and comparing file-based vs database approaches.

#### Use Case 1: Ingestion

| Operation Performed | Technology | Run Type | Test Dataset | Key Metrics | Notes / Qualitative Observations |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Open GeoTIFF file | `DuckDB Spatial` | N/A | `GHS_POP_ITALY_100m.tif` | • **Execution Time:** N/A | *Technology does not support native raster operations.* |
| Load Raster into database | `PostGIS + raster2pgsql` | // | `GHS_POP_ITALY_100m.tif` | • **Execution Time:** ~370s (~6.2 min) | *One-time cost for manual ingestion via CLI. Includes table creation, tiling, and indexing of the entire Italy raster.* |
| Open GeoTIFF file | `Python (rioxarray)` | Cold Start | `GHS_POP_ITALY_100m.tif` | • **Execution Time:** ~0.15s | *Measures the time to read file metadata from disk.* |
| Open GeoTIFF file | `Python (rioxarray)` | Hot Cache Avg. | `GHS_POP_ITALY_100m.tif` | • **Execution Time:** ~0.03s <br> • **Runs:** 99 | *The **~5.7x speedup** is due to the OS file caching of the file headers.* |

<br>

#### Use Case 2: Filtering

| Operation Performed | Technology | Run Type | Test Dataset | Key Metrics | Notes / Qualitative Observations |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Clip raster to Milan | `DuckDB Spatial` | N/A | `GHS_POP_ITALY_100m.tif` | • **Execution Time:** N/A | *Technology does not support native raster operations.* |
| Clip raster to Milan | `PostGIS` | Cold Start | `ghs_population` table| • **Execution Time:** ~8.12s | *Found **1,256,044** people. The query is computationally expensive.* |
| Clip raster to Milan | `PostGIS` | Hot Cache Avg. | `ghs_population` table| • **Execution Time:** ~7.40s <br> • **Runs:** 99 | *The minimal speedup confirms the operation is **CPU-bound** (raster processing) rather than I/O-bound.* |
| Clip raster to Milan | `Python (rioxarray)`| Cold Start | `GHS_POP_ITALY_100m.tif` | • **Execution Time:** ~7.57s <br> • **Output:** 0.08 MB | *Found **1,256,044** people. Performance is highly competitive with PostGIS.* |
| Clip raster to Milan | `Python (rioxarray)`| Hot Cache Avg. | `GHS_POP_ITALY_100m.tif` | • **Execution Time:** ~7.91s <br> • **Runs:** 99 | *Performance is nearly identical to the cold start, definitively proving the operation is **CPU-bound**.* |

*(Note: `GHS_POP_ITALY_100m.tif` is a TIF file generated using the GDAL merging tool via CLI, the dataset downloaded from Copernicus are the for 4 that contains every part of Italy.)*