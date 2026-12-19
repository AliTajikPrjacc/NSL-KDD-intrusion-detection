# NSL-KDD Intrusion Detection

[![CI](https://github.com/AliTajikPrjacc/NSL-KDD-intrusion-detection/actions/workflows/ci.yml/badge.svg)](https://github.com/AliTajikPrjacc/NSL-KDD-intrusion-detection/actions/workflows/ci.yml)

Machine-learning intrusion detection on the NSL-KDD benchmark: classify network connections as **normal or malicious** from protocol, service, flag, byte-count and connection-statistic features.

## What this project does
- Custom ARFF → CSV loader for `KDDTrain+.arff` / `KDDTest+.arff` with official NSL-KDD feature names
- One-hot encoding of categorical features, numerical scaling, and train/test column alignment
- Class-imbalance handling with **SMOTE**
- Model comparison with precision, recall, F1-score, confusion matrices and feature-importance plots

## Tech stack
Python · pandas · NumPy · scikit-learn · imbalanced-learn · matplotlib · Jupyter

## Models compared
Logistic Regression · Decision Tree · Random Forest · Support Vector Machine — evaluated with 5-fold cross-validation.

## Results
Each model is evaluated on precision, recall, F1-score and confusion matrix in the notebook. No single headline metric is quoted here yet; a verified results table from a clean re-run is planned rather than quoting numbers that cannot be reproduced from this repo.

## Project structure
```
NSL-KDD-intrusion-detection/
├── KDD_notebook.ipynb   # preprocessing, training and evaluation
├── data/                # NSL-KDD ARFF files
└── requirements.txt
```

## How to run
```bash
git clone https://github.com/AliTajikPrjacc/NSL-KDD-intrusion-detection.git
cd NSL-KDD-intrusion-detection
pip install -r requirements.txt
jupyter notebook KDD_notebook.ipynb
```
Then run the notebook cells in order: load → encode → SMOTE → scale → train → evaluate.

## Dataset
NSL-KDD (`KDDTrain+.arff` / `KDDTest+.arff`), a cleaned successor to the KDD Cup 1999 intrusion-detection dataset.

---

**Author:** Ali Usman Tajik — software engineer (full-stack, AI/ML, DevSecOps), Mardan, Pakistan.  
**Contact:** aliktajik@gmail.com · [LinkedIn](https://www.linkedin.com/in/ali-tajik-b6a3ba3aa) · [GitHub](https://github.com/AliTajikPrjacc)
