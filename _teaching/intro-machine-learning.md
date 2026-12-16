---
layout: teaching
title: "Introduction to Machine Learning"
card_title: "Introduction to<br>Machine Learning"
summary: "An undergraduate introduction to supervised and unsupervised learning, pairing mathematical intuition with hands-on implementation of core algorithms."
order: 4
date: 2026-04-01
status: "Planned"
tags: [Undergraduate Course, Machine Learning, Introductory]
---

## Course Overview

An undergraduate introduction to machine learning covering supervised learning, unsupervised learning, and practical modeling workflows. The course pairs mathematical foundations with hands-on implementation so students understand both how core algorithms work and when to reach for them. No prior machine learning background is required.

## Course Description

Students learn how to formulate prediction and structure-discovery problems from data, implement foundational algorithms from scratch before using standard libraries, diagnose overfitting and data leakage, and evaluate models rigorously. The semester builds sequentially from linear models and optimization up through non-linear classifiers, ensembles, neural networks, and unsupervised methods, culminating in an end-to-end team project on real data.

## Learning Objectives

By the end of the course, students will be able to:

1. Formulate real-world tasks as supervised or unsupervised machine learning problems
2. Implement core ML algorithms from scratch and apply standard Python libraries (`scikit-learn`, NumPy, PyTorch) appropriately
3. Select evaluation metrics, run proper validation splits, and compare models fairly
4. Diagnose and address common failure modes such as overfitting, underfitting, class imbalance, and data leakage
5. Communicate modeling choices, limitations, and empirical results clearly
6. Identify key fairness, privacy, and deployment risks in applied ML systems

## Conceptual Outline

The syllabus builds incrementally from mathematical and data foundations through linear models, non-linear supervised methods, unsupervised structure discovery, and practical deployment.

### Part I: Foundations & Data Workflow

1. **Problem Formulation & Math Review**
   - Supervised, unsupervised, and reinforcement learning paradigms
   - Linear algebra (vectors, matrices, norms), probability essentials, and gradient-based optimization
   - Python scientific stack (`NumPy`, `Pandas`, `Matplotlib`)
2. **Data Preparation & Evaluation Hygiene**
   - Exploratory analysis, missing data handling, feature scaling, and encoding
   - Train/validation/test splits and preventing data leakage

### Part II: Supervised Learning: Regression

3. **Linear Regression & Optimization**
   - Simple and multiple linear regression, least squares estimation, and analytical vs. gradient-descent solutions
   - Feature engineering and residual diagnostics
4. **Generalization, Regularization, & Model Selection**
   - Overfitting, underfitting, and the bias-variance tradeoff
   - Ridge (L2) and Lasso (L1) regularization, and *k*-fold cross-validation
5. **Beyond Linear Models**
   - Basis expansions, polynomial regression, and non-parametric / locally weighted regression

### Part III: Supervised Learning: Classification

6. **Linear Classifiers & Probabilistic Modeling**
   - Logistic regression, sigmoid / log-odds, maximum likelihood estimation, and softmax multi-class classification
   - Evaluation beyond accuracy: precision, recall, F1, calibration, and ROC/PR curves
7. **Margin-Based Methods**
   - Linear support vector machines, soft margins, and kernel functions
8. **Trees & Ensemble Methods**
   - Decision trees (entropy, information gain, Gini impurity) and pruning
   - Bagging and random forests vs. gradient boosting (XGBoost, LightGBM), and feature importance
9. **Introduction to Neural Networks**
   - Perceptrons, multi-layer perceptrons, activation functions, and backpropagation
   - Brief introduction to PyTorch and deciding when neural networks are warranted over tabular baselines

### Part IV: Unsupervised Learning

10. **Clustering**
    - *k*-means, hierarchical clustering, DBSCAN, and cluster evaluation tradeoffs
11. **Dimensionality Reduction**
    - Principal Component Analysis (PCA) via SVD, visualization methods (t-SNE/UMAP), and a brief look at autoencoders

### Part V: ML in Practice & Responsible Deployment

12. **Applied Modeling Craft**
    - Hyperparameter search, handling imbalanced datasets, pipeline design, and model interpretability
13. **Fairness, Bias, & Societal Impact**
    - Sources of dataset and algorithmic bias, fairness definitions and tradeoffs, privacy risks, and real-world failure case studies
14. **Capstone Project**
    - End-to-end team project: framing a question, building baselines, evaluating ablations, and presenting findings

## Prerequisites

**Required:**

- **Programming:** Comfort with Python (or readiness to pick it up quickly)
- **Mathematics:** Calculus (derivatives, partial derivatives, chain rule), linear algebra (vectors and matrices), and introductory probability and statistics

**Recommended:**

- Data structures and algorithms
- Familiarity with Jupyter notebooks

## Course Format & Assessment

- **Lectures & Labs:** Two weekly lectures mixing derivations, worked examples, and demos, paired with a weekly hands-on lab section
- **Programming Assignments (~45%):** Six assignments mixing from-scratch implementations and applied experiments on real datasets
- **Midterm Exam (~20%):** Conceptual and problem-solving exam covering foundations and core supervised learning
- **Final Project (~30%):** Team end-to-end ML project (proposal, report, presentation)
- **Participation & Quizzes (~5%):** In-class engagement and brief reading checks

## Textbooks & Resources

### Recommended Textbooks
- **Primary:** James, Witten, Hastie & Tibshirani, *An Introduction to Statistical Learning* (free PDF online)
- **Reference:** Murphy, *Probabilistic Machine Learning: An Introduction*
- **Practical:** Géron, *Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow*

### Software & Tools
- Python 3.10+, Jupyter Notebooks, `scikit-learn`, `NumPy`, `Pandas`, `Matplotlib`, and `PyTorch`

## Coming Soon

The full syllabus, lecture notes, assignments, and dataset links will be posted once the course is scheduled.
