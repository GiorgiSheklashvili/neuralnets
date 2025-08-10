# Neural Network in Go

A simple neural network in Go that trains on the Iris dataset to classify flower species and reports test accuracy.

## Overview

This project implements a basic feedforward neural network from scratch using Go.  
It uses `gonum` for matrix operations and supports configurable layer sizes.

## Workflow

1. Load the Iris dataset (4 features, 3 species)
2. Initialize the network with the chosen configuration
3. Train over multiple epochs using forward and backward passes. Training is done using backpropagation to adjust weights and minimize error.
4. Evaluate accuracy on a test set

## Usage

```bash
go mod init neuralnets
go mod tidy
go build
./neuralnets
```
