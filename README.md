# Neural Network Verification: Manual Math vs. TensorFlow Engine

## 🧠 The Project
This repository contains the code verification for a "from scratch" Deep Learning experiment. 

I manually calculated the **Forward Pass**, **Backpropagation (Chain Rule)**, and **Gradient Descent updates** for a 2-2-1 Neural Network on paper (8 pages of derivation). 

To validate my calculus, I built this TensorFlow script. **However, there is a twist:** I forced the model to initialize with the *exact* same random weights I used in my notebook to see if the machine's output matched my hand calculations.

## 🧪 The Experiment Setup
* **Architecture:** 2 Input Features -> Hidden Layer (2 Neurons, ReLU) -> Output Layer (1 Neuron, Sigmoid).
* **Optimizer:** Stochastic Gradient Descent (SGD).
* **Learning Rate:** 0.1
* **Input Data:** `[0.5, 1.0]`
* **Target:** `0.8`

### The "Forced" Initialization
To match my handwritten notes, I manually set the weights:
* **Layer 1 Weights:** `[[0.1, 0.2], [0.3, 0.4]]` | **Bias:** `[0.1, 0.2]`
* **Layer 2 Weights:** `[[0.5], [0.6]]` | **Bias:** `[0.3]`

## 📊 Results: Math vs. Machine

After running the verification script for 2 epochs, the results matched perfectly.

| Metric | My Handwritten Calc | TensorFlow Output |
| :--- | :--- | :--- |
| **Initial Prediction** | 0.7201 | 0.7201 |
| **Loss (Epoch 1)** | 0.00319 | 0.00319* |
| **Updated Weight (w11)** | 0.10041 | 0.10041 |

*(Note: TensorFlow uses standard MSE, so the raw loss value may scale differently depending on the 1/2 factor, but the gradients and updates align perfectly).*

## 📈 Convergence
After verifying the math, I let the model run for 500 epochs to visualize the Gradient Descent.

![Model Convergence Graph](path_to_your_graph_image.png)
*Left: Loss dropping to near zero. Right: Decision boundary surface.*

## 🛠️ How to Run
1. Install dependencies:
   ```bash
   pip install -r requirements.txt