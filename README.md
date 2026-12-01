# Blood-Brain-Barrier-BBB-Permeability-Prediction
**Machine Learning-Based Prediction of Molecular Permeability Across the Blood-Brain Barrier**

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Random%20Forest-purple)
![Field](https://img.shields.io/badge/Field-Computational%20Biology-teal)
![Status](https://img.shields.io/badge/Status-In%20Development-orange)

## Overview

The blood-brain barrier (BBB) is a highly selective biological interface that regulates the passage of substances from the bloodstream into the central nervous system.

Predicting molecular permeability across the BBB is an important challenge in computational drug discovery, particularly in the development of therapeutic compounds targeting neurological conditions.

This project explores the application of machine learning techniques to predict BBB permeability using publicly available molecular data.

A Random Forest classification model is included as part of the project, providing a foundation for exploring data-driven approaches to molecular permeability prediction.

## Objectives

- Explore molecular data associated with blood-brain barrier permeability.
- Analyze molecular representations using SMILES notation.
- Investigate machine learning approaches for binary classification.
- Explore the application of Random Forest models to BBB permeability prediction.
- Examine predictive performance and methodological limitations.
- Contribute to the intersection of artificial intelligence and computational biology.

## Dataset

The project uses a publicly available molecular dataset containing information related to blood-brain barrier permeability.

**Dataset file:** `BBBP.csv`

The dataset contains:

- 2,050 molecular records.
- Molecular identifiers and names.
- SMILES molecular representations.
- A binary target variable (`p_np`).

The dataset is used as the basis for molecular data analysis and predictive modeling.

## Machine Learning Model

The project includes a pre-trained Random Forest classifier serialized in a `.pkl` file.

**Model file:** `bbb_model.pkl`

Random Forest is an ensemble machine learning algorithm that combines multiple decision trees to perform classification tasks.

The model is included as an initial computational artifact for further analysis and evaluation.

## Technologies

- Python
- Scikit-learn
- Pandas
- NumPy
- Machine Learning
- Molecular Data Analysis
- SMILES Notation

## Project Structure

```text
bbb-permeability-prediction/
│
├── data/
├── models/
├── notebooks/
├── src/
├── results/
│
├── README.md
└── requirements.txt
```

## Development Roadmap

- [x] Initial dataset acquisition.
- [x] Initial machine learning model development.
- [x] Model serialization.
- [ ] Dataset documentation and preprocessing review.
- [ ] Molecular feature extraction documentation.
- [ ] Model evaluation and performance analysis.
- [ ] Results visualization.
- [ ] Reproducibility improvements.
- [ ] Further model development.

## Scientific Considerations

Machine learning predictions of BBB permeability depend on dataset quality, molecular representation and model validation.

Computational predictions should be interpreted within the limitations of the available data and should not be considered a substitute for experimental validation.

This project is intended for computational research and educational (training) purposes only.

## Author

**Daniela Pinzon-Mora**

AI Specialist | Data Science | Computational Research

Exploring artificial intelligence, machine learning and computational approaches to scientific problems.

---

*Exploring the intersection of machine learning, molecular science and computational drug discovery.*
