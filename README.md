# 🌾 Rice Harvest Readiness Mapping from Satellite Imagery

[![Python 3.10+](https://img.shields.io/badge/python-3.10+-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white)](https://opencv.org/)

Detects which rice fields are ready to harvest, and which harvests failed (flood or drought), from
multi-temporal high-resolution satellite images (Google Earth, zoom 18). It then estimates the yield
and the number of trucks needed to pick it up. The whole pipeline is deterministic image processing,
with no deep learning and no training, and it is served through a small web dashboard.

> **Team project:** Digital Image Processing course, Informatics Engineering, Politeknik Negeri Bandung (semester 5).
> This repository contains the team's full implementation, evaluation and paper.
<!-- TODO(Luthfi): add your specific contribution and the team members' names here. -->

![Dashboard](docs/dashboard.png)

## The problem

Indonesia loses roughly 10% of its rice harvest after cutting. A major cause is wet grain left in the field
longer than the 24-hour critical window before it is collected. Knowing *which* fields are ready, and how
much grain they will produce, lets logistics send trucks on time.

Common vegetation indices fail here. **ExG (2G − R − B)** assumes green leaves, so ripe **golden** rice scores
≤ 0 and is mistaken for bare soil. Muddy water and sun glint, on the other hand, are mistaken for vegetation.

## How it works

1. **Illumination normalisation:** convert to HSV and apply CLAHE to the V channel only, which removes cloud shadows without distorting hue.
2. **Soil & water masking:** remove dark mud/water (low V) and sun glint (low S, very high V); keep the rice-canopy hue range, then clean the mask with 3×3 morphological opening/closing.
3. **Two-stage decision tree:**
   *before harvest*, canopy cover (FVC) and yellow-panicle ratio (YPR) flag fields that are ready;
   *after harvest*, the change in FVC separates a normal harvest from flood (water ratio) or drought (dry-soil ratio) failure.
4. **Yield & logistics:** effective area (2.36 ha tile × FVC) × 6 t/ha gives the yield, and ⌈yield ÷ 6 t⌉ gives the number of trucks.

![Workflow](results/diagram_workflow_sistem.png)

## Results

Evaluated on a curated set of **50 before/after image pairs** (100 images) from Karawang and Indramayu,
West Java: 25 successful harvests and 25 failed harvests (13 flood, 12 drought).

| Metric | Baseline (ExG, Bellis et al. 2022) | This method |
|---|---|---|
| Accuracy | 32.0% | 100% |
| Precision | 26.3% | 100% |
| Recall | 20.0% | 100% |
| F1-score | 22.7% | 100% |
| Compute time | hours of GPU training | < 15 ms per tile on a laptop, no training |

The perfect scores apply to this curated 50-pair set (pure paddy tiles, no settlements). Results on
unfiltered imagery have not been measured. Full numbers are in [`results/metrics_report.json`](results/metrics_report.json).

| Successful harvest | Flood failure | Drought failure |
|---|---|---|
| ![](results/sample_sukses_panen.png) | ![](results/sample_gagal_banjir.png) | ![](results/sample_gagal_kekeringan.png) |

## Features

- **Live detector:** pick any of the 50 fields and see before/after images, masks, classification and yield
- **Upload your own image pair** for analysis (`POST /api/upload_analyze`)
- **Masking evidence** and **ablation study** tabs
- Offline gallery of all 50 processed pairs: [`results/viewer_inspeksi_50_pasang.html`](results/viewer_inspeksi_50_pasang.html)

## Tech stack

Python · OpenCV · NumPy · FastAPI · Jinja2 · Uvicorn · Matplotlib

## Getting started

```bash
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
# open http://127.0.0.1:8000
```

Windows users can also double-click `run.bat`. To re-run the evaluation:

```bash
python src/evaluate_ablation.py
```

## Repository layout

```
main.py                 FastAPI app (dashboard + /api/analyze, /api/upload_analyze)
src/pcd_pipeline.py     Core pipeline: HSV/CLAHE, masking, decision tree, yield
src/evaluate_ablation.py  Baseline vs. proposed method on 50 pairs
templates/              Dashboard UI
dataset/                Metadata and ground truth for the 50 pairs
semua_dataset_gambar/   The 100 satellite images + CSV (coordinates, area, yield, trucks)
results/                Charts, sample figures, metrics, 50 per-pair process cards
docs/PAPER.md           Full paper (Indonesian)
```

Paper drafts (.docx), the presentation script and a zip of the dataset are in the
[**paper-v1 release**](https://github.com/muhammadluthfi210869/pcd-pemetaan-panen-padi-satelit/releases/tag/paper-v1).
Reference paper: Bellis et al. (2022), *Frontiers in Plant Science* 13:716506, [doi:10.3389/fpls.2022.716506](https://doi.org/10.3389/fpls.2022.716506).

## What I learned / key decisions

- **Explainable over black-box.** A deterministic pipeline runs instantly on a laptop and every decision can be traced back to a threshold, which mattered more for this use case than squeezing out accuracy with a CNN.
- **Fix the input before the model.** Most errors came from lighting and from water/mud, not from classification. Normalising only the V channel and masking by surface physics gave the biggest gains in the ablation study.
- **Turn research into a tool.** Wrapping the pipeline in a FastAPI dashboard with image upload made the result usable by non-technical people, not just reproducible in a notebook.
- **Be honest about evaluation scope.** A curated 50-pair set proves the method works on clean paddy tiles. Testing on noisy, mixed land use is the obvious next step.

<sub>The original Indonesian README is kept in [`docs/README_ID.md`](docs/README_ID.md).</sub>
