# Quantum GAN for Bars and Stripes

This repository holds the code developed as part of the QIST4320 - Quantum Computation and Quantum Programming course mini-project (see [instructions.pdf](instructions.pdf)) for our 3-students group. 

The main goal was to implement a Quantum Generative Adversarial Network (QGAN) desined to learn and generate "Bars and Stripes" patterns. It utilizes a Parametrized Quantum Circuit (PQC) as the generator and a classical neural network as the discriminator. Topics like choosing the right ansatz for the PQC and utililzing the Wasserstein distance for the loss functions were explored.

## Project Structure

The project is organized into the following directories:

*   **`notebooks/quantum/`**: Contains the main QGAN implementations.
    *   `QGANBS.ipynb`: The primary notebook for the Bars and Stripes QGAN, with which we did most of our experiments.
    *   `QGANBS-4x4.ipynb`: Extended version for experiments with larger grid sizes.
    *   `QGAND.ipynb`: Variant for learning diagonal patterns.
    *   `apx_QGAN.ipynb`: Basic QGAN implementation from an online apX tutorial.
    *   `infer_QGANBS.ipynb`: Notebook for inference using trained models.
*   **`notebooks/classical/`**: Contains classical GAN experiments used for building intuition with adversarial learning.
    *   Includes `ClassicalGAN_faces.ipynb`, `ClassicalGAN_Gaussian.ipynb`, and others.
*   **`models/`**: Stores trained model weights and parameters.
    *   `discriminator_state.pth`, `gen_params.pt`, etc.
*   `presentation.pdf`: Project presentation slides.
*   `instructions.pdf`: Instructions for the course project.

## Installation

1.  Clone the repository.
2.  Install the required dependencies:

```bash
pip install -r requirements.txt
```

**Requirements:**
*   Python 3.8+
*   PennyLane
*   PyTorch
*   Matplotlib
*   NumPy
*   SciPy
*   NetworkX
*   (Optional) Jupyter Notebook/Lab to run the `.ipynb` files.

## Usage

The main QGAN implementations can be found in `notebooks/quantum/`.

To run the main Bars and Stripes experiment:
1.  Open `notebooks/quantum/QGANBS.ipynb`.
2.  Run the cells sequentially to train the QGAN.

## References

References used for this project can be found in the final slide of our [Presentation](presentation.pdf).
