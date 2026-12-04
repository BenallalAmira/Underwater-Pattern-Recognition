# Experiment Configuration


## Dataset
- SUIM
- Image size: 256 x 256
- Number of classes: 8
- Train/validation images: 1488
- Test images: 110

## Models
- U-Net with ResNet18
- DINOv2 ViT-S/14

## Classical Descriptors
- Color Histogram
- HOG
- LBP
- GLCM

## Classical Classifiers
- Linear SVM
- Random Forest
- XGBoost

## Reproducibility Notes
Training hyperparameters, random seeds, optimizer settings and
hardware used during the original experiments should be documented
from the original training notebooks and logs.

The environment above describes the current documentation session,
not necessarily the original training environment.
