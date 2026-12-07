# AI for Physics

Machine learning and artificial intelligence for computational physics, materials science, and atomistic modelling.

This repository documents a progressive **AI-for-Science learning and research program**, starting from interpretable materials machine learning and advancing toward graph neural networks, equivariant models, machine-learned interatomic potentials, active learning, and AI models for time-dependent quantum dynamics.

---

## About

My research background is in computational condensed-matter and materials physics, with particular expertise in:

- Density Functional Theory (DFT)
- Real-Time Time-Dependent Density Functional Theory (RT-TDDFT)
- Time-dependent Kohn-Sham dynamics
- Electronic structure
- Ultrafast magnetism
- Linear and time-dependent material response
- Quantum transport
- 2D materials and heterostructures
- Spintronics

The objective of this repository is to connect this physics background with modern **machine learning, deep learning, and AI for scientific discovery**.

---

# Project 01: Machine Learning for Materials Property Prediction

**Notebook:** `notebooks/01_materials_ml_basics.ipynb`

This project develops a composition-based machine-learning workflow for predicting experimentally measured material band gaps using the Matbench experimental band-gap dataset.

## Workflow

**Chemical composition → Magpie descriptors → Machine learning → Band-gap prediction → Model validation**

The chemical formulas are converted into 132 numerical materials descriptors using Pymatgen and Matminer.

These descriptors contain statistical information about elemental properties such as:

- atomic number
- atomic mass
- covalent radius
- electronegativity
- periodic-table position
- valence-electron configuration

## Methods

- Pymatgen
- Matminer
- scikit-learn
- Random Forest classification
- Random Forest regression
- train/test validation
- error analysis

## Zero-gap vs finite-gap materials

The dataset contains both zero-gap and finite-gap materials:

- 4,604 total materials
- 2,450 zero-gap materials
- 2,154 finite-gap materials
- 53.2% zero-gap
- 46.8% finite-gap

This motivated a two-stage machine-learning strategy:

1. classify a material as zero-gap or finite-gap;
2. predict the magnitude of the band gap for finite-gap materials.

The zero-gap/finite-gap classifier achieved approximately **91% test accuracy**.

For the finite-gap regression problem, the Random Forest achieved approximately:

- **MAE:** 0.40 eV
- **RMSE:** 0.65 eV
- **R²:** 0.80

---

# Project 02: Explainable Machine Learning for Materials

**Notebook:** `notebooks/02_model_interpretability.ipynb`

A machine-learning model should not only make predictions. For scientific applications, it is also important to understand **why the model makes those predictions**.

This project investigates the physical and chemical information used by the Random Forest band-gap model.

## Explainability methods

The model is analyzed using several complementary approaches:

- Random Forest built-in feature importance
- permutation feature importance
- descriptor correlation analysis
- SHAP global interpretation
- SHAP local interpretation
- systematic analysis of model successes and failures

---

## Global Feature Importance

The analysis indicates that the model relies strongly on descriptors related to:

### Atomic size

- covalent radius
- composition-weighted covalent-radius statistics

### Chemical contrast

- electronegativity variation
- electronegativity range
- periodic-table group differences

### Valence electronic structure

- d-electron valence descriptors
- p-electron valence descriptors
- total valence-electron statistics
- unfilled valence states

### Broader elemental chemistry

- periodic-table position
- elemental melting-temperature statistics
- atomic number
- atomic mass

Across Random Forest importance, permutation importance, and SHAP analysis, **covalent-radius information emerged as a particularly influential descriptor in the trained model**.

---

# SHAP Analysis

SHAP stands for:

**SHapley Additive exPlanations**

SHAP decomposes an individual machine-learning prediction into contributions from each input feature.

For a material described by a feature vector \(x\):

\[
f(x) = E[f(X)] + \sum_j \phi_j
\]

where:

- \(f(x)\) is the model prediction;
- \(E[f(X)]\) is the baseline model prediction;
- \(\phi_j\) is the SHAP contribution of feature \(j\).

Positive SHAP values push the predicted band gap upward, while negative SHAP values push the prediction downward.

---

## Global SHAP Results

The SHAP analysis shows that the model associates:

- smaller dominant covalent radii with larger predicted band gaps;
- greater electronegativity contrast with larger predicted band gaps;
- changes in d- and p-valence electronic structure with systematic changes in predicted band gap.

These relationships describe the behavior of the trained machine-learning model and should not automatically be interpreted as proof of physical causation.

---

# Understanding Model Successes and Failures

Local SHAP analysis was performed on three representative test materials:

1. the most accurately predicted material;
2. the largest band-gap underprediction;
3. the largest band-gap overprediction.

## Nearly exact prediction

For one multicomponent material:

- Experimental band gap: approximately **0.320 eV**
- ML prediction: approximately **0.321 eV**

The model correctly identified a combination of composition descriptors that strongly pushed the prediction from the average model response toward the low-gap regime.

---

## Largest underprediction: MnF2

For MnF2:

- Experimental band gap in the dataset: **9.90 eV**
- ML prediction: approximately **3.00 eV**
- Error: approximately **−6.90 eV**

SHAP analysis shows that several descriptors correctly push the prediction toward a larger-than-average band gap.

However, composition-level descriptors alone are unable to reproduce the very large experimental value.

This illustrates an important limitation of composition-only machine learning.

The model does not explicitly know:

- crystal structure
- local atomic coordination
- bond lengths and angles
- magnetic ordering
- orbital-resolved electronic structure
- detailed electron-correlation physics

