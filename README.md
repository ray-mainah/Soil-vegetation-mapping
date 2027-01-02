# Vegetation and bare soil in Laikipia, 2024

**Problem:** restoration planning needs to know where vegetation is thin and soil is exposed. This project maps both across Laikipia County, Kenya, from Sentinel-2 imagery in Google Earth Engine.

![Bare soil proxy map of Laikipia, 2024](images/laikipia_bare_soil_proxy_2024.png)

**Key finding (provisional):** the original run gave a county-wide mean NDVI of **0.30** for 2024, from 716 cloud-masked Sentinel-2 images. On its map, the north and centre show the strongest bare-soil signal, and the south-west and a patch in the east the densest vegetation.

**The map and NDVI figure above come from the original run, which has known errors** (see below). A corrected notebook is included but has not been run yet.

| Notebook | Status |
|---|---|
| [`soil_vegetation_mapping.ipynb`](soil_vegetation_mapping.ipynb) ([open in Colab](https://colab.research.google.com/github/ray-mainah/Soil-vegetation-mapping/blob/main/soil_vegetation_mapping.ipynb)) | Corrected, **not yet run** |
| [`soil_vegetation_mapping_2025_original_run.ipynb`](soil_vegetation_mapping_2025_original_run.ipynb) | Original run, source of the map and figure above |

## What was corrected

| Problem in the original | Correction |
|---|---|
| `COPERNICUS/S2_SR` carries a +1000 offset in 2024 scenes, which pulls ratio indices towards zero. NDVI is probably too low. | Use `COPERNICUS/S2_SR_HARMONIZED`, and measure the difference. |
| SAVI was calculated on values from 0 to 10,000, where its soil factor of 0.5 has almost no effect. | Scale to reflectance (0 to 1) first. |
| The layer called "BSI" used (B11 - B8) / (B11 + B8), which is normally called NDBI, a built-up index. | Calculate the [standard Bare Soil Index](https://custom-scripts.sentinel-hub.com/sentinel-2/barren_soil/), which also uses the red and blue bands. Keep NDBI for comparison. |

## Data

- **Sentinel-2 Level 2A surface reflectance**, 1 January to 30 December 2024. Contains modified Copernicus Sentinel data 2024, accessed through Google Earth Engine.
- **Laikipia boundary:** FAO GAUL 2015 level 2, through Google Earth Engine. Check the GAUL terms before reusing the boundary.

## Method

1. Select Sentinel-2 images under 80% cloud and mask cloud, shadow, cirrus and snow with the scene classification band.
2. Take the median for the year.
3. Calculate NDVI, SAVI, BSI and NDBI.
4. Summarise each index for the county at 500 m and draw maps. GeoTIFF export is optional.

## How to run

You need a [Google Earth Engine](https://earthengine.google.com/) account and project.

```bash
pip install -r requirements.txt
```

```bash
EE_PROJECT=your-ee-project jupyter notebook soil_vegetation_mapping.ipynb
```

## Limitations

- The published map and NDVI figure come from the uncorrected run.
- There is no field data to check the maps against.
- A yearly median hides seasonal change.
- County statistics are calculated at 500 m, so they smooth out small features.
- Bare soil, dry grass and built-up areas can look alike in these indices.

## To do

- [ ] Run the corrected notebook, then replace the map and figures above.

## Licence

The code is under the [MIT License](LICENSE). It does not cover third-party data: the Sentinel-2 imagery and FAO GAUL boundary keep their own terms. See Data.
