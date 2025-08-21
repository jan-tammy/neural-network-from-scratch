# MNIST Digit Recognizer: From Scratch vs. TensorFlow

## Overview
This project demonstrates how to build a **neural network from scratch using NumPy and Pandas** and compare it against a neural network implemented with **TensorFlow**.  

The goal is to understand the **mathematical foundations of neural networks** (forward propagation, backpropagation, and gradient descent) while also seeing the efficiency and performance benefits of modern deep learning frameworks.

---

## Project Workflow
1. **Data Preparation**
   - Load and preprocess the MNIST dataset.
   - Flatten 28×28 images into 1D vectors (784 features).
   - Normalize pixel values.

2. **NumPy Neural Network**
   - Implement forward propagation.
   - Apply activation functions (ReLU, softmax).
   - Implement backpropagation manually.
   - Train using vanilla gradient descent.

3. **TensorFlow Neural Network**
   - Build a simple feedforward neural network with Keras.
   - Compile with optimizer (`SGD`/`Adam`), loss (`sparse_categorical_crossentropy`), and accuracy metric.
   - Train and validate the model.

4. **Evaluation**
   - Compare training accuracy between NumPy and TensorFlow models.
   - Visualize predictions and performance metrics.

---

## Results
- **NumPy Neural Network Accuracy:** ~90.9%  
- **TensorFlow Neural Network Accuracy:** ~92.7%  

Both models perform comparably, with TensorFlow offering a slight performance boost due to optimized training routines.

---

## Key Takeaways
- Implementing a neural network from scratch provides deep insight into how backpropagation and optimization work under the hood.
- TensorFlow/Keras significantly simplifies model building and training, making it suitable for larger, production-scale models.
- This project highlights the trade-off between **learning fundamentals** and **leveraging frameworks for efficiency**.

---

## Technologies Used
- Python  
- NumPy  
- Pandas  
- Matplotlib  
- TensorFlow / Keras

---

## Author
Janhavi Tamhankar
