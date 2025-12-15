# COG Data Collector (Prototype Notebooks)

This repository provides **prototype Jupyter notebooks** for large-scale geospatial
data acquisition and conversion into **Cloud Optimized GeoTIFFs (COGs)**.

<img src="img/collect_flow.png" width="50%" title="Work flow of sentinel-1,2 collection.">
  
⚠️ **Status: Prototype / Work in Progress**  
A unified CLI-based pipeline is currently under development.

---

## Overview

These notebooks demonstrate an end-to-end workflow for:

- Tile-based data acquisition from **Google Earth Engine (GEE)**
- Parallel download of large-area datasets
- Multi-band mosaicking (e.g., Sentinel-1 ASC/DESC)
- VRT generation using GDAL
- Conversion to **Cloud Optimized GeoTIFFs (COGs)**

The workflow is designed for **large-area processing** (e.g., Hokkaido, Japan),
where single-shot exports are impractical due to size or quota limitations.

<img src="img/b3.png" width="50%" title="Sample COG generated through collect_s2.ipynb (B3).">
  

---

## Currently Available Notebooks

| Notebook | Description |
|--------|-------------|
| `collect_s1.ipynb` | Prototype workflow for Sentinel-1 GRD data acquisition (ASC/DESC, VV/VH) and COG generation |
| `collect_s2.ipynb` | Prototype workflow for Sentinel-2 MSI data acquisition (B1-12, EVI, NDVI) and COG generation |

Additional notebooks for DEM, and embedding-based products will be added.

---

## Workflow (Conceptual)

1. Define target region (e.g., Hokkaido)
2. Generate a spatial grid
3. Download data tile-by-tile from GEE
4. Merge tiles into VRTs
5. Convert VRTs into Cloud Optimized GeoTIFFs

Each notebook follows this general structure, with dataset-specific logic.

---

## Environment

The notebooks are primarily developed and tested in **Google Colab**.

### Required libraries
- Python 3.x
- earthengine-api
- rasterio
- geopandas
- shapely
- GDAL (gdalbuildvrt, gdal_translate)

⚠️ Some setup cells (e.g., `apt-get`, `drive.mount`) are **Colab-specific**.

---

## Google Earth Engine Authentication

Before running the notebooks, authenticate Earth Engine:

```python
ee.Authenticate()
ee.Initialize(
    project="YOUR_PROJECT_ID",
    opt_url="https://earthengine-highvolume.googleapis.com"
)
