# 2️⃣ Single Table Analysis (Geometric Properties)

* **Goal**: Evaluate performance on calculations that do not require joins, but operate on geometries.

* **Example task**: On the Tokyo building table, calculate the average area of ​​the buildings and identify the 10 largest.

* **Workflows to compare**:

1. DuckDB: `SELECT AVG(ST_Area(geom)), ... FROM 'tokyo_buildings.parquet' ...`

2. PostGIS: `SELECT AVG(ST_Area(geom)), ... FROM tokyo_buildings ...`

3. GeoPandas: `gdf['area'] = gdf.geometry.area; gdf.nlargest(10, 'area')`

* **Metrics**: Query execution time, memory usage (if possible to measure).