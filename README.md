# machine-learning-algorithms.
A comprehensive guide to Machine Learning algorithms, concepts, implementations, and real-world applications using Python.


# Machine Learning Algorithms – Complete Guide

A structured reference guide covering Machine Learning algorithms, their categories, applications, and practical use cases.

## Table of Contents

1. [Introduction](#introduction)
2. [Supervised Learning](#1-supervised-learning)
3. [Unsupervised Learning](#2-unsupervised-learning)
4. [Semi-Supervised Learning](#3-semi-supervised-learning)
5. [Reinforcement Learning](#4-reinforcement-learning)
6. [Deep Learning Architectures](#5-deep-learning-architectures)
7. [Algorithms for Data Scientists](#6-important-algorithms-for-data-scientists)
8. [Machine Learning in Banking and Credit Risk](#7-machine-learning-in-banking-and-credit-risk)
9. [Recommended Learning Roadmap](#8-recommended-learning-roadmap)
10. [References](#references)

---

## Introduction

Machine Learning (ML) is a subset of Artificial Intelligence (AI) that enables computers to learn patterns from data and make predictions or decisions without explicitly programming every rule.

Machine Learning algorithms are broadly categorized into:

- Supervised Learning
- Unsupervised Learning
- Semi-Supervised Learning
- Reinforcement Learning

Deep Learning is a subfield of Machine Learning that uses multi-layer neural networks.

## 1. Supervised Learning

Supervised Learning uses labelled datasets, where both input features and expected outputs are available.

### A. Regression Algorithms

Used to predict continuous numerical values.

| Algorithm | Description |
|---|---|
| Linear Regression | Models linear relationships |
| Multiple Linear Regression | Uses multiple independent variables |
| Polynomial Regression | Models nonlinear relationships using polynomial features |
| Ridge Regression | L2 regularization |
| Lasso Regression | L1 regularization and feature selection |
| Elastic Net | Combines L1 and L2 regularization |
| Decision Tree Regressor | Tree-based regression |
| Random Forest Regressor | Ensemble of decision trees |
| Gradient Boosting Regressor | Sequential boosting |
| XGBoost Regressor | Optimized gradient boosting |
| LightGBM Regressor | Efficient gradient boosting |
| CatBoost Regressor | Boosting with categorical feature support |
| Support Vector Regression | Regression using support vectors |
| KNN Regressor | Prediction using nearest neighbours |

### B. Classification Algorithms

Used to predict categorical outcomes.

| Algorithm | Description |
|---|---|
| Logistic Regression | Binary and multiclass classification |
| K-Nearest Neighbors (KNN) | Similarity-based classification |
| Decision Tree | Rule-based classification |
| Random Forest | Ensemble classification |
| Support Vector Machine (SVM) | Classification using decision boundaries |
| Naive Bayes | Probabilistic classification |
| Gradient Boosting | Sequential ensemble learning |
| XGBoost | Extreme Gradient Boosting |
| LightGBM | Lightweight gradient boosting |
| CatBoost | Gradient boosting with categorical features |
| Linear Discriminant Analysis | Classification and dimensionality reduction |
| Quadratic Discriminant Analysis | Classification using quadratic decision boundaries |

## 2. Unsupervised Learning

Unsupervised Learning works with unlabelled data to identify hidden patterns, relationships, and structures.

### A. Clustering Algorithms

| Algorithm | Description |
|---|---|
| K-Means | Partitions data into K clusters |
| Hierarchical Clustering | Creates hierarchical groups |
| DBSCAN | Density-based clustering |
| HDBSCAN | Hierarchical density-based clustering |
| Mean Shift | Identifies dense regions |
| Gaussian Mixture Models | Probabilistic clustering |
| Spectral Clustering | Clustering using graph-based similarity |
| BIRCH | Efficient clustering for large datasets |

### B. Dimensionality Reduction

| Algorithm | Description |
|---|---|
| PCA | Principal Component Analysis |
| Kernel PCA | Nonlinear dimensionality reduction |
| t-SNE | High-dimensional data visualization |
| UMAP | Dimensionality reduction and visualization |
| ICA | Independent Component Analysis |
| Factor Analysis | Identifies latent variables |

### C. Association Rule Learning

| Algorithm | Description |
|---|---|
| Apriori | Frequent itemset mining |
| FP-Growth | Efficient frequent pattern mining |
| Eclat | Frequent itemset discovery |

Applications:
- Market basket analysis
- Product recommendations
- Customer purchasing behaviour

## 3. Semi-Supervised Learning

Semi-Supervised Learning combines labelled and unlabelled datasets.

Common techniques:

- Self-Training
- Label Propagation
- Label Spreading
- Semi-Supervised SVM
- Co-Training
- Pseudo-Labeling

Example: A bank can use a small set of labelled loan applications alongside a larger unlabelled dataset.

## 4. Reinforcement Learning

Reinforcement Learning trains an agent to make decisions through interactions with an environment.

The agent learns using rewards and penalties.

| Algorithm | Description |
|---|---|
| Q-Learning | Value-based reinforcement learning |
| SARSA | On-policy learning |
| Deep Q-Network (DQN) | Deep learning-based Q-learning |
| Policy Gradient | Policy optimization |
| Actor-Critic | Combines actor and critic networks |
| PPO | Proximal Policy Optimization |
| A3C | Asynchronous Advantage Actor-Critic |
| SAC | Soft Actor-Critic |

Applications:
- Robotics
- Autonomous systems
- Game AI
- Resource optimization

## 5. Deep Learning Architectures

Deep Learning is a subset of Machine Learning based on artificial neural networks.

| Architecture | Application |
|---|---|
| ANN | General predictive modelling |
| CNN | Image recognition |
| RNN | Sequential data |
| LSTM | Long-term sequential dependencies |
| GRU | Sequence modelling |
| Autoencoders | Feature learning and anomaly detection |
| GAN | Synthetic data generation |
| Transformer | Natural Language Processing and generative AI |
| GNN | Graph-structured data |
| VAE | Generative modelling |

## 6. Important Algorithms for Data Scientists

### Beginner to Intermediate

1. Linear Regression
2. Logistic Regression
3. Decision Trees
4. Random Forest
5. K-Nearest Neighbors
6. Naive Bayes
7. K-Means
8. PCA

### Advanced Machine Learning

9. XGBoost
10. LightGBM
11. CatBoost
12. Support Vector Machines
13. Gradient Boosting
14. DBSCAN
15. Hierarchical Clustering
16. Isolation Forest

### Deep Learning

17. Artificial Neural Networks
18. Convolutional Neural Networks
19. LSTM
20. Autoencoders
21. Transformers

## 7. Machine Learning in Banking and Credit Risk

Machine Learning has several applications in Banking, Financial Services, and Insurance (BFSI).

| Business Problem | Recommended Algorithms |
|---|---|
| Loan Default Prediction | Logistic Regression, XGBoost, LightGBM |
| Credit Scoring | Logistic Regression, Random Forest |
| Fraud Detection | Isolation Forest, XGBoost |
| Customer Segmentation | K-Means, GMM |
| Customer Churn Prediction | Random Forest, XGBoost |
| Anomaly Detection | Isolation Forest, Autoencoders |
| Probability of Default (PD) | Logistic Regression, Gradient Boosting |
| Loan Recovery Prediction | Regression, XGBoost |

### Explainable AI

Important explainability techniques:

- SHAP (SHapley Additive exPlanations)
- LIME (Local Interpretable Model-Agnostic Explanations)

Note: SHAP and LIME are explainability techniques, not Machine Learning algorithms.

## 8. Recommended Learning Roadmap

| Stage | Topics |
|---|---|
| Stage 1 | Regression and Classification |
| Stage 2 | Decision Trees and Ensemble Learning |
| Stage 3 | Clustering and Dimensionality Reduction |
| Stage 4 | Model Evaluation and Hyperparameter Tuning |
| Stage 5 | Feature Engineering and Feature Selection |
| Stage 6 | Deep Learning Fundamentals |
| Stage 7 | NLP and Transformers |
| Stage 8 | Real-world Machine Learning Projects |

### Essential Evaluation Metrics

**Regression:**
- MAE
- MSE
- RMSE
- R-squared

**Classification:**
- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- PR-AUC
- Confusion Matrix

**Clustering:**
- Silhouette Score
- Davies-Bouldin Index
- Calinski-Harabasz Index

## References

- [Scikit-learn Documentation](https://scikit-learn.org/stable/)
- [XGBoost Documentation](https://xgboost.readthedocs.io/)
- [LightGBM Documentation](https://lightgbm.readthedocs.io/)
- [CatBoost Documentation](https://catboost.ai/)
- [PyTorch Documentation](https://pytorch.org/docs/stable/)
- [TensorFlow Documentation](https://www.tensorflow.org/)

---

## Purpose

This repository serves as a learning and quick-reference resource for Machine Learning concepts, algorithms, and their real-world applications.

**Topics:** Machine Learning | Data Science | Python | Artificial Intelligence | Deep Learning | Credit Risk Modelling | BFSI

**Status:** Learning Resource – Continuously Updating