---

## Largest overprediction: RbNb4Br11

For RbNb4Br11:

- Experimental band gap: approximately **0.46 eV**
- ML prediction: approximately **2.89 eV**
- Error: approximately **+2.43 eV**

The composition descriptors collectively make this material resemble higher-gap materials within the training data, resulting in a substantial overprediction.

This provides another example where the limitation is not necessarily the regression algorithm alone, but the information available in the material representation.

---

# Main Scientific Lesson

The project demonstrates an important principle of AI for science:

> A model can only learn from the physical information contained in its representation.

Composition descriptors provide useful chemical information but cannot explicitly describe atomic geometry or local environments.

This motivates the transition from:

**composition descriptors**

to

**atomic structures → graph representations → graph neural networks**

which is a major direction of the next stage of this project.

---

# Repository Structure

```text
AI-for-Physics/
|
|-- README.md
|-- requirements.txt
|
|-- data/
|
|-- notebooks/
|   |-- 01_materials_ml_basics.ipynb
|   `-- 02_model_interpretability.ipynb
|
|-- src/
|
`-- results/
```

The public dataset itself is excluded from version control through `.gitignore`.

---

# Technology Stack

## Machine Learning

- Python
- NumPy
- Pandas
- scikit-learn
- SHAP

## Materials Informatics

- Pymatgen
- Matminer
- ASE

## Scientific Computing

- JupyterLab
- Matplotlib
- Git
- GitHub

---

# AI-for-Physics Roadmap

The repository is being developed progressively from classical materials machine learning toward advanced AI for atomistic and quantum systems.

## Stage 1: Materials Machine Learning

- [x] Materials datasets and preprocessing
- [x] Composition descriptors
- [x] Regression
- [x] Classification
- [x] Random Forest models
- [x] train/test validation
- [x] error and outlier analysis

## Stage 2: Explainable AI

- [x] feature importance
- [x] permutation importance
- [x] descriptor correlation analysis
- [x] SHAP global interpretation
- [x] SHAP local interpretation
- [x] analysis of model failures

## Stage 3: Reliable AI and Materials Screening

- [ ] cross-validation
- [ ] uncertainty quantification
- [ ] applicability domains
- [ ] candidate ranking
- [ ] materials screening
- [ ] active-learning concepts

## Stage 4: Deep Learning

- [ ] PyTorch fundamentals
- [ ] neural-network regression
- [ ] representation learning
- [ ] model regularization
- [ ] deep-learning uncertainty

## Stage 5: Graph Neural Networks

- [ ] atomic graph representations
- [ ] message-passing neural networks
- [ ] crystal-property prediction
- [ ] structure-aware ML
- [ ] PyTorch Geometric

## Stage 6: Geometric and Equivariant AI

- [ ] E(3)-equivariant neural networks
- [ ] symmetry-aware representations
- [ ] rotational and translational equivariance
- [ ] equivariant atomistic property prediction

## Stage 7: Machine-Learned Interatomic Potentials

- [ ] energy learning
- [ ] force learning
- [ ] MACE
- [ ] CHGNet
- [ ] neural interatomic potentials
- [ ] ML-driven molecular dynamics

## Stage 8: Automated Materials Discovery

- [ ] Bayesian optimization
- [ ] active learning
- [ ] uncertainty-aware candidate selection
- [ ] automated DFT/ML feedback loops
- [ ] high-throughput materials screening

## Stage 9: AI for Magnetic and 2D Materials

Future work will connect machine learning directly with my primary research interests:

- graphene-based heterostructures
- van der Waals magnetic materials
- magnetic interfaces
- exchange interactions
- magnetic anisotropy
- orbital hybridization
- spin filtering
- magnetoresistance
- quantum transport

The objective is to combine:

**DFT → electronic/magnetic descriptors → AI → candidate screening → first-principles verification**

## Stage 10: AI for Time-Dependent Quantum Dynamics

A longer-term objective is to integrate AI with real-time TDDFT and ultrafast quantum dynamics.

Target quantities may include:

- time-dependent magnetization \(M(t)\)
- spin polarization
- electronic excitation dynamics
- charge and spin transfer
- transient optical response
- magneto-optical response

The long-term workflow is:

**RT-TDDFT trajectories → AI surrogate model → time-dependent material response**

This aims to investigate whether modern AI methods can accelerate computationally expensive time-dependent first-principles simulations while retaining physically meaningful predictions.

---

# Research Vision

The long-term objective of this repository is to combine:

**First-principles physics + atomistic modelling + modern artificial intelligence**

for predictive modelling and discovery of quantum, magnetic, and low-dimensional materials.

The central research direction is:

\[
\text{Physics}
\rightarrow
\text{Data}
\rightarrow
\text{AI}
\rightarrow
\text{Prediction}
\rightarrow
\text{Physical interpretation}
\rightarrow
\text{First-principles verification}
\]

The goal is not only to develop accurate machine-learning models, but to build **physically interpretable, uncertainty-aware, and scientifically validated AI workflows for materials research**.

---

# Author

**Mohamed F. Elhanoty, PhD**

Research Scientist  
AI for Physical Sciences | Computational Materials Physics | RT-TDDFT | Quantum Materials | Spintronics

[GitHub Profile](https://github.com/MohamedElhanoty)

[Google Scholar](https://scholar.google.com/citations?user=G3Z2KWoAAAAJ)
