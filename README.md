# Quantum Machine Learning Classifier
### Project 20 — Quantum Machine Learning & Kernel Methods

## Overview

This project explores the application of quantum machine learning to a binary classification problem using a simulated quantum computing environment.

It implements and compares classical Support Vector Machines (SVMs) with two quantum machine learning algorithms:

- Quantum Support Vector Classifier (QSVC)
- Variational Quantum Classifier (VQC)

The project uses the Make Moons dataset and Qiskit to investigate how quantum feature maps and variational circuits can be applied to machine learning.

## Objectives

- Implement classical machine learning baselines.
- Build a quantum feature map using Qiskit.
- Implement a Fidelity Quantum Kernel.
- Train a Quantum Support Vector Classifier.
- Develop a Variational Quantum Classifier.
- Compare classical and quantum model performance.

## Technologies Used

- Python
- Qiskit
- Qiskit Machine Learning
- Qiskit Aer
- Scikit-learn
- NumPy
- Matplotlib
- Seaborn
- Pandas
- Google Colab

## Dataset

The project uses the Scikit-learn Make Moons dataset.

Configuration:

- Total samples: 120
- Features: 2
- Noise: 0.15
- Training samples: 90
- Testing samples: 30
- Feature scaling: 0 to π

The dataset is divided using stratified train-test splitting.

## Models Implemented

### 1. Classical Machine Learning

- Linear Support Vector Machine
- RBF Support Vector Machine

### 2. Quantum Machine Learning

**Quantum Support Vector Classifier (QSVC)**

- 2-qubit ZZ Feature Map
- 2 repetitions
- Linear entanglement
- Fidelity Quantum Kernel

**Variational Quantum Classifier (VQC)**

- 2 qubits
- RealAmplitudes ansatz
- 3 repetitions
- 8 trainable parameters
- COBYLA optimizer
- Maximum iterations: 150
- StatevectorSampler with 1024 shots

## Experimental Results

| Model | Test Accuracy |
|---|---:|
| Linear SVM | 93.33% |
| RBF SVM | 100.00% |
| Quantum SVM (QSVC) | 80.00% |
| Variational Quantum Classifier (VQC) | 66.67% |

The RBF SVM achieved the highest test accuracy in this experiment.

The QSVC achieved 80% accuracy, while the VQC achieved 66.67%.

These results show that the classical models performed better on this particular dataset and train-test split.

## VQC Training

The VQC optimizer performed 106 loss evaluations.

- Initial loss: 1.1139
- Final loss: 0.7324

The training loss decreased and eventually stabilized during optimization.

## Key Observations

1. Classical SVM models performed strongly on the Make Moons dataset.
2. The quantum kernel approach achieved 80% test accuracy.
3. The VQC demonstrated a reduction in training loss during optimization.
4. Quantum models did not outperform the classical baselines in this experiment.
5. The experiment does not establish quantum speedup or quantum advantage.

## Project Structure

```text
Quantum-ML-Classifier/
│
├── Quantum_ML_Classifier_Project20.ipynb
├── README.md
├── results/
│   ├── classical_vs_quantum.png
│   └── vqc_training_loss.png
│
└── report/
    └── Quantum_ML_Project_Report.pdf
```

## Installation

Install the required Python libraries:

```bash
pip install qiskit qiskit-aer qiskit-machine-learning scikit-learn numpy matplotlib seaborn pandas pylatexenc
```

## How to Run

1. Open the Jupyter notebook in Google Colab.
2. Install the required dependencies.
3. Execute the notebook cells in order.
4. Generate the dataset and train the classical models.
5. Construct and evaluate the quantum kernel model.
6. Train and evaluate the VQC.
7. Review the final comparison charts.

## Limitations

- The experiment uses a relatively small synthetic dataset.
- Results are based on one train-test split.
- Quantum circuit simulation is used rather than execution on real quantum hardware.
- The results should not be interpreted as evidence of quantum advantage.

## Conclusion

This project demonstrates the implementation of classical and quantum machine learning classifiers using Python and Qiskit.

It provides a practical comparison of Linear SVM, RBF SVM, QSVC, and VQC on a binary classification dataset.

The experiment highlights both the potential and current limitations of quantum machine learning approaches for small-scale classification tasks.

## Author

**Kamal Kant**

B.Tech — Computer Science and Engineering (Artificial Intelligence)

Project: Quantum Machine Learning Classifier — Project 20
