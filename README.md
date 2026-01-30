# CIFAR-10 Image Classification using Artificial Neural Network (ANN)

This project demonstrates image classification on the CIFAR-10 dataset using a simple Artificial Neural Network (ANN) built with TensorFlow and Keras.

The goal of this project is to understand the basics of deep learning, image preprocessing, and neural network training using a standard benchmark dataset.

---

##  Dataset

**CIFAR-10 Dataset**
- 60,000 color images (32x32)
- 10 classes:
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
- 50,000 training images
- 10,000 testing images

---

##  Model Architecture

The model used in this project is a **Fully Connected Artificial Neural Network (ANN)**.

### Architecture Details:
- **Input Layer:** Flatten layer (32×32×3 → 3072 features)
- **Hidden Layer:** Dense layer with 128 neurons (ReLU activation)
- **Output Layer:** Dense layer with 10 neurons (Softmax activation)

```text
Flatten → Dense(128, ReLU) → Dense(10, Softmax)
