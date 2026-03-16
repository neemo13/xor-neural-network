# XOR Neural Network

## Project Overview

This project implements a neural network to solve the classic XOR problem using two approaches: a manual implementation with **NumPy** and a framework-based implementation using **PyTorch**.

The goal is to help learners understand the fundamentals of neural networks, including forward and backward propagation, weight updates, and training dynamics, while comparing raw implementation to modern deep learning frameworks.

---

## Problem Statement

The XOR (exclusive OR) problem is a classic problem in machine learning where a network must learn the mapping:

| Input | Output |
| ----- | ------ |
| 0, 0  | 0      |
| 0, 1  | 1      |
| 1, 0  | 1      |
| 1, 1  | 0      |

Linear models cannot solve XOR due to its non-linear nature. A neural network with at least one hidden layer is required to model the non-linear decision boundary.

---

## Dataset Description

The XOR dataset is small and synthetic. Each row represents a 2-dimensional input and a corresponding target output:

* X – Input features (2 binary values)
* y – Target output (0 or 1)

| Feature 1 | Feature 2 | Target |
| --------- | --------- | ------ |
| 0         | 0         | 0      |
| 0         | 1         | 1      |
| 1         | 0         | 1      |
| 1         | 1         | 0      |

---

## Project Workflow

1. Implement XOR neural network from scratch using **NumPy**

   * Initialize weights and biases
   * Implement sigmoid activation and derivatives
   * Train using gradient descent
   * Evaluate predictions

2. Implement XOR neural network using **PyTorch**

   * Define `nn.Module` with hidden and output layers
   * Train using MSE loss and SGD optimizer
   * Compare results with NumPy implementation

---

## Neural Network Architecture

* Input layer: 2 neurons
* Hidden layer: 2 neurons with sigmoid activation
* Output layer: 1 neuron with sigmoid activation
* Loss function: Mean Squared Error (MSE)
* Optimizer: Gradient Descent (NumPy) / SGD (PyTorch)

---

## Evaluation Metrics

* Mean Squared Error (MSE)
* Accuracy of predicted outputs (rounded predictions)

---

## Technologies Used

* Python
* NumPy
* PyTorch

---

## Project Structure

xor-neural-network/

├── README.md
├── requirements.txt
├── numpy_xor.py
└── pytorch_xor.py

---

## Author

GitHub: neemo13

