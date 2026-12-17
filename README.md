# Sequence-Based Protein–Protein Interaction Prediction

## Overview

This repository presents a sequence-based deep learning pipeline for binary protein–protein interaction (PPI) prediction.

The workflow combines Lempel–Ziv (LZ)-based negative sample selection, Conjoint Triad (CT) protein sequence representation, and a dual-input CNN–LSTM architecture.

The main objective is to demonstrate how protein interaction data and protein sequences can be processed, represented, and used to train a deep learning model for distinguishing interacting from non-interacting protein pairs.

The repository provides representative implementations of the main computational stages of the research workflow. It is organized into five Jupyter notebooks, each covering a specific stage of the pipeline.

**The original research was conducted using a substantially larger dataset. This repository provides a smaller representative dataset to make the implementation easier to explore and run. The example dataset is intended to demonstrate the workflow rather than reproduce the full-scale experiments.**




## Methodology

The pipeline consists of five computational stages:

1. **LZ Distance Calculation:** Pairwise Lempel–Ziv distances are calculated between protein sequences belonging to different subcellular localization groups.
2. **Negative Sample Selection:** Candidate non-interacting protein pairs are selected from the precomputed LZ distance matrices using a distance threshold.
3. **Conjoint Triad Representation:** Protein sequences are converted into numerical feature matrices using the Conjoint Triad encoding method.
4. **Model Training:** A dual-input CNN–LSTM model is trained using the encoded representations of protein pairs.
5. **Model Evaluation:** The trained model is evaluated using classification metrics, confusion matrices, and ROC-AUC analysis.

## Data Sources and Preparation

### 1. Positive Protein–Protein Interaction Pairs

Positive interaction pairs are obtained from the **STRING database**.

**For this repository, a representative sample of 100 positive interaction pairs is provided.**

The amino acid sequences corresponding to the interacting proteins are prepared as two separate FASTA files:

- `InteractedPairOne.fasta`
- `InteractedPairTwo.fasta`

The records in these two files must correspond to the same interaction pairs and remain in the same order. The first record in one file and the first record in the other file represent the two proteins in the same interaction pair.

Place these files in:

`data/raw/positive_interactions/`

**The original research used a substantially larger positive interaction dataset. Only a small sample is included here to facilitate testing and demonstration.**

**Important:** The repository uses the prepared FASTA files as input. Downloading and filtering the original STRING interaction data and retrieving the corresponding protein sequences are not automated by the notebooks.

### 2. Protein Sequences for Negative Sample Selection

Negative candidate pairs are constructed using human protein sequences grouped by subcellular localization.

The protein sequences are obtained from **UniProt** and organized into seven localization-specific FASTA files. **For this repository, 20 protein sequences are provided for each localization group.**

- Cytoplasm — `cytoplasm.fasta`
- Endoplasmic Reticulum — `endoplasmicReticulum.fasta`
- Golgi Apparatus — `golgiApparatus.fasta`
- Lysosome — `lysosome.fasta`
- Mitochondrion — `mitochondrion.fasta`
- Peroxisome — `peroxisome.fasta`
- Nucleus — `nucleus.fasta`

Place all seven files in:

`data/raw/subcellular_localization/`

These localization groups are used to generate candidate negative protein pairs by comparing proteins from different groups.

**The example localization files contain 140 protein sequences in total. They are provided specifically for running the LZ-based negative sample selection workflow on a smaller dataset.**

### 3. LZ-Based Negative Sample Selection

Pairwise distances are calculated for all combinations of the seven localization groups, resulting in **21 distance matrices**.

The negative sampling stage uses a distance threshold of **0.95**. Candidate pairs satisfying this threshold are collected, and **negative pairs are randomly selected to match the number of positive interaction pairs, provided that a sufficient number of candidate pairs is available.**

**The negative pairs are generated from the example localization-specific FASTA files through the LZ-based selection procedure. They are not supplied as a preselected negative-pair dataset.**

The selected pairs are matched with their corresponding protein records to retrieve their identifiers, descriptions, amino acid sequences, and localization information.

The resulting negative dataset contains **100 protein pairs** and is saved as:

`data/processed/negative_pairs.csv`

**Keeping the number of negative pairs equal to the number of positive pairs provides a balanced example dataset for the binary classification task. A fixed random state (42) is used for reproducibility.**

### 4. Dataset Construction

Positive and negative protein pairs are processed separately using the Conjoint Triad representation.

The resulting feature arrays are combined to construct the binary classification dataset:

- Positive interaction pairs are assigned label **1**.
- Negative interaction pairs are assigned label **0**.

**The example dataset contains 200 protein pairs in total: 100 positive and 100 negative pairs.**

The encoded protein representations and corresponding labels are saved as:

- `data/processed/X_protein1.npy`
- `data/processed/X_protein2.npy`
- `data/processed/y.npy`

These arrays are used as input to the model training stage.

## Repository Structure
```text
PPI-Prediction/
│
├── notebooks/
│   ├── 01_lz_distances_demo.ipynb
│   ├── 02_random_negative_sampling_after_LZ.ipynb
│   ├── 03_conjoint_triad.ipynb
│   ├── 04_model_training.ipynb
│   └── 05_baseline_model_evaluation.ipynb
│
├── data/
│   └── raw/
│       ├── positive_interactions/
│       │   ├── InteractedPairOne.fasta
│       │   └── InteractedPairTwo.fasta
│       │
│       └── subcellular_localization/
│           ├── cytoplasm.fasta
│           ├── endoplasmicReticulum.fasta
│           ├── golgiApparatus.fasta
│           ├── lysosome.fasta
│           ├── mitochondrion.fasta
│           ├── peroxisome.fasta
│           └── nucleus.fasta
│
├── .gitignore
└── README.md
```



