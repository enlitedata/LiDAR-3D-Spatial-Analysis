## Project 1: Airborne LiDAR Point Cloud Classification & 3D Cross-Section QA/QC

**Objective:** Load a raw 10.65-million-point airborne LiDAR dataset (`autzen.laz`), inspect intensity and elevation scalar fields, perform automated bare-earth ground filtering using the Cloth Simulation Filter (CSF), segment urban structures from vegetation, assign ASPRS LAS classification codes, and verify vertical accuracy via 3D cross-section profiling.

**Tools Used:** CloudCompare v2.13.2 (CSF Filter Plugin, Interactive Segmentation, Cross-Section QA/QC)

**Workflow & Methodology:**
1. **Point Cloud Inspection:** Loaded `10,653,336` airborne LiDAR points (`autzen.laz`) with Global Shift/Scale preservation and inspected surface reflectance via the `Intensity` scalar field to distinguish asphalt, rooftops, and tree canopies.
2. **Automated Ground Classification (CSF Filter):** Executed Cloth Simulation Filtering (`Relief` scene, `2.0 m` cloth resolution, `0.5 m` threshold), isolating **`6,510,655` Ground points (`61.11%`)** from **`4,142,681` Off-Ground points (`38.89%`)**.
3. **Structure Segmentation & Class Assignment:** Extracted **`498,394` Stadium & Building points (`Class 5`)** from **`3,644,287` High Vegetation & Surrounding points (`Class 6`)**, merged all three classes (`Class 2` Ground, `Class 5` Buildings/Stadium, `Class 6` Vegetation) into a unified point cloud, and exported `autzen_classified_p1.laz`.
4. **3D Cross-Section QA/QC:** Generated a `200 m` vertical elevation profile slice across Autzen Stadium to confirm zero roof or canopy points leaked into the bare-earth ground surface.

**The Result:**

### 1. Raw Point Cloud Intensity Inspection (`10.65M` Points)
![LiDAR Intensity Inspection](01_cc_intensity_inspection.png)

### 2. CSF Automated Bare-Earth Ground Extraction (`61.11%` Ground)
![CSF Bare Earth Ground Separation](02_cc_csf_ground_points.png)

### 3. Multi-Class Point Cloud Classification (Ground, Stadium/Buildings & Vegetation)
![3-Class Classified LiDAR Point Cloud](03_cc_classified_3d_map.png)

### 4. 3D Cross-Section Elevation Profile QA/QC
![3D Cross Section Elevation Profile](04_cc_cross_section_qaqc.png)
