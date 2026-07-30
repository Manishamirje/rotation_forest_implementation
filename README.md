# Rotation Forest and Ensemble methods from Scratch

## Overview

The objective was to gain a deeper understanding of ensemble learning by implementing multiple machine learning algorithms from scratch rather than relying on existing implementations. The project focuses on reproducing the Rotation Forest algorithm proposed in the research paper while also implementing and comparing other popular ensemble learning methods.

---

## Objectives

- Implement machine learning algorithms from scratch to understand their internal working.
- Study how different ensemble methods improve classification performance.
- Compare the performance of multiple ensemble learning techniques across different datasets.
- Evaluate the statistical significance of model performance using various evaluation methods.

---

## Implemented Algorithms

The following algorithms were implemented from scratch in Python:

- Decision Tree
- Bagging
- AdaBoost
- Random Forest
- Rotation Forest

### Decision Tree

The Decision Tree implementation includes:

- Best split selection using **Gini Impurity**
- Alternative implementation using **Entropy** (Information Gain)
- Recursive tree construction
- Hyperparameter tuning
- Tree visualization

The implemented Decision Tree serves as the base learner for all ensemble methods.

---

## Rotation Forest

The Rotation Forest implementation follows the methodology proposed in the original research paper.

Key implementation steps include:

- Random feature subset generation
- Principal Component Analysis (PCA) on feature subsets
- Feature space rotation
- Training Decision Trees on rotated datasets
- Ensemble prediction through majority voting

---

## Datasets

The algorithms were evaluated on six publicly available datasets:

| Dataset | Task |
|----------|------|
| Iris | Multi-class Classification |
| Wisconsin Breast Cancer | Binary Classification |
| Sonar | Binary Classification |
| Ionosphere | Binary Classification |
| Pendigits | Multi-class Classification |
| Wine Quality (Red) | Multi-class Classification |

---

## Experimental Workflow

The project follows the workflow below:

1. Load and preprocess datasets
2. Train Decision Tree classifier
3. Train Bagging ensemble
4. Train AdaBoost ensemble
5. Train Random Forest
6. Train Rotation Forest
7. Perform hyperparameter tuning
8. Evaluate models using 10-fold cross-validation
9. Compare model performance
10. Perform statistical analysis
11. Visualize results

---

## Evaluation Methods

Model performance was evaluated using:

- Accuracy
- 10-Fold Cross Validation
- Confusion Matrix
- Accuracy Comparison across datasets
- Accuracy Heatmaps
- Rotation Forest vs Decision Tree Improvement
- Kappa-Error Diagram
- Centroid Analysis of Kappa-Error Distribution
- Paired t-test on 10-fold Cross Validation Results

These analyses provide both performance comparison and statistical validation of the implemented ensemble methods.

---

## Visualizations

The project includes visualizations for model analysis, including:

- Decision Tree Visualization
- Accuracy Comparison Charts
- Cross Validation Heatmaps
- Confusion Matrices
- Kappa-Error Diagrams
- Centroid Visualization
- Rotation Forest Performance Improvement Charts

---

## Technologies Used

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
---

## Skills Demonstrated

- Machine Learning
- Ensemble Learning
- Decision Trees
- Rotation Forest
- Random Forest
- Bagging
- AdaBoost
- Feature Engineering
- Principal Component Analysis (PCA)
- Model Evaluation
- Hyperparameter Tuning
- Cross Validation
- Statistical Analysis
- Data Visualization
- Python Programming

---

## Research Paper

This project is based on:

**Rotation Forest: A New Classifier Ensemble Method**

Rodriguez, J. J., Kuncheva, L. I., & Alonso, C. J.

IEEE Transactions on Pattern Analysis and Machine Intelligence (2006)

---

## Learning Outcomes

Through this project, I gained practical experience in:

- Implementing machine learning algorithms from scratch
- Understanding ensemble learning techniques beyond library implementations
- Building reusable machine learning workflows
- Comparing classification models using statistical methods
- Interpreting experimental results through visual and quantitative analysis
---