**The example FASTA files are included in the repository. Intermediate data, trained model files, and evaluation outputs are generated during execution and are not included by default.**

## Notebook Descriptions

### 01 — LZ Distance Calculation

`01_lz_distances_demo.ipynb`

Calculates pairwise Lempel–Ziv distances between protein sequences from different subcellular localization groups.

The notebook includes:

- Loading the seven localization-specific FASTA files.
- Organizing protein identifiers, descriptions, sequences, and localization labels.
- Computing Lempel–Ziv complexity and pairwise distance.
- Distance calculation using all available sequences.
- Exporting the 21 distance matrices to an Excel workbook.

**The small-scale demonstration is intended to verify the workflow with reduced computational requirements. When using the example dataset provided in this repository, the full calculation uses the available 20 sequences per localization group.**

**Output:** `data/processed/distances.xlsx`

### 02 — LZ-Based Negative Sample Selection

`02_random_negative_sampling_after_LZ.ipynb`

Loads the precomputed LZ distance matrices and selects negative protein pairs.

The notebook includes:

- Loading the distance matrices from the Excel workbook.
- Identifying candidate pairs using the LZ distance threshold of 0.95.
- **Random selection of negative pairs, with the sample size set equal to the number of positive interaction pairs.**
- Matching selected protein identifiers with their corresponding FASTA records.
- Retrieving protein descriptions, sequences, and localization information.
- Exporting the final negative pair dataset.

**A fixed random state (42) is used to ensure reproducibility of the selection process.**

**Output:** `data/processed/negative_pairs.csv`

### 03 — Conjoint Triad Representation

`03_conjoint_triad.ipynb`

Converts the amino acid sequences of positive and negative protein pairs into numerical representations using the Conjoint Triad method.

The method groups the 20 standard amino acids into seven physicochemical classes. Overlapping three-residue combinations are counted to construct a **7 × 49 frequency matrix** for each protein sequence.

Row-wise Min–Max normalization is applied to the frequency matrix, resulting in a 343-dimensional representation.

The notebook processes positive and negative pairs separately, assigns binary labels, and combines the resulting arrays into the final dataset.

**Outputs:**

- `data/processed/X_protein1.npy`
- `data/processed/X_protein2.npy`
- `data/processed/y.npy`

### 04 — Model Training

`04_model_training.ipynb`

Loads the encoded protein representations and prepares the data for model training.

The notebook includes:

- Joint shuffling of protein representations and labels.
- Stratified training, validation, and test splitting (70%, 15%, and 15%).
- Reshaping the 343-dimensional representations for the neural network.
- Construction of a dual-input CNN–LSTM architecture.
- Model training with early stopping.
- Saving the trained baseline model and the dataset splits.

The two protein representations are processed through parallel CNN–LSTM branches. Their learned features are combined to predict whether the corresponding protein pair interacts.

**Outputs:**

- `data/processed/splits/`
- `models/baseline_cnn_lstm.h5`

### 05 — Baseline Model Evaluation

`05_baseline_model_evaluation.ipynb`

Evaluates the trained baseline CNN–LSTM model using the saved training, validation, and test datasets.

The notebook includes:

- Loading the trained model and dataset splits.
- Generating predictions for each dataset split.
- Calculating classification reports.
- Visualizing confusion matrices.
- Calculating and plotting the ROC curve.
- Computing the ROC-AUC score.
- Saving evaluation results.

**Outputs:**

- `results/baseline_cnn_lstm_roc.png`
- `results/baseline_cnn_lstm_roc.npy`

Generated Outputs

The data/processed/, models/, and results/ directories are created as needed when the notebooks are executed. They are not required to be present in the initial repository structure.

The notebooks save their generated files in the following locations:

Directory                            Generated files

data/processed/                      LZ distance matrices, negative pair dataset, and CT feature arrays

data/processed/splits/               Training, validation, and test datasets

models/                              Trained baseline CNN–LSTM model

results/                             ROC curve plot and ROC data

Run the notebooks in the specified order to generate the required intermediate files and outputs.

## Execution Order

To run the complete workflow, execute the notebooks in the following order:

1. `01_lz_distances_demo.ipynb`
2. `02_random_negative_sampling_after_LZ.ipynb`
3. `03_conjoint_triad.ipynb`
4. `04_model_training.ipynb`
5. `05_baseline_model_evaluation.ipynb`

Before starting, provide the required FASTA files in the directories described in the Data Sources and Preparation section.

**For the example workflow, use the FASTA files provided in the repository. Notebook 01 generates the LZ distance matrices from the available localization sequences, which are then used by Notebook 02 to generate the negative pairs.**


## Implementation Scope

This repository focuses on representative implementations of the main computational stages of the PPI prediction workflow. 

**The smaller example dataset is intended to make the workflow accessible and easier to execute. Results obtained using this sample dataset should not be interpreted as a reproduction of the full-scale experimental results reported in the original research.**

## Requirements

The implementation uses:

- Python
- Jupyter Notebook
- Biopython
- NumPy
- Pandas
- Scikit-learn
- TensorFlow / Keras
- Matplotlib
- Seaborn
