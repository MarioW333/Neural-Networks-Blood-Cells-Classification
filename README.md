# 🧬 Blood Cell Classification Using Deep Learning
### *Politecnico di Milano — Artificial Neural Networks and Deep Learning*

## Overview
8-class classification of microscopic blood cell images using transfer learning with VGG16. Developed as part of a competitive assignment in the ANNDL course at Politecnico di Milano.

## Dataset
The dataset was provided as part of the ANNDL course at Politecnico di Milano and is not publicly available. It consists of labeled microscopic images of 8 blood cell types.

| Property | Value |
|----------|-------|
| Classes | 8 blood cell types |
| Image size | 48×48 px |
| Format | .npz |

## Model Architecture
- **Backbone**: VGG16 pretrained on ImageNet (14.7M frozen parameters)
- **Custom head**: Conv2D + BatchNormalization + Dense layers (279K trainable parameters)
- **Two-stage training**: frozen backbone for initial convergence, followed by fine-tuning of the top layers

## Methods
- Transfer learning with VGG16
- Data augmentation (horizontal/vertical flip, rotation, zoom, brightness, shifts)
- Adaptive learning rate scheduling (ReduceLROnPlateau)
- ModelCheckpoint to save best model
- Stratified train/validation split
- Loss: Sparse Categorical Cross-Entropy
- Optimizer: Adam

## Results
| Split | Accuracy |
|-------|----------|
| Validation | 98.5% |

## Requirements
```bash
pip install tensorflow numpy scikit-learn matplotlib
```

## Repository Structure
```
├── blood_cell_classification.ipynb
├── requirements.txt
└── README.md
```

## Author
**Mario Peña Royuela**
BSc in Mathematics — Universitat Politècnica de Catalunya (UPC)
Master's-level coursework (Erasmus) — Politecnico di Milano