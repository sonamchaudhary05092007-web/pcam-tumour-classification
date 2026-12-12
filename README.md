# pcam-tumour-classification
# Project 9: Tumour vs Healthy Tissue (PatchCamelyon)

**This is a learning project, not a medical tool.**

## What it does
Fine-tunes an ImageNet-pretrained ResNet18 to classify 96x96 tissue
patches as tumour or healthy, using the PatchCamelyon dataset.

## Results (16,000 test patches)
- Accuracy: 85.2% | AUC: 0.943
- Tumours caught: 5,962 / 8,018 (74.4% sensitivity)
- Tumours missed: 2,056
- False alarms: 317 (4.0%)

## How to run
1. Open the notebook on Kaggle: [https://www.kaggle.com/code/sonamchaudhary1001/tumor-classification/notebook]
2. Turn on GPU and Internet, add the dataset
   "Metastatic Tissue Classification - PatchCamelyon" (andrewmvd)
3. Click Run All

## Files
- notebook (.ipynb): full code

## Notes
Seed fixed (42), mixed precision, best checkpoint saved.
Validation accuracy was 89.1% but test accuracy was 85.2%.
