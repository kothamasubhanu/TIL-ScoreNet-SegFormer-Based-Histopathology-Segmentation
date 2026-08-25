# TIL-ScoreNet: SegFormer-Based Histopathology Segmentation

A transformer-based semantic segmentation project for automated analysis of breast cancer histopathology images using **SegFormer-B0**.

The model segments histopathology images into **background, stroma, and cancer/TIL-proxy regions** to support automated tumor microenvironment analysis.

## Overview

Tumor-Infiltrating Lymphocytes (TILs) are important biomarkers in breast cancer assessment. Manual analysis of histopathology images can be time-consuming and subjective.

This project implements a deep learning pipeline using SegFormer to perform automated tissue-region segmentation and TIL-related proxy analysis.

## Key Features

- SegFormer-B0 transformer-based segmentation
- Multi-class histopathology image segmentation
- 512 × 512 image preprocessing
- Histology-specific data augmentation
- Weighted Cross-Entropy + Dice Loss
- AdamW optimization
- Cosine Annealing learning-rate scheduling
- Mixed-precision training
- Dice and AUROC-based evaluation
- ROI-based TIL-proxy analysis

## Model Architecture

The project uses SegFormer-B0, a lightweight transformer-based semantic segmentation architecture with hierarchical multi-scale feature extraction and an efficient decoder.

Histopathology Image
        ↓
Preprocessing & Augmentation
        ↓
SegFormer-B0
        ↓
Multi-Scale Feature Extraction
        ↓
Segmentation Decoder
        ↓
Pixel-wise Classification
        ↓
Background | Stroma | Cancer/TIL Proxy
        ↓
Evaluation & TIL-Proxy Analysis
