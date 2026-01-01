This repository contains the notes I have taken during the Recognition Systems course, the details of which are provided below. The notes include deeper dives into some topics than what was discussed during the lectures.

In order to give credibility and validity to the notes, I have also mentioned the grade I got at the exam thanks to these notes, however I am a firm believer that good marks come from actually writing the notes, so your mileage may vary if you simply read them.

> ⚠️ **Disclaimer:** they are not perfect, may contain errors, may gloss over some parts and sometimes contain memes and dumb jokes or unrelated notes. The structure often does not exactly match the lectures, I wrote them in a way that made more sense to me. Use them responsibly.

# 📘 Recognition Systems

- **University:** University of Trento
- **Professors:** Farid Melgani
- **Academic Year:** 2022-2023
- **Credits:** 9 ECTS
- **Grade:** 30/30

## 🗒️ Course Description

This course covers the fundamentals of pattern recognition systems, deep learning, machine learning and artificial intelligence in general.

> ⚠️ **Note:** Only sections 1, 2 and 3 are well written, the rest are as taken live during lectures and are not tidy.

## 📚 Table of Contents / Topics

- **RS - 1 - Introduction**
  - Defitinion of pattern
  - Defitinion of recognition
  - Defitinion of learning
  - Defitinion of supervised tasks
  - Defitinion of recognition systems

- **RS - 2 - Statistical Estimation Theory**
  - Classification of stochastic signals
  - PDF estimation
  - Parametric estimation
    - Likelihood function
    - Log-likelihood function
    - Estimation goodness
      - Cramér-Rao lower bound
      - Asymptotic evaluation
    - Maximum likelihood estimation
    - Statistical model selection
      - Gaussian model
        - Mahalanobis distance
    - Bayesian estimation
  - Non-parametric estimation
    - K-NN estimation
    - Parzen windows estimation
  - Orthogonal function approximation
  - Estimation with incomplete data

- **RS - 3 - Feature reduction**
  - Hughes effect
  - Feature reduction
    - Feature selection
      - Separability measures
        - Divergence measure
        - Battacharyya distance
        - Jeffries-Matusita distance
      - Search strategies
        - Exhaustive search
        - Sequential forward selection
        - Sequential backward selection
        - Branch & bound
    - Feature transformation/extraction
      - PCA - Principal components analysis
      - LDA - Linear discriminant analysis

- **RS - 4 - Supervised classification**
  - Simple classifiers
    - MDM classifier
    - Box classifier
    - MAP criterion
    - ML criterion
  - Minimum risk theory
  - Discriminant functions
  - Decision trees
  - Supervised signal detection
    - Minmax criterion
    - Neyman-Pearson criterion
    - Receiver operating characteristic
  - Classifier combination
  - Fusion architectures
  - Generalization error
  - Binary classifiers
  - Multiclass classifiers
  - Comparing classifiers

- **RS - 5 - Neural Networks**
  - Brain
  - ANNs
  - Artificial neuron
    - Activation function
    - Perceptron
    - XOR problem
  - Multilayer perceptron
    - Training
  - Radial basis function neural network
  - Regression with neural networks
  - Deep learning
  - Autoencoder
  - Self-taught learning
  - Deep networks
  - Convolutional neural networks

- **RS - 6 - SVM**
  - Functional & geometric margins
  - Novikov's theorem
  - Margin slack variables
  - Linear regression
  - Kernel representation
  - Generalization theory
  - VC dimension
  - Structural risk minimization
  - Margin-based bounds
  - Soft margin bounds
  - Generalization for regression
  - SVM
    - Maximum margin classifier
    - KKT condition
    - Kernelized MMC
  - Soft margin classification
  - Multiclass SVM
  - Support vector regression

# File structure
The files in the root of the repository are the pdf notes and I have also provided the original Notability `.note` files in the `notability/` folder if anyone finds them useful.
