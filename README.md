# MNIST-NN-From-Scratch

Hand-coded neural networks trained on MNIST using only NumPy — no frameworks, no black boxes. These notebooks build the mathematical and intuitive foundation for the larger [`Keras From Scratch`](https://github.com/ommallick02/Keras-From-Scratch) project.

## Why this repo?

Before reimplementing Keras from scratch, you need to deeply understand how neural networks actually work under the hood: forward propagation, backpropagation, weight initialization, activation functions, loss computation. This repo makes that explicit by coding everything in NumPy.

## Quick start

```bash
git clone https://github.com/yourusername/mnist-nn-from-scratch.git
cd mnist-nn-from-scratch
pip install -r requirements.txt
jupyter notebook notebooks/mnist-nn-2layer-master.ipynb
```

The MNIST data is already included. Run any notebook and you're learning.

## What's inside

Four progressively structured implementations in `notebooks/`:

- **`notebooks/mnist-nn-base.ipynb`** — the simplest starting point; a basic two-layer network.
- **`notebooks/mnist-nn-2layer-master.ipynb`** — the primary reference implementation; two-layer architecture (784 → 10 hidden → 10 output) with ReLU and softmax. ~83% accuracy. Clean, well-structured code suitable for learning.
- **`notebooks/mnist-nn-2layer-variant.ipynb`** — same approach, different hidden layer size (784 → 28 hidden → 10 output). ~86% accuracy. Shows how architecture choices affect performance.
- **`notebooks/mnist-nn-3layer.ipynb`** — a deeper network (784 → 784 → 28 → 10 output). Demonstrates multi-layer backpropagation and the math of stacked dense layers.

## Architecture & math

Each notebook implements:

1. **Parameter initialization** — weight matrices and biases sampled from a uniform distribution.
2. **Forward propagation** — linear transformation (`Z = W·X + b`) followed by activation (`ReLU` for hidden, `softmax` for output).
3. **Loss computation** — cross-entropy for multi-class classification.
4. **Backpropagation** — gradients computed layer-by-layer, from output back to input.
5. **Gradient descent** — weight updates based on computed gradients.
6. **Evaluation** — accuracy on training and development sets; visualization of predictions.

All implemented in pure NumPy (no TensorFlow, Keras, PyTorch, etc.).

## Data

The MNIST dataset is included in this repo as `data/train.csv`:
- **Input:** 28×28 grayscale images, flattened to 784-dimensional vectors.
- **Output:** 10 digit classes (0–9).
- **Data format:** CSV (pixel values 0–255, then normalized).

The notebooks are already configured to load from `data/train.csv`, so you can run them directly after cloning.

## Running the notebooks

```bash
jupyter notebook notebooks/mnist-nn-2layer-master.ipynb
```

Or open Jupyter and navigate to `notebooks/` to select any of the four notebooks. Each notebook is self-contained and trains a network on MNIST from scratch. You'll see:
- Training progress (loss and accuracy over iterations)
- Development set evaluation
- Example predictions and misclassifications

**No setup required** — just clone, install dependencies, and run. The data is included.

## Expected results

- **2-layer (base):** ~83% accuracy
- **2-layer (variant):** ~86% accuracy
- **3-layer:** ~86% accuracy

These are reasonable for a simple dense network trained from scratch. Accuracy depends on hyperparameters (learning rate, number of iterations, initialization).

## Key learnings

- How matrix operations encode neural network computations.
- The chain rule in backpropagation.
- Why activation functions matter (ReLU for non-linearity, softmax for probability).
- How to diagnose and debug training (track loss, check gradient magnitudes).
- Trade-offs between architecture depth/width and training time/accuracy.

## Next steps

These notebooks are foundations for [`Keras From Scratch`](https://github.com/ommallick02/Keras-From-Scratch), where these ideas are abstracted into reusable layers, models, and training loops—building a Keras-like API from the ground up.

## Notes

- **Educational focus:** Code prioritizes clarity over performance. Not optimized for speed.
- **NumPy only:** Deliberately avoids frameworks to make every operation explicit.
- **MNIST:** A simple, well-understood dataset ideal for learning. Real-world use requires more robust architectures and data.

## Requirements

- Python 3
- NumPy
- Pandas
- Matplotlib

```bash
pip install numpy pandas matplotlib
```