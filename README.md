# MNIST Handwritten Digit Classification using TensorFlow

## Project Overview

The goal of this project is to build and improve a Deep Neural Network for handwritten digit classification using the MNIST dataset.

The MNIST dataset contains 60,000 training images and 10,000 test images of handwritten digits (0-9). Each image has a resolution of 28x28 pixels.

---

## Workflow

The following workflow was followed:

1. Load the MNIST dataset.
2. Preprocess the data and reshape images from 28x28 to 784 features.
3. Train a baseline neural network.
4. Perform hyperparameter tuning:

   * Activation functions (tanh, ReLU, sigmoid)
   * Learning rates
   * Number of epochs
   * Hidden layer architectures
5. Evaluate the model using validation accuracy.
6. Display misclassified digits.
7. Apply improvement techniques:

   * Pixel Normalization
   * Dropout Regularization
8. Compare the final results.

---

## Final Model Architecture

Input Layer (784 neurons)

Hidden Layer 1: 512 neurons, ReLU

Hidden Layer 2: 256 neurons, ReLU

Hidden Layer 3: 128 neurons, ReLU

Output Layer: 10 neurons, Softmax

Improvement:

* Dropout(0.2) after Hidden Layer 1
* Dropout(0.2) after Hidden Layer 2

---

## Selected Hyperparameters

| Parameter           | Value                    |
| ------------------- | ------------------------ |
| Activation Function | ReLU                     |
| Learning Rate       | 0.001                    |
| Optimizer           | SGD                      |
| Loss Function       | Categorical Crossentropy |
| Epochs              | 25                       |
| Batch Size          | Default TensorFlow       |

---

## Results

Best model without improvements:

Validation Accuracy: 96.26%

Best model with Dropout:

Validation Accuracy: 97.38%

The Dropout regularization technique improved the model performance and reduced overfitting.

---

## Technologies Used

* Python 3.12
* TensorFlow 2.20.0
* NumPy
* Matplotlib
* Google Colab

---

## Author

Name: Alexandros Gkourdoglou
Ονοματεπώνυμο : Αλέξανδρος Γκούρδογλου
Student ID (AEM): 5013
