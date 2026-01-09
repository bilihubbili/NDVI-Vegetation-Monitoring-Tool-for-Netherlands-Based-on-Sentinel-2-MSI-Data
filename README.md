# NDVI-Vegetation-Monitoring-Tool-for-Netherlands-Based-on-Sentinel-2-MSI-Data
https://code.earthengine.google.com/e9aa902946e512aef045c2a96a7f1649?hl=zh-cn
Sentinel-2-Based NDVI Vegetation Monitoring Tool for Netherlands
A Google Earth Engine (GEE) based tool to monitor vegetation dynamics in the Netherlands using Sentinel-2 MSI surface reflectance data, focusing on NDVI (Normalized Difference Vegetation Index) calculation and visualization.
📌 Project Overview
This tool leverages Sentinel-2 10m resolution multispectral imagery to generate NDVI composites for the Netherlands, enabling:
Visualization of vegetation coverage across 12 Dutch provinces
Temporal comparison of NDVI data (2022 vs 2023 growing seasons)
Export of high-resolution NDVI GeoTIFF files for further analysis
NDVI values range from 0 (no vegetation) to 1 (high-density vegetation), providing intuitive insights into agricultural productivity, forest health, and land cover changes in the Netherlands.
🛠️ Technical Foundation
Data Source
Parameter	Details
Dataset ID	COPERNICUS/S2_SR_HARMONIZED
Satellite	Sentinel-2 (ESA Copernicus Programme)
Spatial Resolution	10m (B4: Red, B8: Near-Infrared bands)
Temporal Resolution	5-day revisit time
Cloud Filtering	< 20% cloudy pixel percentage
Time Period	May-August (Dutch vegetation growing season)
NDVI Calculation
The Normalized Difference Vegetation Index is calculated using the formula:
plaintext
NDVI = (NIR - RED) / (NIR + RED)
B8 (842 nm): Near-Infrared (NIR) band (high reflectance by vegetation)
B4 (665 nm): Red band (high absorption by vegetation)
🚀 Quick Start
Prerequisites
Google Earth Engine account (https://earthengine.google.com/)
Basic understanding of GEE JavaScript API
Usage Steps
Access the GEE script via the link: Sentinel-2 Netherlands NDVI Tool
Log in to your GEE account and click "Run" to initialize the tool (may take 10-20 seconds for data loading)
Interact with the UI panel:
Select Dutch provinces from the dropdown menu
Click "Load Province NDVI" to view vegetation data
Switch between 2022/2023 growing season data
Export NDVI data as GeoTIFF (10m resolution)
📊 Key Features
Feature	Description
Province-level Analysis	Predefined boundaries for 12 Dutch provinces
Cloud-masked Composites	Median composite to minimize cloud interference
Temporal Comparison	Direct comparison between 2022 and 2023 NDVI data
High-resolution Export	10m GeoTIFF export compatible with QGIS/ArcGIS
Intuitive Visualization	Color-coded NDVI palette (0=red, 1=blue)
🗺️ Coverage Area
Netherlands National Boundary: 3.2°E-7.2°E, 50.7°N-53.7°N
Included Provinces:
Noord-Holland, Zuid-Holland, Utrecht, Zeeland
Gelderland, Flevoland, Groningen, Drenthe
Overijssel, Limburg, Noord-Brabant, Friesland
📁 File Structure
plaintext
├── README.md          # Project documentation
├── main.js            # Full GEE code (core functionality)
└── docs/
    ├── ndvi_palette.png  # NDVI color palette reference
    └── sample_output.png # Screenshot of tool interface
🎨 NDVI Color Palette
NDVI Range	Color	Interpretation
0.0 - 0.2	Red/Orange	Bare soil, urban areas
0.2 - 0.4	Yellow/Green	Grassland, low vegetation
0.4 - 0.6	Light Blue	Cropland, moderate vegetation
0.6 - 1.0	Dark Blue	Forest, high-density vegetation
⚠️ Notes
The provided GEE link is a direct script snapshot – ensure you’re logged into your GEE account to run it.
Data loading time may vary based on GEE server load (typically < 30s).
Exported files are saved to your Google Drive (folder: GEE_Netherlands_NDVI_Exports).
For extended time series analysis, modify the START_DATE/END_DATE parameters in the code.
NDVI values < 0 typically indicate water bodies or clouds.
📄 License
This project is licensed under the MIT License - see the LICENSE file for details.
🙏 Acknowledgments
European Space Agency (ESA) for providing Sentinel-2 data
Google Earth Engine team for the cloud-based geospatial analysis platform
Copernicus Programme for open access to Earth observation data
