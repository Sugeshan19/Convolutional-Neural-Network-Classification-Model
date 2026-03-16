# CNN Classification Model

## Overview

This project implements a Convolutional Neural Network (CNN) in PyTorch to classify handwritten digits from the MNIST dataset. The full workflow is contained in the notebook `ex3.ipynb`, including dataset loading, model definition, training, evaluation, and sample predictions.

The project is suitable as a compact deep learning practice project for image classification fundamentals, especially for understanding how CNNs process grayscale image data.

## Project Highlights

- Built with PyTorch and TorchVision
- Trains a CNN on the MNIST handwritten digit dataset
- Uses convolution, max-pooling, and fully connected layers for classification
- Tracks training and test loss across epochs
- Visualizes training progress with loss and accuracy plots
- Evaluates predictions with a confusion matrix
- Demonstrates inference on individual test images

## Model Architecture

The notebook defines a custom CNN with the following structure:

1. Convolution layer: `1 -> 6` channels, `3x3` kernel
2. Max-pooling layer
3. Convolution layer: `6 -> 16` channels, `3x3` kernel
4. Max-pooling layer
5. Fully connected layer: `5 x 5 x 16 -> 120`
6. Fully connected layer: `120 -> 84`
7. Output layer: `84 -> 10`

The final layer produces predictions for the 10 digit classes: `0` through `9`.

## Dataset

The model is trained on the MNIST dataset, a standard benchmark for handwritten digit recognition.

- Training samples: `60,000`
- Test samples: `10,000`
- Image size: `28 x 28`
- Channels: `1` grayscale channel

The dataset is automatically downloaded into the local `data/` directory when the notebook is run.

## Repository Structure

```text
CNN_Classification_Model-main/
|-- ex3.ipynb
`-- README.md
```

## Requirements

Install the required Python packages before running the notebook:

```bash
pip install torch torchvision matplotlib numpy scikit-learn seaborn torchsummary notebook
```

## How To Run

1. Clone the repository.
2. Open the project folder.
3. Install the required dependencies.
4. Launch Jupyter Notebook or open the notebook in VS Code.
5. Run the cells in `ex3.ipynb` from top to bottom.

Example:

```bash
jupyter notebook
```

Then open `ex3.ipynb` and execute the notebook sequentially.

## Workflow In The Notebook

The notebook covers the following steps:

1. Import required libraries
2. Download and load the MNIST dataset
3. Create training and test data loaders
4. Define the CNN architecture
5. Configure the loss function and optimizer
6. Train the model for multiple epochs
7. Plot loss and accuracy trends
8. Evaluate predictions on the test set
9. Generate a confusion matrix
10. Run inference on individual handwritten digit samples

## Output And Evaluation

When executed, the notebook produces:

- Model summary information
- Training progress logs
- Training and validation loss plots
- Training and validation accuracy plots
- Confusion matrix output
- Predictions for selected test images

These outputs help verify both learning progress and final classification behavior.

## Learning Goals

This project demonstrates practical concepts in deep learning, including:

- Image preprocessing and batching
- CNN feature extraction
- Multi-class classification
- Model training with backpropagation
- Performance visualization
- Basic error analysis using a confusion matrix

## Possible Improvements

- Add normalization and explicit preprocessing documentation
- Save trained model weights for reuse
- Move the notebook workflow into modular Python scripts
- Add reproducible evaluation metrics in the README
- Include example prediction screenshots in the repository
- Add a `requirements.txt` file for easier setup

## Tech Stack

- Python
- PyTorch
- TorchVision
- NumPy
- Matplotlib
- Seaborn
- scikit-learn
- Jupyter Notebook

## Author

Created as a CNN-based handwritten digit classification project using the MNIST dataset.