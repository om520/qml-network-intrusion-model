# Setup Instructions

## Adding the Notebook File via Git

The main notebook file (`qml-in-nisd.ipynb`) needs to be added to this repository. You can do this using the following Git commands:

### Option 1: Using Git CLI (Recommended)

```bash
# Clone the repository
git clone https://github.com/om520/qml-network-intrusion-model.git
cd qml-network-intrusion-model

# Download the notebook from Kaggle or copy it to this directory
# Place the file: qml-in-nisd.ipynb in the root directory

# Add the notebook file
git add qml-in-nisd.ipynb

# Commit the changes
git commit -m "Add QML network intrusion detection notebook"

# Push to GitHub
git push origin main
```

### Option 2: Using GitHub Web Interface

1. Navigate to: https://github.com/om520/qml-network-intrusion-model/upload
2. Click "Choose your files" or drag-and-drop the `qml-in-nisd.ipynb` file
3. Add a commit message like "Add QML network intrusion detection notebook"
4. Click "Commit changes"

### Option 3: Using GitHub CLI

```bash
# If you have GitHub CLI installed
gh repo clone om520/qml-network-intrusion-model
cd qml-network-intrusion-model

# Copy the notebook file here
cp ~/Downloads/qml-in-nisd.ipynb ./

# Create a new branch (optional)
git checkout -b add-notebook

# Add and commit
git add qml-in-nisd.ipynb
git commit -m "Add QML network intrusion detection notebook"

# Push
git push origin add-notebook

# Create a Pull Request (optional)
gh pr create --title "Add QML notebook" --body "Adds the main Jupyter notebook for QML-based intrusion detection"
```

## Downloading the Notebook from Kaggle

If you need to obtain the notebook:

1. Visit: https://www.kaggle.com/code/ommishra11/qml-in-nisd/notebook
2. Click "Download" button
3. Select "Download as .ipynb" option
4. Save the file as `qml-in-nisd.ipynb`

## Repository Structure

After adding the notebook, the repository structure should look like:

```
qml-network-intrusion-model/
├── README.md                  # Project overview
├── SETUP_INSTRUCTIONS.md      # This file
├── qml-in-nisd.ipynb         # Main notebook (to be added)
└── .gitignore               # Git ignore rules (optional)
```

## Running the Notebook

### Local Setup (with GPU)

```bash
# Install dependencies
pip install numpy==1.26.4 qiskit==1.0.2 qiskit-aer-gpu==0.14.1 qiskit-machine-learning==0.7.2 qiskit-algorithms==0.3.0

# Run Jupyter
jupyter notebook qml-in-nisd.ipynb
```

### Google Colab (Recommended - Free GPU)

1. Upload the notebook to Google Colab
2. Follow the installation instructions in the notebook
3. Run the cells sequentially

## GPU Requirements

- **NVIDIA GPU**: Tesla T4 or better recommended
- **CUDA**: Compatible with Qiskit-Aer-GPU
- **Memory**: Minimum 8GB VRAM

## Troubleshooting

### GPU Not Detected
- Verify CUDA installation: `python -c "import torch; print(torch.cuda.is_available())"`
- Ensure Qiskit-Aer-GPU is properly installed
- Check NVIDIA driver version

### Dependencies Issues
- Create a fresh virtual environment: `python -m venv venv`
- Activate it: `source venv/bin/activate` (Linux/Mac) or `venv\Scripts\activate` (Windows)
- Install dependencies from scratch

### Barren Plateau Problems
- The notebook uses SPSA and ADAM optimizers to mitigate this
- Smaller circuit depths and datasets can help convergence
- Consider increasing max iterations or learning rates

## Contributing

To contribute improvements:
1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Make your changes
4. Commit with descriptive messages
5. Push and create a Pull Request

## License

This project is open source for research and educational purposes.
