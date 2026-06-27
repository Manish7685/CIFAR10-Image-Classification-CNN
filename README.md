# 🖼️ CIFAR-10 Image Classification using Convolutional Neural Networks

<p align="center">

![Python](https://img.shields.io/badge/Python-3.11-blue?style=for-the-badge&logo=python)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch)
![Torchvision](https://img.shields.io/badge/Torchvision-black?style=for-the-badge)
![Deep Learning](https://img.shields.io/badge/Deep%20Learning-CNN-success?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

</p>

---

# 📌 Project Overview

This project develops an end-to-end image classification pipeline using **Convolutional Neural Networks (CNNs)** and **PyTorch** on the CIFAR-10 dataset.

Unlike traditional machine learning models, CNNs automatically learn hierarchical visual features directly from image pixels.

The project demonstrates the complete deep learning workflow, including:

- Data preprocessing
- Data augmentation
- CNN architecture design
- Model training
- Model evaluation
- Error analysis
- Model serialization

---

# 🎯 Objectives

- Understand Convolutional Neural Networks
- Train a CNN from scratch
- Apply image augmentation
- Evaluate model performance
- Visualize predictions
- Analyze model errors
- Save the trained model

---

# 📂 Dataset

Dataset: **CIFAR-10**

Official Source:

https://www.cs.toronto.edu/~kriz/cifar.html

## Dataset Statistics

| Property | Value |
|-----------|-------|
| Training Images | 50,000 |
| Testing Images | 10,000 |
| Classes | 10 |
| Image Size | 32×32 |
| Channels | RGB |

---

# 🏷️ Classes

- Airplane
- Automobile
- Bird
- Cat
- Deer
- Dog
- Frog
- Horse
- Ship
- Truck

---

# 📁 Repository Structure

```text
CIFAR10-Image-Classification-CNN/

├── notebooks/
├── outputs/
├── models/
├── images/

README.md
requirements.txt
LICENSE
.gitignore
```

---

# ⚙️ Installation

Clone repository

```bash
git clone https://github.com/Manish7685/CIFAR10-Image-Classification-CNN.git
```

Navigate

```bash
cd CIFAR10-Image-Classification-CNN
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

# 🚀 CNN Pipeline

```
CIFAR-10 Dataset

↓

Data Augmentation

↓

DataLoader

↓

Convolution Block 1

↓

Convolution Block 2

↓

Flatten

↓

Fully Connected Layers

↓

Predictions

↓

Evaluation
```

---

# 🧠 CNN Architecture

The baseline CNN contains:

- Conv2D
- Batch Normalization
- ReLU
- Max Pooling
- Dropout
- Fully Connected Layers

Architecture

```text
Input

↓

Conv(3→32)

↓

BatchNorm

↓

ReLU

↓

MaxPool

↓

Conv(32→64)

↓

BatchNorm

↓

ReLU

↓

MaxPool

↓

Flatten

↓

Linear

↓

Dropout

↓

Output
```

## Project Architecture

![Project Architecture](images/architecture.png)


---

# 📊 Evaluation

The following metrics are monitored during training:

- Training Loss
- Validation Loss
- Training Accuracy
- Validation Accuracy

---

# 📈 Results

## Sample Images

![](outputs/sample_images.png)

---

## Training Curves

![](outputs/training_loss.png)

![](outputs/training_accuracy.png)

---

## Sample Predictions

![](outputs/sample_predictions.png)

---

## Confusion Matrix

![](outputs/confusion_matrix.png)

---

## Misclassified Images

![](outputs/misclassified_images.png)

---

# 💾 Saved Models

The repository contains:

- Baseline CNN
- Best Model Checkpoint

---

# 🔮 Future Improvements

- Deeper CNN
- Residual Networks
- EfficientNet
- Transfer Learning
- Learning Rate Scheduling
- MixUp
- CutMix
- Vision Transformers

---

# 📚 Libraries

- PyTorch
- Torchvision
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-Learn
- TorchInfo

---

# 📄 License

MIT License

---

# 👨‍💻 Author

**Manish Kumar**