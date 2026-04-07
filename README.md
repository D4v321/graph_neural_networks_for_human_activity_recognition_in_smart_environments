# Experimental Pipeline Notebooks

This repository contains the experimental pipeline used in the conference paper:

**"Graph Neural Networks for Human Activity Recognition in Smart Environments"**

The repository provides a reproducible, notebook-based pipeline for running all experiments presented in the paper end-to-end.

---

## Pipeline Overview

The experiments are organized as a sequence of Jupyter notebooks.  
Run them in the following order:

1. `01_Dataset_Preprocessing.ipynb`
  - Downloads/loads the selected CASAS dataset.
  - Applies preprocessing and saves a preprocessed CSV.
2. `02_Automatic_Room_Adjacency.ipynb`
  - Builds an automatic room adjacency matrix from sensor activation transitions.
  - Saves a binary adjacency matrix used downstream.
3. `03_Create_Graphs.ipynb`
  - Converts the preprocessed data into graph samples.
  - Saves serialized graph datasets (`.pt`) for training.
4. `04_HPO_and_Train_GNN.ipynb`
  - Runs hyperparameter optimization (Optuna).
  - Trains GNN models (GCN, GAT, and GAT-LSTM).
  - Stores model artifacts and training parameters.
5. `05_Evaluation.ipynb`
  - Loads trained models and parameters.
  - Computes evaluation metrics and visual diagnostics (including confusion matrices).

---

## Scope of This Repository

This codebase corresponds specifically to the **conference version of the work** and is intended to:

- Reproduce the experiments reported in the paper
- Provide transparency into the modeling and evaluation pipeline
- Support further research and extension of graph-based HAR methods

---

## Runtime Environment

The notebooks are designed to run in **Google Colab** using **Google Drive** for storage.

Before running:

- Mount Google Drive in Colab
- Update dataset/model/output paths in each notebook (`# Parameters` section)
- Ensure dependencies install successfully in the setup cells

---

## Quick Start

1. Open `01_Dataset_Preprocessing.ipynb`
2. Set:
  - dataset (e.g., HH111 or HH101)
  - output paths
3. Run all cells
4. Repeat for notebooks `02` to `05` in sequence

Do not skip steps unless corresponding outputs already exist and paths are correctly set.

---

## Reproducibility Notes

- A fixed random seed is used (`SEED = 42`)
- Ensure consistency across notebooks for:
  - `WINDOW_SIZE`
  - `PRED_FREQ`
  - adjacency configuration
  - dataset selection
- If preprocessing settings are modified, regenerate all downstream artifacts starting from notebook `03`

---

## Acknowledgment

This work is part of the **IntelLight project (TKI HTSM)** and was conducted at **TU Eindhoven (TU/e)** in collaboration with **Signify**.