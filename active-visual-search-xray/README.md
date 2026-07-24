# Active Visual Search for Chest X-ray Abnormalities

This repository contains an AI medical-imaging project that explores whether a model can inspect high-resolution chest X-rays through selected image crops rather than processing every region equally.

## Current project scope

- **Dataset:** VinBigData Chest X-ray Abnormalities Detection
- **Image format:** High-resolution chest X-rays, including DICOM images
- **Labels:** Abnormality labels and bounding-box annotations from `train.csv`
- **Core idea:** Compare a crop-based active visual-search strategy with simpler crop-selection baselines
- **Current stage:** Dataset inspection, label analysis, DICOM visualization, and preprocessing design

## Planned research question

How effectively can an active visual-search system identify abnormalities in high-resolution chest X-rays by learning which image regions to inspect?

This wording may be refined as the model and evaluation plan become more specific.

## Repository structure

```text
active-visual-search-xray/
├── data/
│   ├── raw/          # Original local dataset files; not uploaded to GitHub
│   ├── processed/    # Generated crops and processed data; not uploaded
│   └── metadata/     # Small metadata tables that are safe to track
├── notebooks/
│   ├── 01_dataset_inspection.ipynb
│   ├── 02_preprocessing_and_crops.ipynb
│   ├── 03_baseline_model.ipynb
│   ├── 04_active_search_model.ipynb
│   ├── 05_evaluation.ipynb
│   └── 06_final_analysis.ipynb
├── src/              # Reusable Python code moved out of notebooks later
├── models/           # Saved model weights; large files are ignored
├── figures/          # Final graphs and visualizations
├── results/          # Metrics and experiment summaries
├── poster/           # Poster or presentation materials
├── .gitignore
├── requirements.txt
└── README.md
```

## Notebook plan

1. **Dataset inspection:** Load `train.csv`, inspect labels and bounding boxes, and display sample DICOM images.
2. **Preprocessing and crops:** Normalize images, define crop extraction, and verify coordinates.
3. **Baseline model:** Train a simple full-image or fixed-crop baseline.
4. **Active-search model:** Implement the learned region-selection approach.
5. **Evaluation:** Compare models using appropriate classification and localization metrics.
6. **Final analysis:** Summarize results, limitations, and conclusions.

## Data policy

The full VinBigData dataset is not stored in this repository. Dataset files are kept locally or in cloud storage because they are large and may be governed by dataset-specific access and usage terms.

## Current next steps

- Verify that the dataset files load correctly
- Inspect the columns and class distribution in `train.csv`
- Display representative DICOM images with their bounding boxes
- Select the four target findings
- Finalize the comparison baseline and evaluation metrics
