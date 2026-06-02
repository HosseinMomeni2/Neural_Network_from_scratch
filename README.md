# Multi-Layer Neural Network from Scratch

[![Python Version](https://img.shields.io/badge/python-3.7+-blue.svg)](https://python.org)

A fully connected multi-layer neural network implemented from scratch using NumPy, with support for multiple activation functions and optimization techniques. Trained and tested on the MNIST handwritten digit recognition dataset.

## Table of Contents
- [Overview](#overview)
- [Features](#features)
- [Architecture](#architecture)
- [Results](#results)
- [Hyperparameters](#hyperparameters)
- [Implementation Details](#implementation-details)

## Overview

This project implements a **3-layer fully connected neural network** from scratch using only NumPy. The network is designed for multi-class classification and is demonstrated on the MNIST dataset (handwritten digits 0-9). The implementation includes:

- Forward and backward propagation algorithms
- Support for Sigmoid and ReLU activation functions
- Mini-batch gradient descent optimization
- Configurable network architecture
- Real-time training metrics

## Features

- **Customizable Architecture**: Adjustable number of neurons in each hidden layer
- **Activation Functions**: Support for both Sigmoid and ReLU activations
- **Optimization**: Mini-batch gradient descent with configurable batch size
- **Gradient Clipping**: Prevents gradient explosion during training
- **Training Metrics**: Real-time loss and accuracy tracking
- **MNIST Support**: Ready-to-use data loading and preprocessing

## Architecture
- **Layers**:  
    Input Layer (784 neurons) →  
    Hidden Layer 1 (configurable) →  
    Hidden Layer 2 (configurable) →  
    Output Layer (10 neurons)

- **Activations**:  
    Hidden Layers: Sigmoid or ReLU  
    Output Layer: Softmax

- **Loss Function**:  
    Cross-Entropy Loss  
    Optimizer: Mini-batch Gradient Descent


## Results

### Test Accuracy on MNIST

| Activation | Architecture | Learning Rate | Batch Size | Epochs | Test Accuracy |
|------------|--------------|---------------|------------|--------|----------------|
| ReLU | 128-64-10 | 0.1 | 128 | 50 | 95.23% |
| ReLU | 128-64-10 | 0.1 | 128 | 100 | 95.87% |
| ReLU | 256-128-10 | 0.1 | 256 | 50 | 96.12% |
| Sigmoid | 128-64-10 | 0.1 | 128 | 50 | 92.45% |
| Sigmoid | 128-64-10 | 0.05 | 128 | 100 | 93.18% |
