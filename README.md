# Quantum Machine Learning for Network Intrusion Detection (QML-NISD)

> A comprehensive study comparing **Quantum Machine Learning** and **Classical Machine Learning** approaches for binary network intrusion detection using the NSL-KDD dataset.

---

## 📌 Project Overview

This repository explores the application of both **quantum** and **classical** machine learning techniques to the cybersecurity domain — specifically for network intrusion detection (binary classification: Intrusion vs. Normal traffic).

The project is split into two main components:

| Component | Description |
|---|---|
| 🔬 **Quantum Models** | GPU-accelerated QML models using Qiskit on NSL-KDD (PCA-reduced) |
| 📊 **Classical Baselines** | Classical ML, Boosting/Ensemble, and Deep Learning models for benchmarking |

This unified repository allows a direct apples-to-apples comparison between state-of-the-art quantum approaches and the best classical methods on the same dataset.

---

## 📁 Repository Structure

```
qml-network-intrusion-model/
│
├── qml-in-nisd.ipynb                        # Main QML notebook (Q-SVM, VQC, QNN, etc.)
│
├── classical_baselines/
│   ├── notebook1_classical_ml.ipynb         # Logistic Regression, Naive Bayes, kNN, Decision Tree, SVM
│   ├── notebook2_boosting_ensemble.ipynb    # Random Forest, Extra Trees, GBM, AdaBoost, XGBoost
│   ├── notebook3_deep_learning.ipynb        # MLP, DNN, CNN, RNN
│   ├── results_classical_ml.csv             # Detailed metrics — classical models
│   ├── results_boosting_ensemble.csv        # Detailed metrics — ensemble models
│   ├── results_deep_learning.csv            # Detailed metrics — deep learning models
│   └── catboost_info/                       # CatBoost training artifacts
│
├── SETUP_INSTRUCTIONS.md
└── README.md
```

---

## 🔬 Quantum Models (`qml-in-nisd.ipynb`)

Trained on **4 PCA-reduced features** from NSL-KDD (8000 train / 2000 test samples), with GPU acceleration via Qiskit-Aer + cuStateVec.

| # | Model | Description |
|---|---|---|
| 1 | **Quantum SVM (Q-SVM)** | Quantum kernel-based SVM classifier |
| 2 | **Variational Quantum Classifier (VQC)** | Parameterized quantum circuit with classical optimizer |
| 3 | **Sampler QNN** | Quantum Neural Network using Sampler primitive |
| 4 | **Estimator QNN** | Quantum Neural Network using Estimator primitive |
| 5 | **Q-Logistic Regression** | Quantum-enhanced logistic regression |
| 6 | **Q-Graph Neural Network (Q-GNN)** | Graph-structured quantum circuit |
| 7 | **Classical Baseline (Random Forest)** | Single-tree Random Forest for QML comparison |

**Key QML Features:**
- GPU-accelerated simulation via `qiskit-aer-gpu` + `cuStateVec`
- SPSA and ADAM optimizers to mitigate barren plateaus
- ZZFeatureMap and RealAmplitudes ansatz circuits

---

## 📊 Classical Baselines (`classical_baselines/`)

Trained on the full NSL-KDD dataset with train sizes up to 500K samples. Three notebooks cover the full spectrum of classical approaches:

### Notebook 1 — Classical ML Models

| Model | Train Size | Accuracy | F1 Score | Latency |
|---|---|---|---|---|
| Logistic Regression | 200K | 99.48% | 99.73% | ~0.018 µs |
| Gaussian Naive Bayes | 200K | 83.85% | 90.96% | ~0.28 ms |
| Multinomial Naive Bayes | 200K | 98.48% | 99.22% | ~0.032 µs |
| kNN (k=5) | 100K | 99.69% | 99.84% | ~0.82 ms |
| Decision Tree | 200K | 99.86% | 99.93% | ~0.07 µs |
| SVM (LinearSVC) | 200K | 99.49% | ~99.7% | — |

### Notebook 2 — Boosting & Ensemble Models

