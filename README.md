# AI for Physics

Machine learning and artificial intelligence for computational physics, materials science, and atomistic modelling.

This repository develops a progressive AI-for-science workflow, starting from interpretable materials machine learning and advancing toward graph neural networks, equivariant models, machine-learned interatomic potentials, active learning, and AI models for time-dependent quantum dynamics.

## Background

My research background is in computational materials physics, real-time time-dependent density functional theory (RT-TDDFT), electronic structure, ultrafast magnetism, quantum transport, 2D materials, and spintronics.

The objective of this repository is to connect that physics foundation with modern machine learning and AI methods.

---

## Project 01: Materials Property Prediction

**Notebook:** [`notebooks/01_materials_ml_basics.ipynb`](notebooks/01_materials_ml_basics.ipynb)

A composition-based machine-learning workflow for predicting experimentally measured material band gaps using the Matbench experimental band-gap dataset.

### Workflow

**Chemical composition → Magpie materials descriptors → Random Forest classification/regression → model validation → prediction analysis**

### Methods

- Pymatgen
- Matminer
- scikit-learn
- Random Forest classification
- Random Forest regression
- Train/test validation
- Error analysis

### Key observations

The dataset contains both zero-gap and finite-gap materials.

A two-stage approach was investigated:

1. Classify materials as zero-gap or finite-gap.
2. Predict the magnitude of the band gap for finite-gap materials.

For the finite-gap regression problem, the Random Forest achieved approximately:

- **MAE:** 0.40 eV
- **RMSE:** 0.65 eV
- **R²:** 0.80

---

## Project 02: Explainable Machine Learning for Materials

**Notebook:** [`notebooks/02_model_interpretability.ipynb`](notebooks/02_model_interpretability.ipynb)

This project investigates *why* the machine-learning model makes its predictions rather than treating the model as a black box.

### Explainability methods

- Random Forest built-in feature importance
- Permutation feature importance
- Descriptor correlation analysis
- SHAP global interpretation
- SHAP local interpretation
- Systematic analysis of model successes and failures

### Main result

Atomic-size, electronegativity, and valence-electron descriptors were among the most influential composition features for band-gap prediction.

Across built-in importance, permutation importance, and SHAP analysis, covalent-radius information emerged as a particularly important descriptor in the trained model.

SHAP analysis also showed that the direction and magnitude of feature contributions vary strongly between individual materials.

### Model failure analysis

Local SHAP explanations were used to compare:

- A nearly exact prediction
- The largest band-gap underprediction
- The largest overprediction

These cases demonstrate an important limitation of composition-only machine learning: chemical composition descriptors do not explicitly represent crystal structure, local atomic environments, magnetic order, or detailed electronic structure.

This motivates the next stage of the project: structure-aware machine learning and graph neural networks.

---

## Repository Structure

```text
AI-for-Physics/
├── README.md
├── requirements.txt
├── data/
├── notebooks/
│   ├── 01_materials_ml_basics.ipynb
│   └── 02_model_interpretability.ipynb
├── src/
└── results/
```
---

## Technology Stack

### Machine Learning

- Python
- NumPy
- Pandas
- scikit-learn
- SHAP

### Materials Informatics

- Pymatgen
- Matminer
- ASE

### Scientific Computing

- JupyterLab
- Matplotlib
- Git and GitHub

---

## AI-for-Physics Roadmap

### Completed

- [x] Materials datasets and preprocessing
- [x] Composition-based descriptors
- [x] Regression and classification
- [x] Random Forest models
- [x] Model validation and error analysis
- [x] Feature importance
- [x] Permutation importance
- [x] SHAP global interpretation
- [x] SHAP local interpretation
- [x] Analysis of model failures

### Next stages

- [ ] Cross-validation and uncertainty quantification
- [ ] Applicability-domain analysis
- [ ] Candidate ranking and materials screening
- [ ] PyTorch deep learning
- [ ] Graph neural networks
- [ ] E(3)-equivariant atomistic models
- [ ] Machine-learned interatomic potentials
- [ ] Active-learning-driven materials discovery
- [ ] AI for magnetic and 2D material interfaces
- [ ] AI surrogate models for RT-TDDFT

---

## Research Direction

The long-term objective is to combine:

**First-principles physics + atomistic modelling + modern artificial intelligence**

for predictive modelling and discovery of quantum, magnetic, and low-dimensional materials.

Particular research interests include:

- Magnetic and 2D material interfaces
- Exchange interactions and magnetic anisotropy
- Spin-dependent quantum transport
- Machine-learned interatomic potentials
- AI-assisted materials screening
- Surrogate models for computationally expensive first-principles and time-dependent simulations

---

## Author

**Mohamed F. Elhanoty, PhD**

Research Scientist | AI for Physical Sciences | Computational Materials Physics | RT-TDDFT | Quantum Materials | Spintronics

- [GitHub Profile](https://github.com/MohamedElhanoty)
- [Google Scholar](https://scholar.google.com/citations?user=G3Z2KWoAAAAJ)
