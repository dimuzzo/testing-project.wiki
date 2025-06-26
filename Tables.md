# 📊 Geospatial Performance Benchmark

This document tracks the performance and characteristics of different geospatial software stacks for the use cases defined in the project.

### Use Case 1: Ingesting and Filtering Data from OpenStreetMap
**Goal:** To measure the efficiency of transforming raw OSM data (`.pbf`) into a queryable and filtered format.

| Operation Performed | Technology | Test Dataset | Key Metrics | Notes / Qualitative Observations |
| :--- | :--- | :--- | :--- | :--- |
| Extract buildings from `.pbf` and save to `.geoparquet` | `QuackOSM + DuckDB` | `italy-latest.osm.pbf` (Milan Area) | • Execution Time (s): ~349s<br>• Output Size (MB): 6.97 MB | *Native and fast workflow. The library handles `MemoryError` gracefully by retrying.* |
| Load `.pbf` into DB and extract buildings | `osm2pgsql + PostGIS` | `italy-latest.osm.pbf` (Milan Area) | • **Import Time:** ~1840s (~31 min)<br>• **Query Time:** ~0.4s<br>• **Disk Space:** 19GB | *Requires a complex initial setup (DB, osm2pgsql) and a very long one-time import. Subsequent extraction queries are orders of magnitude faster than the file-based approach. Requires careful management of Coordinate Reference Systems (CRS) during queries (e.g., transforming from 4326 to 3857). The final count differs slightly from Quackosm (62127 vs 62133). This is probably due to the more rigorous management of disabled geometries by osm2pgsql during import.*|
| Read `.pbf`, build GeoDataFrame, and filter by area | `PyOsmium + GeoPandas` | `lombardy-latest.osm.pbf` (filtered on Milan) | • **Execution Time:** ~242s (~4 min)<br>• **Memory Usage:** High | *Pure Python approach. Final building count for Milan: **60,273**. The count differs because this method uses `geopandas.clip`, a "cutting" algorithm, unlike the more inclusive "intersects" logic of the other tools.* |

### Use Case 2: Single Table Analysis (Geometric Properties)
**Goal:** Evaluate performance on calculations that do not require joins, but operate on geometries.

| Operation Performed | Technology | Test Dataset | Key Metrics | Notes / Qualitative Observations |
| :--- | :--- | :--- | :--- | :--- |
| Calculate average area and top 10 largest buildings | `DuckDB Spatial` | `milan_buildings_from_italy_pbf.geoparquet` | • **Avg Area Time:** ~0.73s<br>• **Top 10 Time:** ~0.20s | *Extremely fast performance. The query reads only the necessary data columns from the columnar Parquet format, leading to minimal I/O and leveraging DuckDB's vectorized, in-memory engine. The query requires an explicit `ST_Transform` to a metric CRS (e.g., EPSG:32632) to calculate area in square meters. This transformation adds a slight overhead but ensures correct results.* |
| Calculate average area and top 10 largest buildings | `PostGIS` | `planet_osm_polygon` table (filtered on Milan) | • Query Time (s) | Test TODO |
| Calculate average area and top 10 largest buildings | `GeoPandas` | `milan_buildings_from_italy_pbf.geoparquet` | • Execution Time (s)<br>• Memory Usage (MB) | Test TODO  |

### Use Case 3: Complex Spatial Join (Proximity)
**Goal:** To test performance on computationally intensive join operations on large datasets.

| Operation Performed | Technology | Test Dataset | Key Metrics | Notes / Qualitative Observations |
| :--- | :--- | :--- | :--- | :--- |
| Count buildings within 20m of main roads | `DuckDB Spatial` | `rome_roads.parquet`<br>`rome_buildings.parquet` | • Query Time (s)<br>• Result Correctness | *Low performance is expected here. Note: "The join is slow (O(n*m)) in the absence of spatial indexes".* |
| Count buildings within 20m of main roads | `PostGIS` | `rome_roads`, `rome_buildings` tables with GiST indexes | • Index Creation Time (s)<br>• Query Time (s) | *Excellent performance is expected here. Note: "The spatial index drastically reduces execution times".* |
| Count buildings within 20m of main roads | `GeoPandas` | `rome_roads.gpkg`<br>`rome_buildings.gpkg` | • Execution Time (s)<br>• Memory Usage (MB) | *Uses `sjoin_nearest`. Performance is good thanks to internal spatial indexes (based on STRtree).* |