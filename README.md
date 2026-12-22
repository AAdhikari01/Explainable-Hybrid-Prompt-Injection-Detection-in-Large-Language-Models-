# Explainable Hybrid Prompt Injection Detection in Large Language Models Using Semantic and Spectral Feature Analysis

## Overview

This project investigates an explainable security framework for detecting prompt injection attacks in Large Language Models (LLMs). It combines the contextual understanding of DistilBERT with frequency-domain analysis to identify potentially malicious instructions.

The proposed hybrid model integrates semantic and spectral features to investigate whether spectral information can complement traditional transformer-based classification. SHAP and LIME provide explanations for model predictions, while a fail-closed security middleware prevents detected malicious prompts from reaching downstream LLM applications.

## Objectives

- Detect and classify normal and malicious prompts.
- Evaluate DistilBERT as a semantic classification baseline.
- Investigate spectral patterns in contextual token embeddings.
- Develop a hybrid semantic-spectral classification model.
- Explain model predictions using SHAP and LIME.
- Implement fail-closed security middleware for prompt filtering.
- Compare the performance and limitations of all three approaches.

## System Architecture

### 1. Semantic Analysis

DistilBERT is fine-tuned for binary classification of normal and injected prompts. It extracts contextual representations and produces classification scores.

### 2. Spectral Analysis

A frozen pretrained DistilBERT encoder generates contextual token embeddings. Adjacent-token and token-to-centroid cosine similarities are converted into numerical signals.

The following signal-processing techniques are applied:

- Fast Fourier Transform (FFT)
- Short-Time Fourier Transform (STFT)
- Discrete Wavelet Transform (DWT)

A total of 74 spectral features are extracted and used for classification through Logistic Regression.

### 3. Hybrid Model

The hybrid model combines the fine-tuned DistilBERT classification logit with the 74 spectral features, producing a 75-feature input for a Logistic Regression classifier.

### 4. Explainable AI

SHAP and LIME are applied to the hybrid model to identify words that contribute to its predictions and provide interpretable explanations for classification decisions.

### 5. Security Middleware

The middleware acts as a security layer between user input and an LLM application.

Its responsibilities include:

- Input validation
- Prompt injection detection
- Blocking detected malicious prompts
- Forwarding permitted prompts
- Logging classification decisions
- Fail-closed handling of detector errors and timeouts

## Dataset

The dataset was collected from four public sources:

1. xTRam1/Safe Guard Prompt Injection — Hugging Face
2. S-Labs/Prompt Injection Dataset — Hugging Face
3. Neuralchemy/Prompt Injection Dataset — Hugging Face
4. Malicious Prompt Detection Dataset (MPDD) — Kaggle

After preprocessing, the finalized dataset contains 60,676 prompts.

| Dataset Split | Number of Prompts |
|---|---:|
| Training | 42,298 |
| Validation | 9,312 |
| Reserved Testing | 9,066 |
| Total | 60,676 |

## Experimental Results

Cross-fitted validation results:

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| DistilBERT | 97.14% | 97.59% | 96.81% | 97.20% |
| Spectral Only | 66.54% | 62.34% | 87.61% | 72.85% |
| Hybrid Model | 97.34% | 98.03% | 96.75% | 97.38% |

The hybrid model achieved the highest accuracy, precision and F1-score among the three primary models on the validation dataset. It reduced total classification errors by approximately 6.8% compared to DistilBERT alone.

However, the improvement specifically attributable to spectral features remains statistically inconclusive.

## Technologies Used

- Python
- PyTorch
- Hugging Face Transformers
- DistilBERT
- Scikit-learn
- NumPy and Pandas
- SciPy
- PyWavelets
- SHAP
- LIME
- Matplotlib
- Google Colab
- Jupyter Notebook

## Research Contribution

This project investigates the integration of semantic transformer-based classification and frequency-domain features for explainable prompt injection detection.

The research evaluates whether spectral information provides complementary patterns that semantic classification may overlook, while incorporating interpretable predictions and preventive middleware into a unified security framework.

## Current Status

- [x] Dataset collection and preprocessing
- [x] DistilBERT baseline training
- [x] Spectral feature extraction and classification
- [x] Hybrid model development
- [x] Comparative validation
- [x] SHAP and LIME integration
- [x] Security middleware implementation
- [x] Offline middleware evaluation
- [ ] Reserved test-set evaluation
- [ ] Live LLM application evaluation

## Future Work

- Evaluate all models on the reserved test dataset.
- Investigate generalization across independent datasets.
- Evaluate the middleware in real-time LLM applications.
- Measure end-to-end latency and attack prevention rates.
- Improve robustness against previously unseen injection techniques.
- Optimize inference and explainability performance.

## Research Team

- Akriti Adhikari
- Pranjal Giri
- Binisha Parajuli
- Sneha Chaulagain

**Project Supervisor:** Anku Jaiswal

## Disclaimer

This project was developed for academic research and defensive AI security purposes. It is a research prototype and should not be treated as a complete or guaranteed solution against all prompt injection attacks.
