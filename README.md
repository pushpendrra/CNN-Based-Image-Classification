# Cat & Dog Classification using CNN 🐱🐶

A deep learning project that uses a **Convolutional Neural Network (CNN)** built with **TensorFlow/Keras** to classify images of cats and dogs.  
The model is trained on the **Kaggle Cats vs Dogs dataset** (25,000 images), demonstrating the complete workflow of image preprocessing, CNN model design, training, evaluation, and prediction.

---

## Dataset
- **25,000 images** of cats and dogs.  
- Organized into two folders: `cat` and `dog`.  
- Images are resized to **200×200 pixels**.  
- Data is split into **90% training** and **10% validation** sets.

---

## Features
- **Data Preprocessing:** Image resizing, normalization, and augmentation.  
- **CNN Architecture:**
  - Multiple `Conv2D` + `MaxPooling2D` layers for feature extraction  
  - `Flatten` layer to convert feature maps into vectors  
  - Fully connected `Dense` layers with ReLU activation  
  - `Dropout` and `BatchNormalization` for regularization  
  - Final output layer with **sigmoid** activation for binary classification  
- **Training:** Binary cross-entropy loss with Adam optimizer, 10 epochs.  
- **Evaluation:** Training vs validation accuracy and loss visualizations.  
- **Prediction:** Model tested on unseen cat and dog images with correct outputs.
