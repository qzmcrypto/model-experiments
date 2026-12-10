
# Model Experiments

This repository contains deep learning experiments focused on model implementation, training, transfer learning, fine-tuning, optimization, and performance evaluation.

## Projects

### 1. Custom CNN - MNIST

A custom Convolutional Neural Network trained on the MNIST dataset for handwritten digit classification.

- Data preprocessing
- CNN architecture implementation
- Model training and validation
- Regularization and optimization
- Performance evaluation
- Confusion matrix and classification report

### 2. VGG16 - Flower Classification

Flower classification using ImageNet-pretrained VGG16 on the TF Flowers dataset.

- Transfer learning
- Custom classification head
- Layer freezing and unfreezing
- Fine-tuning
- Model evaluation

## Repository Structure

```text
model-experiments/
├── CNN_MNIST/
├── VGG16_Flowers/
└── README.md
```

## Requirements

- Python
- Git
- Jupyter Notebook
- TensorFlow / Keras
- NumPy
- Matplotlib
- Scikit-learn
- TensorFlow Datasets

## Method 1: Run Locally

### Step 1: Clone the repository

```bash
git clone https://github.com/qzmcrypto/model-experiments.git
cd model-experiments
```

### Step 2: Create a virtual environment

```bash
python -m venv venv
```

Activate the environment on Windows:

```bash
venv\Scripts\activate
```

For Linux or macOS:

```bash
source venv/bin/activate
```

### Step 3: Install dependencies

```bash
pip install tensorflow tensorflow-datasets numpy matplotlib scikit-learn pandas seaborn notebook
```

### Step 4: Launch Jupyter Notebook

```bash
jupyter notebook
```

### Step 5: Run the project

- Open the CNN_MNIST or VGG16_Flowers folder.
- Open the corresponding notebook.
- Update dataset and model-saving paths if required.
- Run the notebook cells sequentially.

## Method 2: Run Using Google Colab

1. Open https://colab.research.google.com/
2. Select File > Open notebook.
3. Select the GitHub tab.
4. Enter the repository URL:

   https://github.com/qzmcrypto/model-experiments

5. Select the required notebook.
6. Enable GPU acceleration if required.
7. Install any missing dependencies and configure storage paths.
8. Run the notebook cells sequentially.

## Notes

- GPU acceleration is recommended for model training.
- An internet connection may be required to download datasets and pretrained weights.
- Google Drive paths should be replaced with local paths when running notebooks locally.
- Training results may vary depending on hardware, random initialization, and software versions.
