# GeoEval3D: Data Preparation and Evaluation Guide

This guide explains how to prepare the GeoEval3D benchmark from scratch and how to evaluate on it.
GeoEval3D was introduced in **GeoProg3D: Compositional Visual Reasoning for City-Scale 3D Language Fields** (ICCV 2025).

- Annotations: [huggingface.co/datasets/snskysk/GeoEval3D](https://huggingface.co/datasets/snskysk/GeoEval3D)
- Project page: [snskysk.github.io/GeoProg3D](https://snskysk.github.io/GeoProg3D/)

**Overview**

| Step | What you do | Time |
| --- | --- | --- |
| [1](#1-download-the-annotations) | Download the annotations from Hugging Face | minutes |
| [2](#2-obtain-the-images) | Obtain the images from the original datasets (not redistributed by us) | hours (download size) |
| [3](#3-camera-calibration-with-colmap-only-for-3d-methods) | Calibrate the cameras with COLMAP (only needed for 3D methods) | minutes for New York, **about 2 days for Campus** |
| [4](#4-evaluation-protocol) | Run your method and compute the metrics | depends on the method |

## Contents of GeoEval3D

GeoEval3D covers five scenes and five tasks.

| Scene | Short name | Source dataset | Images in the scene |
| --- | --- | --- | --- |
| US-NewYork-Queens-10-Center-Blvd-R375-A410 | Center Blvd | GoogleEarth (CityDreamer) | 60 |
| US-NewYork-4WorldFinancialCtr-R375-A810 | World Fin Ctr | GoogleEarth (CityDreamer) | 60 |
| US-NewYork-124MottSt-R313-A354 | Mott St | GoogleEarth (CityDreamer) | 60 |
| US-NewYork-60WashingtonSquareS-R250-A353 | Washington Sq | GoogleEarth (CityDreamer) | 60 |
| Campus | Campus | UrbanScene3D (V1) | 5,871 |

| Task | Folder(s) | Answer | Metric |
| --- | --- | --- | --- |
| Grounding (GRD) | `task_grounding` | mask (LabelMe polygons) | localization accuracy (IoU > 0.15) and mean IoU |
| Spatial reasoning (SPR) | `task_r+grounding`, `task_r+counting`, `task_r+distance` | `"yes"` / `"no"` | accuracy (exact match) |
| Comparison (CMP) | `task_r+height` | name of the taller object | accuracy (exact match) |
| Counting (CNT) | `task_counting` | integer | MAE |
| Measurement (MES-H / MES-D) | `task_height`, `task_distance` | integer, meters | MAE (m) |

CMP and MES-H are available for the four New York scenes only.

### Number of queries (1034, 987 and 952)

| | GRD | SPR | CMP | CNT | MES | Total |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Query instances (used in the paper's evaluation) | 144 | 476 | 80 | 104 | 230 | **1034** |
| Unique query texts (`duplicate_of` is null) | 137 | 439 | 80 | 101 | 230 | **987** |
| Unique queries reported in the paper (Fig. 7) | 137 | 404 | 80 | 101 | 230 | 952 |

- The release contains all **1034 query instances** that were used to compute the results in the paper.
  Use all of them to compare with the numbers reported in the paper.
- Some query texts appear more than once, for example the same question asked in two different scenes
  (with different answers), or the same question attached to two views of the same scene.
  `queries.jsonl` marks every repeated text with `duplicate_of`.
  Counting the texts only once gives **987 unique query texts**.
- The paper reports 952 unique queries. Recounting the released files with the same rule reproduces the paper's numbers
  for GRD, CMP, CNT and MES; SPR differs (439 vs. 404). We could not trace this difference.
  The released files are the ones used for the evaluation in the paper.

## 1. Download the annotations

```bash
pip install -U huggingface_hub
hf download snskysk/GeoEval3D --repo-type dataset --local-dir GeoEval3D
```

or `git clone https://huggingface.co/datasets/snskysk/GeoEval3D`.

```
GeoEval3D/
├── README.md
├── manifest.json        # per scene: required image files and counts
├── queries.jsonl        # all 1034 query instances in one file (id, scene, task, image, query, answer, duplicate_of)
├── SHA256SUMS.txt
└── annotations/
    ├── google_earth/<scene>/task_*/...
    └── urban3d/Campus/task_*/...
```

The annotation format is described in the [dataset README](https://huggingface.co/datasets/snskysk/GeoEval3D).
`queries.jsonl` is the easiest entry point; the files under `annotations/` contain the same queries
(and, for GRD, the masks).

## 2. Obtain the images

The images are **not included** because the source datasets do not allow redistribution.
Place them as follows (`manifest.json` lists every file that the annotations refer to):

```
GeoEval3D/images/
├── <New York scene>/<scene>_00.jpeg ... <scene>_59.jpeg
└── Campus/{1,2,110MEDIA,...}/DJI_xxxx.JPG
```

### 2.1 New York scenes (GoogleEarth dataset of CityDreamer)

1. Download the GoogleEarth dataset from the [CityDreamer repository](https://github.com/hzxie/CityDreamer#datasets-and-pretrained-models-%EF%B8%8F)
   and follow its license.
2. Copy the 60 orbit frames of each of the four scenes above. GeoEval3D names them `<scene>_00.jpeg` to `<scene>_59.jpeg`
   in orbit order; rename them if your copy uses a different naming.
3. The GRD masks are given in pixel coordinates of the image size stored in each LabelMe file
   (`imageWidth` x `imageHeight`, 958–959 x 538–539).
   If your frames have a different size (e.g. 960 x 540), resize them to that size before comparing masks.
   The other tasks are answered in meters or as text and do not depend on the image size.

Imagery rendered with Google Earth Studio must be credited to **Google Earth** and the imagery providers shown on each frame
([attribution guidelines](https://earth.google.com/studio/docs/attribution/)).

### 2.2 Campus (UrbanScene3D)

1. Download the `Campus` sequence of [UrbanScene3D-V1](https://github.com/Linxius/UrbanScene3D?tab=readme-ov-file#urbanscene3d-v1)
   ([project page](https://vcc.tech/UrbanScene3D)) after agreeing to its terms
   (non-commercial use only, no redistribution of the data or modified versions).
   It contains 5,871 images of 5472 x 3648 pixels in sub-folders (`1/`, `2/`, `110MEDIA/`, ...).
2. Keep the sub-folder structure under `images/Campus/`.
3. The GRD masks of Campus were annotated on images downscaled to **1620 x 1080** (the same ratio for both axes, 5472 / 1620 = 3648 / 1080).
   Resize the 39 annotated images (listed in `manifest.json`) to 1620 x 1080, or scale the mask coordinates by 5472 / 1620.

## 3. Camera calibration with COLMAP (only for 3D methods)

Methods that build a 3D representation (3D Gaussians, NeRF, 3D language fields, ...) need camera poses for all images of a scene.
GeoProg3D uses [Level of Gaussians (LoG)](https://github.com/zju3dv/LoG); its preprocessing is included in this repository as
[`code/LoG/docs/preprocess.md`](code/LoG/docs/preprocess.md) (identical to the
[original document](https://github.com/zju3dv/LoG/blob/main/docs/preprocess.md)).
The configuration files we used are in `code/LoG/config/citygen/<scene>/` (New York) and `code/LoG/config/urban3d/Campus/` (Campus).

### 3.1 New York scenes (60 images each)

Follow "Prepare your own datasets" in [`preprocess.md`](code/LoG/docs/preprocess.md)
(single camera, `exhaustive_matcher`). With 60 images per scene this takes a few minutes.
The configs expect the result at `my_data/<scene>/sparse/0/sparse.npz`.

### 3.2 Campus (5,871 images): expect about 2 days

Follow the **Campus** section of [`preprocess.md`](code/LoG/docs/preprocess.md):
`feature_extractor` (one camera per folder), `spatial_matcher` using the GPS information in the images,
`mapper`, and then alignment with GPS (`read_gps_info.py`, `align_with_gps.py`).
The config expects the result at `sparse_align/`.

> **Note:** According to the LoG documentation, COLMAP on the Campus sequence **takes approximately 2 days**,
> and plain COLMAP can be inefficient for scenes of this size. Plan for this before starting.
> After the GPS alignment, the camera coordinates are in units of 100 meters.

### 3.3 Training GeoProg3D (optional)

To run GeoProg3D itself, train LoG with the provided configs
(`python3 apps/train.py --cfg config/<dataset>/<scene>/train.yml split train`, see the
[LoG README](https://github.com/zju3dv/LoG#training)), then follow the installation and demonstration steps in the
[main README](README.md). Paths in the configs (e.g. `/workspace/...`) must be changed to your environment.

## 4. Evaluation protocol

The metrics follow Section 5 of the paper.

| Task | Prediction | Metric |
| --- | --- | --- |
| GRD | a 2D mask in the annotated view (image of the LabelMe file) | **Localization accuracy**: a query is correct if its IoU with the ground-truth mask is above 0.15. We also report mean IoU. One query = one label in one LabelMe file; its ground-truth mask is the union of all **polygons** with that label. Some labels also have `rectangle` shapes (bounding boxes); they are not part of the mask. |
| SPR | `"yes"` / `"no"` | Accuracy (exact match) |
| CMP | the name of the taller object | Accuracy (exact match). A few answers are written with angle brackets (e.g. `<Capitale>`); remove `<` and `>` before matching. |
| CNT | integer | Mean absolute error |
| MES-H / MES-D | meters | Mean absolute error (m) |

- Report results per scene and over all scenes, using all 1034 query instances.
- Landmark names in queries are written in angle brackets (e.g. `<The View>`) and follow OpenStreetMap.
- The notebook [`code/geoprog3d/notebooks/main.ipynb`](code/geoprog3d/notebooks/main.ipynb) shows how GeoProg3D loads the queries and computes the IoU for GRD.
  Its default `iou_threshold` is 0.25; set it to **0.15** to reproduce the paper.

## Known issues

We release the annotations as they were used in the paper. Known issues:

- One SPR query in Center Blvd ("There is a white text signboard advertisement") appears with both `"yes"` and `"no"` for different views.
- Some queries contain typos (e.g. `buolding`) or a space inside angle brackets (e.g. `< Quik Park>`).

Please open an [issue](https://github.com/snskysk/GeoProg3D/issues) if you find other problems.

## License and citation

- GeoEval3D annotations: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- Images are not included and remain subject to the terms of their original sources
  (Google Earth / Google Earth Studio; UrbanScene3D, non-commercial use only).
- Landmark names are taken from OpenStreetMap (© OpenStreetMap contributors).

Please cite GeoProg3D and the source datasets (CityDreamer and UrbanScene3D); BibTeX entries are in the
[dataset README](https://huggingface.co/datasets/snskysk/GeoEval3D#citation).

```bibtex
@inproceedings{yasuki2025geoprog3d,
  title     = {GeoProg3D: Compositional Visual Reasoning for City-Scale 3D Language Fields},
  author    = {Yasuki, Shunsuke and Miyanishi, Taiki and Inoue, Nakamasa and Kurita, Shuhei and Sakamoto, Koya and Azuma, Daichi and Taki, Masato and Matsuo, Yutaka},
  booktitle = {Proceedings of the IEEE/CVF International Conference on Computer Vision (ICCV)},
  month     = {October},
  year      = {2025},
  pages     = {9737--9748}
}
```
