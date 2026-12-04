# Experimental Configuration and Reproducibility

## 1. General Configuration

| Parameter | Value |
|---|---|
| Random seed | 42 |
| Number of classes | 8 |
| Input image size | 256 x 256 |
| Main batch size | 8 |
| Main optimizer | AdamW |
| Main learning rate | 0.0001 |
| Weight decay | 0.0001 |
| Maximum epochs | 50 |
| Early stopping patience | 10 |
| LR scheduler | ReduceLROnPlateau |
| Scheduler factor | 0.5 |
| Scheduler patience | 3 |

Random seeds were set for Python, NumPy and PyTorch.
cuDNN deterministic mode was enabled and benchmarking disabled.

## 2. Classical Machine Learning

### Linear SVM
- StandardScaler
- LinearSVC
- C = 1.0
- Maximum iterations = 3000
- Random state = 42

### Random Forest
- Number of estimators = 200
- Maximum depth = 25
- Minimum samples per leaf = 2
- Maximum features = sqrt
- Random state = 42

### XGBoost
- Number of estimators = 200
- Maximum depth = 8
- Learning rate = 0.08
- Subsample = 0.8
- Column sample by tree = 0.8
- Evaluation metric = mlogloss
- Random state = 42

## 3. U-Net with ResNet18

- Input size = 256 x 256
- Number of classes = 8
- Batch size = 8
- Optimizer = AdamW
- Learning rate = 0.0001
- Weight decay = 0.0001
- Maximum epochs = 50
- Early stopping patience = 10
- Scheduler = ReduceLROnPlateau
- Scheduler factor = 0.5
- Scheduler patience = 3

## 4. Fine-tuning and Additional Experiments

### Fine-tuning
- Optimizer = AdamW
- Learning rate = 0.00001
- Weight decay = 0.0001
- Maximum epochs = 15
- Early stopping patience = 5

### Class-Aware and Focal-Dice Experiments
- Initial learning rate = 0.000005
- Weight decay = 0.0001
- Class-aware experiment epochs = 12
- Focal-Dice experiment epochs = 12
- Focal-Dice early stopping patience = 5

## 5. Semi-Supervised Learning

- Student optimizer = AdamW
- Learning rate = 0.000005
- Weight decay = 0.0001
- Confidence threshold = 0.75
- Unsupervised loss weight = 0.5

The implementation uses a frozen teacher and a trainable student.
It is described as confidence-filtered teacher-student pseudo-labeling.

## 6. DINOv2

- Backbone = DINOv2 ViT-S/14
- Encoder = Frozen
- Decoder = Trainable CNN decoder
- Optimizer = AdamW
- Learning rate = 0.001
- Weight decay = 0.0001
- Maximum epochs = 20
- Early stopping patience = 5
- Scheduler = ReduceLROnPlateau
- Scheduler mode = max
- Scheduler factor = 0.5
- Scheduler patience = 2
- Gradient clipping max norm = 1.0

## 7. Dataset and Evaluation

- Dataset = SUIM
- Number of semantic classes = 8
- Image size = 256 x 256
- Test data reserved for final evaluation.

## 8. Environment Documentation

The environment used during this documentation session:
- PyTorch = 2.14.1+cpu
- NumPy = 2.4.6
- Pandas = 2.2.3
- Scikit-learn = 1.6.1
- CUDA available = False

These versions describe the current documentation session,
not necessarily the original model training environment.

## 9. Reproducibility Notes

The reported configurations were extracted from the project notebook.
Some experiment-specific settings may differ between phases.
The original training environment and hardware should be verified
from the training logs before claiming exact versions or GPU details.
