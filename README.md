# RicePheno-3V4S: Multi-Varietal, Multi-Stage, Multi-Sensor Rice Phenotyping Pipeline

This repository contains the metadata curation, canopy-aware image preprocessing, and deep-learning benchmark validation notebooks for the **RicePheno-3V4S** rice (*Oryza sativa* L.) phenotyping dataset, spanning **3 cultivars**, **4 cardinal growth stages**, and **3 imaging sensor platforms**.

---

## Table of Contents

- [Dataset Overview](#dataset-overview)
- [Repository Notebooks](#repository-notebooks)
  - [1. `RicePheno3V4S_Metadata_Generator.ipynb`](#1-ricepheno3v4s_metadata_generatoripynb)
  - [2. `RicePheno3V4S_SmartCropping_Process.ipynb`](#2-ricepheno3v4s_smartcropping_processipynb)
  - [3. `RicePheno3V4S_Validation.ipynb`](#3-ricepheno3v4s_validationipynb)
- [Environment & Dependencies](#environment--dependencies)
- [Quick Start](#quick-start)
- [Expected Dataset Folder Layout](#expected-dataset-folder-layout)

---

## Dataset Overview

**RicePheno-3V4S** captures rice canopy imagery under field conditions across:

| Dimension | Values |
| --- | --- |
| **Cultivars (3)** | `CO-51` (`CO51`), `CR1009`, `IW-Ponni` (`IWPonni`) |
| **Growth Stages (4)** | `ActiveTillering` (`AT`), `PanicleInitiation` (`PI`), `Flowering` (`FL`), `Harvesting` (`HA`) |
| **Sensor Platforms (3)** | `DSLR`, `Mobile`, `UAV` |
| **Plots & Sessions** | 3 physical cultivar plots (`PLOT_CO51`, `PLOT_CR1009`, `PLOT_IWPonni`), 12 `(Variety, Stage)` acquisition events, 36 `(Stage, Variety, Sensor)` session groups |

### Authoritative 12-Session Acquisition Schedule

| Cultivar | Active Tillering | Panicle Initiation | Flowering | Harvesting |
| --- | --- | --- | --- | --- |
| **CO-51** | `2025-11-25` | `2025-12-11` | `2026-01-05` | `2026-02-05` |
| **IW-Ponni** | `2025-11-25` | `2025-12-20` | `2026-01-13` | `2026-02-17` |
| **CR1009** | `2025-12-06` | `2026-01-05` | `2026-01-13` | `2026-02-17` |

### Dataset Releases (`5,003` Primary Archive & `6,045` Processed Release)

| Release | Scope & Format | Image Count |
| --- | --- | ---: |
| **Primary Curated Dataset (`RicePheno-3V4S-Dataset`)** | Variable-resolution curated field RGB images (`>80 GB`, JPEG) | **5,003** |
| **Smart-Cropped Balanced Dataset (`RicePheno-3V4S-Dataset_Ver.1.0.0`)** | Canopy-cropped & minority-sensor balanced `512 × 512` RGB images (JPEG) | **6,045** |

#### Primary Dataset Distribution (`RicePheno-3V4S-Dataset`, `N = 5,003`)

| Cultivar | Growth Stage | DSLR | Mobile | UAV | Total |
| --- | --- | ---: | ---: | ---: | ---: |
| **CO-51** | `Active_Tillering` | 28 | 16 | 57 | 101 |
| **CO-51** | `Panicle_Initiation` | 106 | 69 | 292 | 467 |
| **CO-51** | `Flowering` | 46 | 138 | 74 | 258 |
| **CO-51** | `Harvesting` | 166 | 211 | 213 | 590 |
| **CR1009** | `Active_Tillering` | 69 | 12 | 294 | 375 |
| **CR1009** | `Panicle_Initiation` | 92 | 131 | 126 | 349 |
| **CR1009** | `Flowering` | 173 | 242 | 207 | 622 |
| **CR1009** | `Harvesting` | 130 | 179 | 164 | 473 |
| **IW-Ponni** | `Active_Tillering` | 26 | 79 | 56 | 161 |
| **IW-Ponni** | `Panicle_Initiation` | 196 | 74 | 264 | 534 |
| **IW-Ponni** | `Flowering` | 189 | 236 | 205 | 630 |
| **IW-Ponni** | `Harvesting` | 130 | 186 | 127 | 443 |
| **Total** | **All Stages** | **1,351** | **1,573** | **2,079** | **5,003** |

#### Growth Stage Totals Comparison (`5,003` Primary vs. `6,045` Ver.1.0.0)

| Growth Stage | Primary (`5,003`) | Primary Share (%) | Ver.1.0.0 (`6,045`) | Ver.1.0.0 Share (%) |
| --- | ---: | ---: | ---: | ---: |
| `ActiveTillering` | 637 | 12.73% | 1,071 | 17.72% |
| `PanicleInitiation` | 1,350 | 26.98% | 1,802 | 29.81% |
| `Flowering` | 1,510 | 30.18% | 1,666 | 27.56% |
| `Harvesting` | 1,506 | 30.10% | 1,506 | 24.91% |
| **Total** | **5,003** | **100.00%** | **6,045** | **100.00%** |

---

## Repository Notebooks

Run the notebooks in the order below when curating raw images, creating the balanced smart-cropped release, and reproducing validation experiments:

### 1. `RicePheno3V4S_Metadata_Generator.ipynb`

Generates structured, audited dataset metadata and leakage-safe cross-validation fold assignments from the dataset directory tree.

- **Key Capabilities:**
  - Recursively indexes supported image formats (`.jpg`, `.jpeg`, `.png`, `.tif`, `.tiff`, `.bmp`, `.webp`) while excluding metadata/cache folders.
  - Resolves cultivar, growth-stage, and sensor directory/filename aliases into canonical labels (`CO-51`, `CR1009`, `IW-Ponni`; `Active_Tillering`, `Panicle_Initiation`, `Flowering`, `Harvesting`; `UAV`, `DSLR`, `Mobile`).
  - Extracts Pillow image properties (`image_width`, `image_height`, `image_channels`, `megapixels`, `aspect_ratio`, `file_size_mb`, `image_format`, `image_mode`, `bit_depth`) and EXIF camera/capture tags (`camera_make`, `camera_model`, `datetime_original`, `focal_length_mm`, `focal_length_35mm`, `aperture_f_number`, `iso`, `exposure_time`, `exposure_bias`, `max_aperture`, `metering_mode`, `flash`, compacted `raw_exif_json`).
  - Computes `SHA-256` file hashes (`file_hash`) and assigns persistent `image_id` and `observation_id` tracked in `id_manifest.csv`.
  - Runs **`StratifiedGroupKFold`** (`n_splits=3`, `seed=42` default) grouped by `acquisition_event_id` (`plot_id + growth_stage`) and verifies zero event/session leakage across folds.
  - Audits exact byte-level duplicates, EXIF-vs-schedule date alignment, shared calendar dates across sessions, and sensor coverage.
- **Notebook Configuration Parameters (Cell 9):**
  - `DATASET_ROOT` (defaults to `DEFAULT_DATASET_ROOT`)
  - `OUTPUT_DIR_NAME = "metadata_output_v4"`
  - `N_SPLITS = 3`, `SEED = 42`
  - `SKIP_XLSX = False`, `REUSE_SCAN = False`
- **Generated Outputs (`<DATASET_ROOT>/<OUTPUT_DIR_NAME>/`):**
  - Primary tables: `metadata_v4.csv`, `metadata_v4.xlsx`, `metadata_validation_summary.json`, `id_manifest.csv`
  - Acquisition & audit reports: `acquisition_schedule_reference.csv`, `acquisition_event_audit.csv`, `sensor_coverage_by_event.csv`, `variety_stage_sensor_counts.csv`, `stage_date_consistency.csv`, `date_overlap_audit.csv`, `exact_duplicate_images.csv`, `exif_date_discrepancies.csv`, `duplicate_exif_timestamp_audit.csv`, `metadata_exception_report.csv`, `image_scan_exif.csv`
  - CV split summaries: `cv_fold_by_growth_stage.csv`, `cv_fold_by_variety.csv`, `cv_fold_by_sensor.csv`, `acquisition_event_fold_assignment.csv`

---

### 2. `RicePheno3V4S_SmartCropping_Process.ipynb`

Performs HSV canopy bounding-box extraction, minority-sensor crop augmentation, uniform resizing, and EXIF-preserving export.

- **Key Parameters:**
  - `INPUT_ROOT = "../dataset/RicePheno-3V4S-Dataset/"`
  - `OUTPUT_ROOT = "../dataset/RicePheno-3V4S-Dataset_smartcrop_balanced_5_final_exif_metadata_folderwise/"`
  - `TARGET_SIZE = 512`, `MIN_THRESHOLD = 100`, `MAX_CROPS_PER_IMAGE = 6`
- **Processing Workflow:**
  1. **Canopy ROI Detection (`get_canopy_bbox`):** Converts each BGR image to HSV and masks green canopy pixels within `[25, 40, 40]` to `[90, 255, 255]` (`cv2.inRange` + `cv2.boundingRect`), falling back to the full frame if no green region is detected.
  2. **Minority-Sensor Balancing:** Within each `(Stage, Variety)` group, if a sensor has fewer than `MIN_THRESHOLD` (`100`) images, `generate_crops` extracts the base canopy crop plus up to `5` shifted (`[-20, 20]` px) and randomly zoomed (`0.8–1.0` with `p = 0.5`) crops per image until reaching the majority sensor count (`max_count`) in that group. Sensors with `>= 100` images are kept 1:1.
  3. **EXIF-Safe Resize & Export (`save_with_exif`):** Resizes all crops/images to `512 × 512` (`cv2.INTER_AREA`) and preserves source EXIF bytes via Pillow.
  4. **Distribution Reports:** Prints before/after `Variety × Stage × Sensor` pivot tables and saves `Before_stage.png`, `Before_sensor.png`, `After_stage.png`, `After_sensor.png`, `comparison_stage.png`, and `comparison_sensor.png`.

---

### 3. `RicePheno3V4S_Validation.ipynb`

Runs automated metadata checks and leakage-free multi-architecture deep-learning classification across **4 rice growth stages** using `timm`.

- **Backbone Architectures (`MODELS`):**
  - `EfficientNet`: `tf_efficientnet_b0` (`4,012,672` trainable parameters)
  - `MobileNetV3`: `mobilenetv3_large_100` (`4,207,156` trainable parameters)
  - `ViT`: `vit_base_patch16_224` (`86,437,636` trainable parameters)
- **Splitting & Leakage Prevention:**
  - Parses `stage`, `variety`, `sensor`, `plot_id` (`{variety}_{sensor}`), and session `group_id` (`{stage}_{variety}_{sensor}`) from `DATASET_PATH`.
  - Outer holdout split via `GroupShuffleSplit(n_splits=1, test_size=0.20, random_state=42)` on `group_id` with an explicit zero-group-overlap assertion (`Dev`: `4,611` images across `28` session groups; `Test`: `1,434` images across `8` session groups).
  - Inner **5-fold `StratifiedGroupKFold`** on `dev_df` grouped by `group_id` with per-fold group-disjoint assertions.
- **Training & Hardware Modes:**
  - **Full-Scale Mode (`cuda` or `FORCE_FULL_SCALE = True`):** `IMAGE_SIZE = 512`, `BATCH_SIZE = 8`, `EPOCHS = 50`, `PATIENCE = 10`; augmentations include horizontal/vertical flips, random rotation (`30°`), `ColorJitter`, and `RandomResizedCrop(scale=(0.7, 1.0))`.
  - **CPU Optimization Mode (`cpu` with `FORCE_FULL_SCALE = False`):** `IMAGE_SIZE = 224`, `BATCH_SIZE = 16`, `EPOCHS = 25`, `PATIENCE = 2` with horizontal flip augmentation and `torch.set_num_threads(8)`.
  - Optimizer & schedule: `Adam` (`lr = 1e-4`), `CrossEntropyLoss`, `CosineAnnealingLR`, mixed-precision AMP on CUDA, and best validation accuracy checkpointing (`./validation_results/saved_models/*.pt`).
- **Generated Outputs (`RESULT_DIR = "./validation_results"`):**
  - Figures (300 DPI PNG): `dataset_balance_*.png`, `metadata_completeness_*.png`, `{Model}_FINAL_variety_acc_*.png`, `stage_sensor_accuracy_heatmap_*.png`, `stage_sensor_accuracy_grouped_bar_*.png`, `{Model}_FINAL_sensor_acc_*.png`, `final_model_comparison_*.png`
  - CSV summaries: `final_variety_accuracy.csv`, `stage_sensor_partition_counts.csv`, `oof_stage_sensor_accuracy.csv`, `final_test_results.csv`

---

## Environment & Dependencies

- **Python:** 3.10+ (CUDA-enabled PyTorch recommended for `512 × 512` training in `RicePheno3V4S_Validation.ipynb`).
- **Core Packages:**

```bash
pip install numpy pandas pillow openpyxl opencv-python tqdm matplotlib seaborn scikit-learn statsmodels torch torchvision timm
```

---

## Quick Start

1. **Place or extract the dataset** and update the path variable at the top of each notebook to match your local directory:
   - `RicePheno3V4S_Metadata_Generator.ipynb` → `DATASET_ROOT` in Cell 9
   - `RicePheno3V4S_SmartCropping_Process.ipynb` → `INPUT_ROOT` and `OUTPUT_ROOT`
   - `RicePheno3V4S_Validation.ipynb` → `DATASET_PATH` and `RESULT_DIR` in Cell 1
2. **Generate metadata & CV folds:** Run all cells in `RicePheno3V4S_Metadata_Generator.ipynb`.
3. **Run smart cropping & balancing (optional when starting from raw images):** Run `RicePheno3V4S_SmartCropping_Process.ipynb` to produce the balanced `512 × 512` EXIF-retained dataset.
4. **Run model validation:** Execute `RicePheno3V4S_Validation.ipynb` end-to-end to run the Metadata Validation Suite, 5-fold `StratifiedGroupKFold` OOF evaluation, and final held-out test benchmarking.

---

## Expected Dataset Folder Layout

`RicePheno3V4S_SmartCropping_Process.ipynb` expects a `Stage/Variety/Sensor` hierarchy (while `RicePheno3V4S_Metadata_Generator.ipynb` and `RicePheno3V4S_Validation.ipynb` scan recursively):

```text
RicePheno-3V4S-Dataset/
├── ActiveTillering/
│   ├── CO-51/
│   │   ├── DSLR/
│   │   ├── Mobile/
│   │   └── UAV/
│   ├── CR1009/
│   └── IW-Ponni/
├── PanicleInitiation/
├── Flowering/
└── Harvesting/
```
