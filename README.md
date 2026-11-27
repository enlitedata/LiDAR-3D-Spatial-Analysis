# LiDAR-3D-Spatial-Analysis

A practical portfolio of **3D airborne LiDAR point cloud processing, multi-class terrain & feature classification, and spatial quality assurance (QA/QC)** workflows.

## Focus Areas
* **Bare-Earth Terrain Extraction:** Automated ground vs. off-ground separation across flat, urban relief, and steep-slope environments using Cloth Simulation Filtering (CSF).
* **Multi-Class Point Cloud Classification:** Segmentation and ASPRS LAS class assignment for bare-earth ground (`Class 2`), high vegetation (`Class 5`), and buildings/structures (`Class 6`).
* **3D Elevation & Cross-Section QA/QC:** Vertical profile slicing, scalar field verification (`Intensity`, `Z` elevation, `Classification`), and coordinate precision preservation (`Global Shift/Scale`).

## Core Tools & Standards
* **Point Cloud Processing:** CloudCompare v2.13.2 (CSF Filter Plugin, Interactive Multi-Polygon Segmentation, Cross-Section Profiling)
* **Data Formats & Standards:** LAS / LAZ Point Clouds, ASPRS Classification Codes, UTM & Geographic Coordinate Systems
