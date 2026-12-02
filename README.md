# Bike infrastructure in Zurich Wiedikon

SDS 320, University of Zurich. A U-Net model finds marked bike lanes in the Vexcel 2026 orthophoto (7.5 cm) and measures their share of the traffic area.

**Result:** bike lanes cover 5% of the traffic area (lower bound), about 6–8% estimated. Best model v6: IoU 0.55, precision 0.84, recall 0.62.

## Notebooks
| Notebook | Content |
|---|---|
| `v1-v4.ipynb` | First runs on the old orthophoto (with watermarks) |
| `v5.ipynb` | Runs on the clean 7.5 cm orthophoto (v5, v5_r50, v5b, v5c, v5d) |
| `v6.ipynb` | Final model, position shift correction, area statistics |

## Install
Python 3.10 or newer, then:
```
pip install geoai-py jupyterlab matplotlib
```
This also installs PyTorch, rasterio, geopandas and segmentation-models-pytorch.

## Data
The images and GeoPackages are not in this repository. Put the notebooks in the same folder as the data:
- **v1–v4:** `patch_imgs/`, `patch_imgs_v4/`, `test_img.tif`, `test_imgs/`, `bike_train.gpkg`, `labels.gpkg`, `street.gpkg`, `merged_aoi_2056_clipped_to_aoi_2056.tif`
- **v5:** `aoi_final_2056.tif`, `patch_imgs_v5/`, `test_imgs_v5/`, `bike_train_v5.gpkg`, `labels.gpkg`, `street.gpkg`
- **v6:** `aoi_final_rgb_2056.tif` (made in v5), `patch_imgs_v5/`, `test_imgs_v5/`, `bike_train_v6.gpkg`, `labels.gpkg`, `patches_restored.gpkg`, `street.gpkg`, `aoi_2056.gpkg`, `shift_points.gpkg`, `vexcel_points.gpkg`

`street.gpkg` is the land cover layer (Bodenbedeckung) of the official survey (AV) of Zurich.

## Run
Run the notebooks in order (v5 before v6) and the cells from top to bottom.
Training uses the Mac GPU (`mps`). On another computer, delete the `device=...` line.
A training run takes up to about 45 minutes on an M3 Max.
