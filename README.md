# MNIST CNN Classifier

A Convolutional Neural Network (CNN) implementation for handwritten digit classification using the **MNIST** dataset. This project demonstrates the complete deep learning workflow, including data preprocessing, model design, training, evaluation, and performance visualization using **TensorFlow/Keras**.

## Overview

The objective of this project is to classify grayscale images of handwritten digits (0–9) with high accuracy. A CNN architecture was chosen because of its ability to automatically learn spatial features from images.

The model achieves **~99.1% test accuracy** on the MNIST test dataset.

---

## Dataset

The project uses the **MNIST** dataset available through TensorFlow/Keras.

* **Training samples:** 60,000
* **Testing samples:** 10,000
* **Image size:** 28 × 28 pixels
* **Color channels:** 1 (Grayscale)
* **Classes:** 10 (Digits 0–9)

---

## Data Preprocessing

The following preprocessing steps are applied before training:

* Normalize pixel values from **[0, 255]** to **[0, 1]**
* Reshape images to **(28, 28, 1)** for CNN input
* Use an internal validation split during training

---

## Model Architecture

The CNN consists of:

* Conv2D (32 filters, 3×3) + ReLU
* Batch Normalization
* MaxPooling2D
* Conv2D (64 filters, 3×3) + ReLU
* Batch Normalization
* MaxPooling2D
* Flatten
* Dense (128 units) + ReLU
* Dropout (0.3)
* Dense (10 units) + Softmax

---

## Training Configuration

| Parameter     | Value                           |
| ------------- | ------------------------------- |
| Optimizer     | Adam                            |
| Loss Function | Sparse Categorical Crossentropy |
| Batch Size    | 64                              |
| Epochs        | 20                              |
| Callback      | Early Stopping                  |
| Metric        | Accuracy                        |

---

## Results

**Test Accuracy:** **99.1%**

The model demonstrates excellent performance while maintaining a relatively simple architecture.

Training and validation accuracy/loss curves are also plotted to monitor the learning process.

---

## Repository Structure

```text
.
├── mnist_cnn.ipynb
├── README.md
└── requirements.txt (optional)
```

---

## Getting Started

### Clone the repository

```bash
git clone https://github.com/rudrxnsh/mnist-cnn-classifier.git
cd mnist-cnn-classifier
```

### Install dependencies

```bash
pip install tensorflow numpy matplotlib
```

### Run the notebook

```bash
jupyter notebook mnist_cnn.ipynb
```

or open it in Google Colab.

---

## Future Improvements

* Add confusion matrix visualization
* Display sample predictions
* Save and load trained model weights
* Support inference on custom handwritten digit images
* Experiment with different optimizers and learning rate schedulers
* Add TensorBoard logging
* Compare CNN performance with a simple ANN model

---

## Technologies Used

* Python
* TensorFlow / Keras
* NumPy
* Matplotlib

---

## Learning Outcomes

This project helped reinforce the following concepts:

* Image preprocessing for deep learning
* Convolutional Neural Networks (CNNs)
* Batch Normalization
* Dropout regularization
* Early Stopping
* Model evaluation and visualization
* Training image classification models using TensorFlow/Keras

---

## License

This project is open-source and available under the MIT License.

---

## Author

**Rudransh Tripathi**

GitHub: https://github.com/rudrxnsh
