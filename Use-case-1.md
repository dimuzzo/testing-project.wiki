# 1️⃣ Ingesting and Filtering Data from OpenStreetMap

* **Objective**: To measure the efficiency of transforming raw OSM data (`.pbf`) into a queryable and filtered format.

* **Example task**: "From the file `italy-latest.osm.pbf`, extract all buildings (`building=yes`) within the municipality of Milan and save them in an optimized format."

* **Workflows to compare**:
1. DuckDB Stack: `QuackOSM` to read the PBF and write directly to `GeoParquet -> DuckDB` to read and parse the `GeoParquet`.

2. PostGIS Stack: A tool like `osm2pgsql` to load the PBF into a PostGIS database -> Run a SQL query to extract the data.

3. GeoPandas Stack: (It might be difficult on large files) Use a Python library (e.g. `pyosmium`) to read the PBF and build a GeoDataFrame.

* **Metrics**: Total process time, final data size, ease of implementation.