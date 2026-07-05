# Sepsis Early Detection using Hybrid Meta-Ensemble Learning

A machine learning system for early sepsis prediction that combines high predictive
accuracy with clinical interpretability, using the PhysioNet Computing in Cardiology
Challenge 2019 dataset.

## Overview

Traditional clinical scoring systems (SIRS, qSOFA) lack sensitivity, while deep
learning models that perform well often lack interpretability — a major barrier to
clinical adoption. This project addresses both problems with a two-layer system:

- Prediction Layer: A stacking meta-ensemble (Random Forest, XGBoost, Decision
  Tree, with Logistic Regression as meta-learner) trained on 16 clinical features

- Explainable AI (XAI) Layer: Activated only on high-risk predictions, this
  layer computes SHAP values and 6-hour temporal trends (velocity, volatility) to
  generate clinician-readable explanations such as "Heart Rate spiked by 30 bpm"

## Results

- AUC: 0.98 on the held-out test set
- Threshold optimized for ≥97% sensitivity (t = 0.26), prioritizing recall over
  false-positive rate — consistent with the clinical cost of missing true sepsis cases

## Dataset

PhysioNet Computing in Cardiology Challenge 2019 — 40,336 ICU admissions across
three US hospital systems, hourly measurements across 40 variables. After
undersampling to address class imbalance (~95% non-sepsis, ~5% sepsis), the final
dataset used for training/testing was 30,882 records.

## Author

Mehreen Mujeeb, 
Co-authored with Jyothy P Anil.

