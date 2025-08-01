### BreastMRI-LVI: Radiomics and Deep Learning Pipelines for Predicting Lymphovascular Invasion in Breast Cancer

 

This repository contains the implementation scripts and illustrative datasets for the research study: 

“DCE-MRI-based Multi-Modality Modeling for Preoperative Prediction of Lymphovascular Invasion in Breast Cancer”

which focuses on predicting lymphovascular invasion (LVI) in breast cancer using DCE-MRI-based radiomics and deep learning models.

We aim to promote transparency, reproducibility, and reuse by providing modular code, sample data, and full documentation.

 

**Repository Structure**

BreastMRI-LVI/
 ├── radiomics/
 │ └── radiomics_feature_extraction.ipynb
 ├── deep_features/
 │ └── deep_feature_extraction.ipynb
 ├── models/
 │ ├── ml_model_training.ipynb
 │ └── dl_model_training.ipynb
 ├── data_samples/
 │ ├── example_001.nii.gz
 │ ├── mask_001.nii.gz
 │ └── label.csv
 ├── README.md
 ├── requirements.txt
 ├── LICENSE



 **Modules Description**

1. Radiomics Feature Extraction (`radiomics_feature_extraction.ipynb`)

\- Extracts traditional radiomics features using the PyRadiomics library.

\- Works on intra- and peritumoral regions of DCE-MRI images.

\- Outputs `.csv` feature matrices for downstream machine learning models.

 

2. Deep Feature Extraction (`deep_feature_extraction.ipynb`)

\- Uses pretrained CNNs (e.g., ResNet) to extract high-level semantic features.

\- Supports batch processing and global average pooling.

\- Outputs `.npy` or `.csv` feature vectors for model fusion or analysis.

 

3. Machine Learning Model Training (`ml_model_training.ipynb`)

\- Implements classical machine learning algorithms: SVM, XGBoost, Random Forest.

\- Includes feature selection (LASSO, mRMR), 5-fold cross-validation, and performance evaluation.

\- Suitable for radiomics, deep features, or hybrid input fusion.

 

4. Deep Learning Model Training (`dl_model_training.ipynb`)

\- Trains an end-to-end CNN model using PyTorch for binary classification (LVI+ vs LVI−).

\- Includes image preprocessing, data augmentation, training logs, and checkpoint saving.

\- Outputs performance metrics and saved `.pt` model weights.

 

Sample Data (Anonymized)

 

To protect patient privacy, full datasets are not publicly released. However, the `data_samples/` folder provides representative examples:

 

\- 10 anonymized DCE-MRI images in `.nii.gz` format 

\- Corresponding tumor segmentation masks (intra- and peritumoral) 

\- A `label.csv` file containing LVI ground truth labels (0 = negative, 1 = positive)

 

Researchers may replace these with their own datasets following the same format and folder structure.

 

Getting Started

 

Environment Setup

 

This repository was developed with Python 3.8. The recommended installation method is via `conda`:

 

\```bash

conda create -n breastMRI python=3.8

conda activate breastMRI

pip install -r requirements.txt

 

 

**License**

This project is licensed under the MIT License.
 See the LICENSE file for more information.

 

 

 

**Contact**

For questions, collaborations, or access to extended datasets, please contact authors.

 

**Acknowledgements**

This work was supported by OnekeyAi, which provided technical assistance, computing resources, and infrastructure for model development and validation. We also thank the Departments of Radiology and Breast Surgery at the participating medical institutions for their collaboration in data collection, annotation, and clinical guidance.

 