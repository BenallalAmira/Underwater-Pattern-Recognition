# Underwater Pattern Recognition

## Project Overview
Underwater semantic segmentation using classical descriptors, deep learning, self-supervised representations and ensemble methods.

## Dataset
- Dataset: SUIM
- Training/validation images: 1488
- Test images: 110
- Number of classes: 8
- Image size: 256 x 256

## Methods
- Color Histogram
- HOG
- LBP
- GLCM
- Linear SVM
- Random Forest
- XGBoost
- U-Net with ResNet18
- DINOv2 ViT-S/14
- Confidence-filtered pseudo-labeling
- Soft Voting and Weighted Ensemble

## Main Results

| Model | Accuracy | Macro F1 | mIoU |
|---|---:|---:|---:|
| DINOv2 Original | 84.10% | 78.50% | 65.88% |
| ResNet18 Class-Aware + TTA | 80.25% | Not reported | 56.40% |

## Repository Structure
- Underwater_Pattern_Recognition_Project.ipynb
- Final_Results/

## Reproducibility
The notebook contains the implementation and experiments.
Final metrics, confusion matrices and visualizations are available in Final_Results.
Trained checkpoints are stored separately in Google Drive due to their large size.

## Authors
- BENALLAL AMIRA
- SI HADJ MOHAND NASRINE

## Dataset License
Please consult the official SUIM dataset source for its citation and usage license.
