# MNIST Handwritten Digit Classifier

A neural network that recognizes handwritten digits (0-9) from the MNIST dataset, built with Keras/TensorFlow.

## Dataset
[MNIST](https://keras.io/api/datasets/mnist/): 70,000 grayscale images of handwritten digits, each 28x28 pixels.
- 60,000 training images
- 10,000 test images

## Approach
- Loaded the dataset directly with `keras.datasets.mnist`
- Normalized pixel values from 0-255 to 0-1
- Built a fully connected neural network:

| Layer | Type | Units | Activation |
|-------|------|-------|------------|
| 1 | Flatten | 784 (28x28) | - |
| 2 | Dense | 128 | ReLU |
| 3 | Dense | 64 | ReLU |
| 4 | Dense | 32 | ReLU |
| 5 | Dense | 10 | Softmax |

- Compiled with the Adam optimizer and sparse categorical cross-entropy loss
- Trained with a 20% validation split
- Evaluated on the 10,000 test images

## Results
Test accuracy: 98 percent

Training and validation accuracy/loss curves are plotted at the end of the notebook
