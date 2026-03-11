# Quantum Machine Learning for Network Intrusion Detection (QML-NISD)

This repository contains a Quantum Machine Learning implementation for binary network intrusion detection using Qiskit. The project demonstrates GPU-accelerated quantum machine learning models trained on the NSL-KDD dataset.

## Project Overview

This work explores the application of quantum machine learning techniques to the cybersecurity domain, specifically for network intrusion detection. The models are trained on PCA-reduced features from the NSL-KDD dataset and use GPU acceleration (NVIDIA Tesla T4) via Qiskit-Aer for improved performance.

## Models Implemented

1. **Quantum Support Vector Machine (Q-SVM)** - Quantum kernel-based SVM classifier
2. **Variational Quantum Classifier (VQC)** - Parameterized quantum circuit with classical optimizer
3. **Quantum Neural Network Classifiers** - Sampler QNN and Estimator QNN variants
4. **Q-Logistic Regression** - Quantum-enhanced logistic regression
5. **Q-Graph Neural Network (Q-GNN)** - Graph-structured quantum circuit
6. **Classical Baseline (Random Forest)** - For performance comparison

## Features

- GPU-accelerated quantum simulation using Qiskit-Aer with cuStateVec
- Binary classification of network intrusions vs normal traffic
- Comprehensive model evaluation and comparison
- Optimized for reducing barren plateau problems with SPSA and ADAM optimizers
- Feature engineering using PCA for dimensionality reduction

## Dataset

- **Dataset**: NSL-KDD (Network Intrusion Detection)
- **Features**: 4 principal components (PC1-PC4) from PCA transformation
- **Train/Test Split**: 8000 train, 2000 test samples (balanced)
- **Classes**: Binary (Intrusion: 1, Normal: 0)

## Dependencies

- Python 3.12+
- Qiskit 1.0.2
- Qiskit-Aer-GPU 0.14.1
- Qiskit-Machine-Learning 0.7.2
- NumPy 1.26.4
- Scikit-learn
- Pandas

## Installation

```bash
pip install numpy==1.26.4 qiskit==1.0.2 qiskit-aer-gpu==0.14.1 qiskit-machine-learning==0.7.2 qiskit-algorithms==0.3.0
```

## Usage

The main notebook (`qml-in-nisd.ipynb`) contains:
1. Data preparation and preprocessing
2. Quantum circuit design and feature mapping
3. Model training and evaluation
4. Performance comparison across all 8 models

Run the notebook in Google Colab (recommended for GPU access) or locally with GPU support.

## Results

The implementation compares quantum and classical machine learning approaches for network intrusion detection. Results show the effectiveness of GPU-accelerated quantum simulation for hybrid quantum-classical algorithms.

## Author

[OM Mishra] - Electronics and Communication Engineering, IIIT Dharwad

## License

This project is open source and available for research and educational purposes.

## Related Work

This project builds upon quantum machine learning research in:
- Quantum kernel methods for classification
- Variational quantum algorithms
- Hybrid quantum-classical neural networks
- GPU acceleration of quantum simulators

## Citation

If you use this work, please cite:
```
@misc{mishra2026qml_nisd,
  title={Quantum Machine Learning for Network Intrusion Detection},
  author={Mishra, OM},
  year={2026}
}
```

## References

- Qiskit Documentation: https://qiskit.org/
- NSL-KDD Dataset: https://www.kaggle.com/datasets/ommishra11/final-dataset
- Quantum Machine Learning: https://qml.baidu.com/
