# Bike infrastructure in Zurich Wiedikon

Code and data for the SDS 320 project (University of Zurich, 2026): semantic segmentation of painted bike lanes in aerial images of Zurich Wiedikon with a U-Net.

## Research question
How much of the traffic area in Zurich Wiedikon is covered by marked bicycle infrastructure, measured with semantic segmentation of aerial images?

## Data
The hand labels, patch outlines, study area and control points are own data and included in `data/`. Two datasets must be downloaded separately and saved in `data/`:

**Vexcel orthophoto** (licensed, not included)
- Provider: Vexcel Imaging
- Product: urban orthophoto, collection `ch-zh-zurich-2026`, zoom 21 (7.5 cm ground resolution), RGB
- Area: bounding box 2681530, 1246818, 2682600, 1247574 (EPSG:2056)
- Access: Vexcel API with a Vexcel account, using the course download script (`LAYER = "urban"`, `ZOOM = 21`)
- Downloaded: 24.11.2026
- Save as: `aoi_without_watermarks_ch-zh-zurich-2026_ortho_z21_epsg2056.tif`

**AV land cover (Bodenbedeckung)** (open data)
- Provider: Stadt Zürich, Geomatik + Vermessung (official survey, AV)
- Access: Open Data Zürich
- Classes used (`art_txt`): `befestigt.Strasse_Weg`, `befestigt.Trottoir`, `befestigt.Verkehrsinsel`
- Downloaded: 09.11.2026
- Save as: `street.gpkg`

## Methods
1. Hand-labelling of marked bike lanes in 37 patches in QGIS (5 random patches kept for testing).
2. Training a U-Net (ResNet34) on balanced 512 px tiles, improved over six versions.
3. Evaluation on the test patches with IoU, precision and recall.
4. Prediction for the whole study area, shift to the AV survey (20 control points) and overlay with the AV street, sidewalk and traffic island areas.

## Repository structure
```
README.md
LICENSE
data/                     inputs and outputs of the notebook
  bike_train_v6.gpkg      hand-labelled bike lanes, 135 polygons
  labels.gpkg             layer "patches": outlines of all 37 labelling patches
  patches_restored.gpkg   outlines and file names of the 27 original patches (22 training, 5 test)
  aoi_2056.gpkg           study area
  shift_points.gpkg       20 control points on SWISSIMAGE
  vexcel_points.gpkg      the same 20 points on Vexcel
notebooks/
  v6_final.ipynb          final workflow: preparation, training, testing, area statistics
  archive/
    v1-v4.ipynb           first runs on an older orthophoto with watermarks
    v5.ipynb              runs v5–v5d on the clean orthophoto
```
The archive notebooks document how the model developed. They need older data that is not included and are not meant to be rerun.

All spatial data uses Swiss LV95 (EPSG:2056).

## How to run
1. Python 3.10 or newer, then:
   ```
   pip install geoai-py jupyterlab matplotlib
   ```
   This also installs PyTorch, rasterio and geopandas.
2. Put the Vexcel orthophoto and `street.gpkg` into `data/`.
3. Open `notebooks/v6_final.ipynb` and run all cells from top to bottom.

The notebook rebuilds all patch images from the orthophoto and the saved outlines, then writes tiles, the model, predictions and figures into `data/`. Results can differ slightly from the report, because the patches are re-clipped and training uses no fixed random seed (random starting weights, validation split and tile order). It uses the GPU if available (Mac or NVIDIA), otherwise the CPU. Training took about 45 minutes on a MacBook M3 Max.

## Results
- Final model (v6): IoU 0.55, precision 0.84, recall 0.62 on the 5 test patches.
- Bike infrastructure covers 7,889 m², which is **5.0% of the traffic area** (157,473 m²). 91% of it lies on the street.

| | Area | Bike infrastructure | Share |
|---|---|---|---|
| Street | 87,857 m² | 7,153 m² | 8.1% |
| Sidewalk | 67,041 m² | 611 m² | 0.9% |
| Traffic island | 2,576 m² | 125 m² | 4.8% |
| **Total** | **157,473 m²** | **7,889 m²** | **5.0%** |

## Limitations
- 5.0% is slightly too low: the model misses some lanes (recall 0.62). Using the hand labels inside the labelled patches and scaling up the prediction elsewhere gives about 5.4% (95% CI 5.3–5.7%).
- Only 5 test patches, so the scores are uncertain.
- Only painted lanes are detected. Unmarked routes where cycling is allowed are not counted.
- Vexcel and AV are offset by about 0.7 m. After the shift, about 0.1 m remains.

## AI use
I used a large language model (Claude, Anthropic) as an assistant in this project. It suggested and debugged Python code for data processing, model training and evaluation, gave advice on QGIS workflows, generated some figures (workflow diagram, model comparison charts) from my results, and drafted the repository documentation. Labelling, model runs, interpretation and the report text are my own. All AI-assisted content was reviewed, tested and validated by me, and I take full responsibility for it.

## Licence
The code (notebooks) is licensed under the [MIT License](LICENSE). The own data in `data/` (labels, patch outlines, control points) is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The Vexcel orthophoto and the AV data are not covered by these licences and remain under the terms of their providers.
