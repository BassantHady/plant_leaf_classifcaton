# Mulberry Leaf Disease Classification using Deep Learning

## Overview

This project implements a **Deep Learning-based image classification system** for identifying **10 different mulberry leaf classes** from leaf images. The goal is to compare the performance of a **custom Convolutional Neural Network (CNN)** with a **Transfer Learning approach (VGG16)** and demonstrate the effectiveness of pretrained models on relatively small datasets.

The dataset contains **3,719 leaf images**, and the best-performing model achieved approximately **88% validation accuracy** using **VGG16 Transfer Learning**.

---

## Objectives

* Build an image classification model for mulberry leaf images.
* Compare a CNN built from scratch with a pretrained VGG16 model.
* Improve model generalization through image preprocessing and data augmentation.
* Analyze model performance using multiple evaluation metrics and confusion matrices.

---

## Dataset

* **Total Images:** 3,719
* **Number of Classes:** 10
* **Image Type:** RGB leaf images
* **Task:** Multi-class image classification

---

## Data Preprocessing

The preprocessing pipeline includes:

* Resizing images to **224 × 224 pixels**
* Pixel value normalization
* Data augmentation:

  * Random Rotation
  * Width & Height Shifting
  * Zooming
  * Horizontal Flipping

These techniques help reduce overfitting and improve model robustness.

---

## Models

### 1. Custom CNN

A Convolutional Neural Network built from scratch using TensorFlow/Keras consisting of:

* Convolution layers
* Max Pooling layers
* Dropout layers
* Fully Connected layers
* Softmax output layer

This model was trained entirely on the dataset without pretrained weights.

---

### 2. VGG16 Transfer Learning

A pretrained **VGG16** model was used with:

* ImageNet pretrained weights
* Frozen convolutional base
* Custom classification head
* Fine-tuning for mulberry leaf classification

Transfer learning allowed the model to leverage previously learned visual features, significantly improving performance.

---

## Evaluation Metrics

The models were evaluated using:

* Accuracy
* Precision
* Recall
* F1-Score
* Confusion Matrix

The confusion matrix was used to analyze class-wise performance and identify visually similar classes that were frequently misclassified.

---

## Results

| Model                   | Validation Accuracy |
| ----------------------- | ------------------- |
| Custom CNN              | ~58%                |
| VGG16 Transfer Learning | **~88%**            |

The pretrained VGG16 model significantly outperformed the CNN trained from scratch, demonstrating the effectiveness of transfer learning for image classification with limited data.

---

## Technologies Used

* Python
* TensorFlow
* Keras
* OpenCV
* NumPy
* Pandas
* Matplotlib
* Seaborn
* Scikit-learn


---

## Key Insights

* Transfer Learning greatly improves performance on relatively small datasets.
* Data augmentation helps reduce overfitting and improves generalization.
* Most classification errors occurred between visually similar mulberry leaf classes.
* Confusion matrix analysis provides valuable insight into class-wise weaknesses.

