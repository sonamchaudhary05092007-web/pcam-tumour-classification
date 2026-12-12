# PCam Tumour Classification

**Project : Tumour vs. Healthy Tissue (PatchCamelyon)**

> **Disclaimer:** This is a learning project and is **not** intended for clinical or medical diagnostic use.

## Overview

Fine-tunes an ImageNet-pretrained **ResNet-18** (`ResNet18_Weights.IMAGENET1K_V1`) in PyTorch to classify `96×96` histopathology image patches as **tumour** or **healthy** tissue using the PatchCamelyon (PCam) dataset.

### Training Setup
- **Dataset split subset:** 60,000 train / 8,000 validation / 16,000 test patches (50% tumour / 50% healthy in train)
- **Hyperparameters:** 4 epochs, batch size `256`, `AdamW` (`lr = 1e-3`, `weight_decay = 1e-4`), `OneCycleLR`
- **Training details:** Mixed precision (`torch.autocast` + `GradScaler`), fixed random seed (`42`), best checkpoint saved by validation accuracy (`resnet18_pcam_best.pt`)

## Results (16,000 Test Patches)

Evaluated on the test split at the default probability threshold (`0.5`):

| Metric | Value |
| :--- | :--- |
| **Validation Accuracy (best, epoch 4)** | 89.1% (`val_loss`: 0.2865) |
| **Test Accuracy** | **85.2%** (`0.8517`) |
| **Test ROC-AUC** | **0.943** (`0.9428`) |
| **Tumours Caught (Sensitivity / TP)** | 5,962 / 8,018 (**74.4%**) |
| **Tumours Missed (FN)** | 2,056 (25.6%) |
| **Healthy Correct (Specificity / TN)** | 7,665 / 7,982 (**96.0%**) |
| **False Alarms (FP)** | 317 (4.0%) |

### Threshold Trade-off (Diagnostic Sweep)
Lowering the classification threshold increases tumour sensitivity at the cost of more false alarms:

| Threshold | Sensitivity | Specificity | Missed (FN) | False Alarms (FP) |
| :---: | :---: | :---: | :---: | :---: |
| `0.1` | 88.0% | 83.8% | 963 | 1,295 |
| `0.2` | 83.0% | 90.3% | 1,367 | 772 |
| `0.3` | 79.6% | 93.2% | 1,638 | 541 |
| `0.5` | 74.4% | 96.0% | 2,056 | 317 |

## How to Run

1. Open the notebook on Kaggle: [Tumor Classification Notebook](https://www.kaggle.com/code/sonamchaudhary1001/tumor-classification/notebook)
2. Enable **GPU** and **Internet** in the Kaggle session settings (Internet is required to download pretrained ResNet-18 weights).
3. Add the Kaggle dataset: **Metastatic Tissue Classification - PatchCamelyon** (`andrewmvd`).
4. Click **Run All**.

## Repository Files

- `tumor-classification (2).ipynb` — Complete PyTorch training, evaluation, error visualization, and threshold analysis notebook *(consider renaming to `tumor-classification.ipynb`)*

## Notes

- Validation accuracy reached **89.1%** while test accuracy was **85.2%**, reflecting domain shift between the PCam validation and test slides.
- Paths in the notebook (`/kaggle/input/...` and `/kaggle/working`) are configured for Kaggle execution.
