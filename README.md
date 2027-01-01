# Vegetation and bare soil in Laikipia, 2024

**Problem:** restoration planning needs to know where vegetation is thin and soil is exposed. This project maps both across Laikipia County, Kenya, from Sentinel-2 imagery in Google Earth Engine.

![Bare soil proxy map of Laikipia, 2024](images/laikipia_bare_soil_proxy_2024.png)

**Key finding (provisional):** the county-wide mean NDVI for 2024 was **0.30**, from a median of 716 cloud-masked Sentinel-2 images. On the map, the north and centre show the strongest bare-soil signal, and the south-west and a patch in the east the densest vegetation. The NDVI figure is probably too low, for the reason given under Limitations.

[Open the notebook](soil_vegetation_mapping.ipynb) or [run it in Colab](https://colab.research.google.com/github/ray-mainah/Soil-vegetation-mapping/blob/main/soil_vegetation_mapping.ipynb).

## Data

- **Sentinel-2 Level 2A surface reflectance**, 1 January to 30 December 2024. Contains modified Copernicus Sentinel data 2024, accessed through Google Earth Engine.
- **Laikipia boundary:** FAO GAUL 2015 level 2, through Google Earth Engine. Check the GAUL terms before reusing the boundary.

## Method

1. Select Sentinel-2 images under 80% cloud and mask cloud, shadow, cirrus and snow with the scene classification band.
2. Take the median for the year.
3. Calculate NDVI, SAVI and a simple bare-soil proxy, (B11 - B8) / (B11 + B8).
4. Summarise NDVI for the county at 500 m and export 10 m GeoTIFFs.

## How to run

You need a [Google Earth Engine](https://earthengine.google.com/) account and project. Change the project name in `ee.Initialize(...)` to your own.

```bash
pip install -r requirements.txt
```

```bash
jupyter notebook soil_vegetation_mapping.ipynb
```

## Limitations

- **NDVI is probably biased low.** The notebook uses `COPERNICUS/S2_SR`. Scenes processed since January 2022 carry a +1000 offset in that collection, which pulls ratio indices towards zero. `COPERNICUS/S2_SR_HARMONIZED` removes the offset.
- **The bare-soil layer is a proxy.** Its formula is the one normally called NDBI, a built-up index. The usual Bare Soil Index also uses the red and blue bands. The map title says "BSI", but it shows this proxy.
- **SAVI should not be used yet.** It is calculated on unscaled values (0 to 10,000), where the soil adjustment of 0.5 has almost no effect.
- There is no field data to check the maps against.
- A yearly median hides seasonal change.

## To do

- [ ] Switch to the harmonised collection, scale reflectance before SAVI, add the standard Bare Soil Index, and rerun.

## Licence

The code is under the [MIT License](LICENSE). It does not cover third-party data: the Sentinel-2 imagery and FAO GAUL boundary keep their own terms. See Data.
