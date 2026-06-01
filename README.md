# Smart Road Planner — Road Alignment Decision Support System
**Module:** GIS Programming  
**Author:** Marsha Van Wyk · 224086871  
**Institution:** Namibia University of Science and Technology  
**Study Area:** Namibia

---

A GIS-based desktop/web application that automates road alignment planning and cut-fill analysis using Digital Elevation Model (DEM) data and Python spatial analysis.

## ⬇️ Download
### [👉 Click here to download Smart Road Planner (source code + datasets + report)](https://drive.google.com/file/d/1B3C-F4fHzfanIVGgy4KsZOSfIc440NG3/view?usp=drive_link)

No complex setup required — download, unzip, and open `final_engineered_smart_road_planner_professional.html` in your browser, or run the Python script directly.

---

**Route Types:** Straight-Line · Curved · Terrain-Following  
**Outputs:** Cut Volume · Fill Volume · Total Earthwork · Slope Profile · Elevation Profile · Suitability Score  
**Data Sources:** Google Earth Engine DEM · Digital Namibia NSA · OpenStreetMap

---

## Features

- Terrain-aware route generation comparing multiple alignment alternatives
- Automated cut/fill volume and earthwork estimation
- Engineering warnings for high-fill sections and drainage/culvert crossing points
- Settlement avoidance and proximity-to-road analysis
- Interactive web-based map interface built with Folium
- Exportable HTML engineering report

## Tech Stack

| Library | Purpose |
|---------|---------|
| GeoPandas | Spatial data processing |
| Rasterio | DEM and raster terrain analysis |
| NumPy | Numerical and slope calculations |
| Folium | Interactive web map visualisation |
| JSON | Data exchange and output formatting |

## How It Works

1. Load DEM, road network, and building footprint datasets
2. Process terrain — extract slope and elevation characteristics
3. Select start and target points on the interactive map
4. System auto-generates and evaluates multiple route alternatives
5. Engineering outputs (cut/fill, earthwork, distance) are calculated per route
6. Optimal alignment is selected based on suitability scoring
7. Results visualised on map with exportable engineering report
