# DeepDermaDetect

DeepDermaDetect is a deep learning framework for automatic skin lesion classification using dermoscopic images from the ISIC 2019 dataset.

The project integrates:

- ResNet50 backbone
- CBAM (Convolutional Block Attention Module)
- Patient metadata fusion
- 5-Fold Stratified Cross Validation
- Model Ensemble
- Test Time Augmentation (TTA)
- Class imbalance handling
- Mixed Precision Training
- Resume Training Support

---
pip install -r requirements.txt

# For Apple Silicon (M1/M2/M3/M4)
pip install torch torchvision torchaudio


# Project Structure

```
DeepDermaDetect/
│
├── notebooks/
├── checkpoints/        (ignored)
├── data/               (ignored)
├── results/            (ignored)
├── README.md
├── requirements.txt
├── requirements-dev.txt
├── requirements-lock.txt
└── pyproject.toml
```

---

# Dataset

This project uses the **ISIC 2019 Skin Lesion Dataset**.

Download the dataset from the official ISIC Archive.

After downloading, place the dataset inside:

```
data/raw/isic-2019/
```

The dataset is not included in this repository because of GitHub size limitations.

---

# Environment

- Python 3.13+
- macOS / Linux / Windows
- PyTorch
- TorchVision

---

# Installation

Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/DeepDermaDetect.git
```

Move into the project

```bash
cd DeepDermaDetect
```

Create virtual environment

```bash
python -m venv .venv
```

Activate

macOS/Linux

```bash
source .venv/bin/activate
```

Windows

```bash
.venv\Scripts\activate
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

# Running

Open the notebook

```
notebooks/DeepDermaDetect_E5_MetaFusion_5Fold_TTA.ipynb
```

Run all cells sequentially.

---

# Features

- Skin lesion classification
- Metadata fusion
- CBAM attention
- Cross-validation
- Ensemble inference
- Test-Time Augmentation
- Resume training
- Automatic checkpoint saving

---

# Notes

The following folders are intentionally excluded from GitHub:

- data/
- checkpoints/
- results/
- .venv/

Please download the dataset separately before running the project.

---

# License

For academic and research purposes only.