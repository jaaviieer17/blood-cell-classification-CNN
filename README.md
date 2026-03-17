# Blood Cell Classification using CNN

Multiclass classification of 8 blood cell types from microscopy images using Convolutional Neural Networks with TensorFlow and Keras.

## Overview

This project implements and compares several CNN architectures to classify blood cells from the BloodMNIST dataset. Starting from a baseline model, each iteration introduces a new technique to improve generalization and accuracy.

## Dataset

- **Source:** BloodMNIST (MedMNIST collection)
- **Images:** 28x28 px, RGB
- **Classes:** basophil, eosinophil, erythroblast, immature granulocytes, lymphocyte, monocyte, neutrophil, platelet

## Models

| Model | Technique added | Val Accuracy |
|-------|----------------|-------------|
| model1 | Baseline CNN | ~75% |
| model2 | Batch Normalization | ~91% |
| model3 | Dynamic learning rate | ~92% |
| model4 | Dropout | ~93% |
| model5 | L2 Regularization | ~90% |
| model6 | Deeper architecture | ~93% (target) |

## Technologies

- Python 3
- TensorFlow / Keras
- NumPy, Pandas, Matplotlib
- scikit-learn

## How to run

Open the notebook in Google Colab and run all cells. The dataset is downloaded automatically.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/javier-pascual-collado/blood-cell-classification-CNN/blob/main/blood_cell_classification_CNN.ipynb)

## Author

Javier Pascual Collado — [LinkedIn](https://www.linkedin.com/in/javier-pascual-collado)
