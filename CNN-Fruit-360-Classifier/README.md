# CNN Image Classifier: Fruits 360

## Project Overview
This project is a deep learning image classification model built using TensorFlow and Keras. It is designed to accurately identify 257 different classes of fruits and vegetables using the Fruits 360 dataset.

## Technical Stack
* **Framework:** TensorFlow / Keras
* **Language:** Python
* **Environment:** Google Colab (T4 GPU)
* **Dataset:** Fruits 360 (Mihai Oltean, via Kaggle API)

## Model Architecture
The model uses a custom Convolutional Neural Network (CNN) architecture:
* Image Rescaling (1./255)
* 3x Convolutional Blocks (32, 64, 128 filters) with Max Pooling
* Flatten Layer
* Dense Layer (128 neurons, ReLU activation)
* Dropout Layer (0.5) to prevent overfitting
* Output Dense Layer (257 neurons, Softmax activation)

## Performance
* **Epochs:** 10
* **Final Validation Accuracy:** 96%
