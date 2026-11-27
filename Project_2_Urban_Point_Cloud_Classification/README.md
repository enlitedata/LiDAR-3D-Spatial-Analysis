## Project 2: Steep-Terrain Urban LiDAR Classification & Hillside QA/QC (ISPRS Benchmark)

**Objective:** Classify an ISPRS steep-terrain urban LiDAR benchmark dataset (`samp11-utm.laz`, `108.83 m` elevation relief) into bare-earth ground, terraced hillside buildings, and high vegetation using Cloth Simulation Filtering (`Steep slope` mode) and multi-polygon segmentation.

**Tools Used:** CloudCompare v2.13.2 (CSF Filter – Steep Slope, Multi-Polygon Segmentation, 3D Isometric Elevation QA/QC)

**Workflow & Methodology:**
1. **Terrain Relief Inspection:** Loaded `samp11-utm.laz` (`UTM` coordinates preserved via Global Shift/Scale) and applied a `Z`-axis elevation ramp across the `108.83 m` slope (`295.25 m` to `404.08 m`) to identify terraced buildings, switchback roads, and dense slope vegetation.
2. **Steep-Slope Ground Filtering (CSF):** Executed CSF ground classification with `Steep slope` terrain modeling, isolating **`22.67%` bare-earth Ground points (`Class 2`)** including the winding hillside road and clean rectangular building cutouts.
3. **Multi-Building Segmentation & Class Assignment:** Extracted all rectangular hillside building footprints (`Class 6`) from off-ground slope vegetation (`Class 5`) within a unified multi-polygon segmentation session, assigned ASPRS classification codes via `Classification_1`, merged the three classes, and exported **`samp11_classified_p2.laz`**.
4. **3D Isometric Elevation QA/QC:** Inspected the 3D isometric slope profile to confirm flat building roofs (`Class 6`), tree canopies (`Class 5`), and the underlying ground surface (`Class 2`) maintain clean vertical separation across steep gradients.

**Repository Files & Deliverables:**
* **[`samp11_classified_p2.laz`](samp11_classified_p2.laz)** (`147 KB`) — Final classified 3-class LiDAR point cloud (`Class 2` Ground, `Class 5` High Vegetation, `Class 6` Buildings via `Classification_1`).
* **[`samp11-utm.laz`](samp11-utm.laz)** — Raw ISPRS urban steep-slope benchmark input point cloud.
* **`01_cc_isprs_raw_inspection.png` – `04_cc_cross_section_qaqc.png`** — Step-by-step classification and 3D QA/QC visual documentation.

**The Result:**

### 1. Raw ISPRS Urban Slope Elevation Inspection (`108.83 m` Relief)
![ISPRS Raw Elevation Inspection](01_cc_isprs_raw_inspection.png)

### 2. CSF Steep-Slope Bare-Earth Ground & Road Extraction (`22.67%` Ground)
![CSF Steep Slope Ground Extraction](02_cc_csf_ground_separation.png)

### 3. Multi-Class Urban Classification (Ground, Hillside Buildings & Vegetation)
![3-Class Urban Classified Map](03_cc_classified_3d_map.png)

### 4. 3D Isometric Elevation Profile QA/QC
![3D Isometric Elevation QAQC](04_cc_cross_section_qaqc.png)
