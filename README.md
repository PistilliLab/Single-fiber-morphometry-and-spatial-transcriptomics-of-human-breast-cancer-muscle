# Single-Fiber Morphometry and Spatial Transcriptomics of Human Breast Cancer Muscle

This repository contains all code, machine-learning models, and computational environments required to reproduce the single-fiber morphometry and spatial transcriptomics analyses described in:

*Mizener et al. "Single-fiber morphometry and spatial transcriptomics reveal selective oxidative muscle fiber atrophy in non-metastatic breast cancer."*

## Repository Contents:

- Spatial transcriptomics analysis notebooks
- Single-fiber morphometry analysis notebooks
- Machine-learning models used for segmentation quality and muscle fiber-type classification
- Reproducibility environments for all analyses

## Data Availability

Input datasets are hosted separately on Zenodo.

- Spatial Transcriptomics (https://doi.org/10.5281/zenodo.19825818)
- Single Fiber Morphometry (https://doi.org/10.5281/zenodo.19858383)

The associated Zenodo records are currently under preparation and will be made publicly available upon publication of the manuscript.

Automated download and data-validation utilities are currently under development and will be added in a future repository update.

## Repository Structure

```text
Single-fiber-morphometry-and-spatial-transcriptomics-of-human-breast-cancer/
├── README.md
├── metadata/
│
├── data/
│   ├── single_fiber_morphometry/
│   │   ├── demo/
│   │   │   ├── demo_images/
│   │   │   └── demo_segmentation_inference_outputs/
│   │   ├── images/
│   │   ├── segmentation_inference_outputs/
│   │   └── training/
│   │       └── user_training_data/
│   │           ├── images_for_annotation/
│   │           └── morphometric_training_data/
│   │
│   └── spatial_transcriptomics/
│       ├── images/
│       ├── initial_h5ad/
│       └── processed_h5ad/
│
├── models/
│   ├── fiber_typing/
│   │   ├── fiber_typing_model.joblib
│   │   └── fiber_typing_training_meta.json
│   ├── segmentation/
│   │   ├── segmentation_model.joblib
│   │   └── segmentation_training_meta.json
│   └── user_trained_models/
│       ├── fiber_typing/
│       └── segmentation/
│
├── notebooks/
│   ├── single_fiber_morphometry/
│   │   ├── Training_Image_Selection.ipynb
│   │   ├── Model_Training.ipynb
│   │   ├── Model_Validation.ipynb
│   │   ├── Single-Fiber_Morphometry_Segmentation_and_Inference.ipynb
│   │   └── Single-Fiber_Morphometry_Statistical_Analysis_and_Figures.ipynb
│   │
│   └── spatial_transcriptomics/
│       ├── Muscle_Spatial_Transcriptomics_Primary_Analysis.ipynb
│       └── Muscle_Spatial_Transcriptomics_Figures.ipynb
│
├── results/
│   ├── single_fiber_morphometry/
│   │   ├── Figure_1/
│   │   ├── Supplementary_Figure_1/
│   │   └── Supplementary_Figure_2/
│   │
│   └── spatial_transcriptomics/
│       ├── DE_Analysis/
│       ├── GSEA/
│       ├── Figure_2/
│       ├── Figure_3/
│       ├── Figure_4/
│       ├── Supplementary_Figure_4/
│       ├── Supplementary_Figure_5/
│       └── Supplementary_Figure_6/
│
├── single_fiber_morphometry_environment.yml
└── spatial_transcriptomics_environment.yml
```

## Computational Environments

This repository relies on two separate computational environments. Conda environment files are provided to recreate each environment:

- spatial_transcriptomics_environment.yml
- single_fiber_morphometry_environment.yml

All notebooks in the notebooks/spatial_transcriptomics directory utilize the spatial_transcriptomics_environment.yml environment.

All notebooks in the notebooks/single_fiber_morphometry directory utilize the single_fiber_morphometry_environment.yml environment.

## Analysis Workflows

### Spatial Transcriptomics

1. Download the required datasets from Zenodo (https://doi.org/10.5281/zenodo.19825818)
2. Run the Muscle_Spatial_Transcriptomics_Primary_Analysis.ipynb notebook
3. Run the Muscle_Spatial_Transcriptomics_Figures.ipynb notebook

### Single Fiber Morphometry

1. Download the required datasets from Zenodo (https://doi.org/10.5281/zenodo.19858383)
2. Run the Single-Fiber_Morphometry_Segmentation_and_Inference.ipynb notebook
3. Run the Single-Fiber_Morphometry_Statistical_Analysis_and_Figures.ipynb notebook

The Model_Validation.ipynb notebook reproduces the machine-learning validation analyses that appear in *Mizener et al. "Single-fiber morphometry and spatial transcriptomics reveal selective oxidative muscle fiber atrophy in non-metastatic breast cancer."* Supplementary Figure 1 and can be run without any dependencies on other notebooks. It only requires the training and testing morphometric datasets to be downloaded from Zenodo (https://doi.org/10.5281/zenodo.19858383).

The Model_Training.ipynb and Training_Image_Selection.ipynb notebooks reproduce workflows from the *Mizener et al.* publication, but will not directly produce identical outputs using the publicly available datasets. They are primarily provided to document the training workflows used in the publication and to facilitate development of custom single-fiber morphometry machine-learning models using user-supplied training data.