# Points of Interest (POI) Manager

The **Points of Interest Manager** provides centralized, efficient, and scalable management of geolocated data related to places of interest. The system offers features for bulk loading, querying, and exporting POIs in standard formats for geographic applications.

### Main Features

#### 1. **Bulk Loading of Points of Interest**

* **Supported input:** CSV, GeoJSON, or other configurable formats containing geospatial data.
* **File content:** each row represents a POI and must include at least:
  * Geographic coordinates (latitude and longitude or geometry)
  * Name of the point of interest
  * Category or type (e.g. monument, drinking fountain, bus stop)
  * Any additional metadata (description, hours, accessibility, etc.)
* **Automatic validations:** format checking, required fields, duplicates, valid coordinates.
* **Batch insertion:** data is processed in safe transactions to ensure consistency and integrity.

#### 2. **REST API - List Points of Interest**

* **Endpoint:** `GET /api/poi`
* **Supported parameters:**
  * Filter by category
  * Text filter on name/description
  * Pagination (limit, offset)
  * Sorting by distance, name, insertion date
* **Output:** list of POIs in JSON with details (ID, name, coordinates, category, metadata).

#### 3. **REST API - GeoJSON Export for Bounding Box (bbox)**

* **Endpoint:** `GET /api/poi/geojson`
* **Supported parameters:**
  * Bounding box (minLat, minLon, maxLat, maxLon)
  * Filter by category (optional)
* **Output:** GeoJSON FeatureCollection with POIs present in the selected area.
* **Primary uses:** integration with web maps (Leaflet, Mapbox, OpenLayers), visualization, and GIS analysis.

### Objectives and Benefits

* Simplify centralized POI management for public entities, service operators, or geographic app developers.
* Provide standardized tools for integration with mapping frontends.
* Support large data volumes efficiently and safely.