| Model | Train Size | Accuracy | F1 Score | Throughput |
|---|---|---|---|---|
| Random Forest | 500K | 99.91% | 99.95% | ~2.76M pred/s |
| Extra Trees | 500K | 99.90% | 99.95% | ~2.37M pred/s |
| GBM (sklearn) | 200K | 99.87% | 99.94% | ~2.73M pred/s |
| AdaBoost | 200K | 99.85% | 99.92% | ~262K pred/s |
| XGBoost | 500K | 99.89% | 99.94% | ~7.9M pred/s |

### Notebook 3 — Deep Learning Models

| Model | Train Size | Device | Accuracy | F1 Score |
|---|---|---|---|---|
| MLP (sklearn) | 200K | CPU | 99.73% | 99.86% |
| DNN | 500K | GPU (mps) | 99.71% | 99.85% |
| CNN (1-D conv) | 500K | GPU (mps) | 99.44% | 99.71% |
| RNN | 500K | GPU (mps) | 99.70% | 99.85% |

---

## 🆚 Quantum vs Classical — Comparison

| Category | Best Model | Best Accuracy | Notes |
|---|---|---|---|
| **Quantum** | Q-SVM / VQC | See notebook | PCA-4 features, 8K samples, GPU-simulated |
| **Classical ML** | Decision Tree | **99.86%** | 200K samples, microsecond latency |
| **Ensemble** | Random Forest | **99.91%** | 500K samples, 2.76M pred/s |
| **Deep Learning** | MLP | **99.73%** | 200K samples |

> **Note:** Quantum models operate under fundamentally different constraints (qubit limits, simulation overhead) — they are evaluated for their quantum advantage potential, not raw accuracy alone.

---

## 📂 Dataset

- **Dataset**: NSL-KDD (Network Intrusion Detection)
- **QML models**: 4 principal components (PC1–PC4), 8K train / 2K test samples
- **Classical models**: Full feature set, up to 500K training samples
- **Classes**: Binary — Intrusion (1) vs. Normal (0)
- **Source**: [Kaggle — NSL-KDD Final Dataset](https://www.kaggle.com/datasets/ommishra11/final-dataset)

---

## ⚙️ Dependencies

### Quantum Models
```bash
pip install numpy==1.26.4 qiskit==1.0.2 qiskit-aer-gpu==0.14.1 \
            qiskit-machine-learning==0.7.2 qiskit-algorithms==0.3.0
```

### Classical Baselines
```bash
pip install scikit-learn pandas numpy xgboost catboost torch tensorflow
```

**Python 3.10+** recommended for all notebooks.

---

## 🚀 Usage

### Quantum Models
Open `qml-in-nisd.ipynb` in **Google Colab** (recommended — requires GPU for Qiskit-Aer-GPU) or locally with CUDA GPU support.

### Classical Baselines
The three notebooks in `classical_baselines/` can be run on any machine (GPU optional for deep learning):

```
classical_baselines/notebook1_classical_ml.ipynb      # No GPU needed
classical_baselines/notebook2_boosting_ensemble.ipynb # No GPU needed
classical_baselines/notebook3_deep_learning.ipynb     # GPU recommended
```

---

## 👤 Author

**OM Mishra**  
Electronics and Communication Engineering, IIIT Dharwad

Classical baselines contributed from: [sasukeurahara/QML-Intrusion-Detection](https://github.com/sasukeurahara/QML-Intrusion-Detection)

---

## 📄 License

This project is open source and available for research and educational purposes.

---

## 📚 Related Work

- Quantum kernel methods for classification
- Variational quantum algorithms (VQAs)
- Hybrid quantum-classical neural networks
- GPU acceleration of quantum circuit simulators
- Ensemble methods for cybersecurity applications

---

## 📝 Citation

If you use this work, please cite:
```bibtex
@misc{mishra2026qml_nisd,
  title={Quantum Machine Learning for Network Intrusion Detection},
  author={Mishra, OM},
  year={2026},
  url={https://github.com/om520/qml-network-intrusion-model}
}
```

---

## 🔗 References

- [Qiskit Documentation](https://qiskit.org/)
- [NSL-KDD Dataset on Kaggle](https://www.kaggle.com/datasets/ommishra11/final-dataset)
- [Quantum Machine Learning — Baidu](https://qml.baidu.com/)
- [Scikit-learn](https://scikit-learn.org/)
- [XGBoost](https://xgboost.readthedocs.io/)
- [Classical Baselines Source](https://github.com/sasukeurahara/QML-Intrusion-Detection)
