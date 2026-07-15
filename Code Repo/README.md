
# ODIR OccuNet v2 Final Results Package

This package contains the consolidated experimental results for the revised ODIR-5K study conducted using a leakage-free patient-level evaluation protocol.

## What changed in the revised implementation

1. The original implementation performed data augmentation before cross-validation for under-represented classes, introducing potential patient-level data leakage.
2. The revised implementation adopts patient-level 5-fold cross-validation.
3. Train, validation and test partitions are generated before any data augmentation.
4. Data augmentation is applied only to the training subset within each fold.
5. All experiments use the identical train/validation/test fold CSVs, ensuring fair comparison across models.
6. All reported results correspond to patient-level evaluation without overlap between train, validation and test patients.

## Models evaluated

- OccuNet
- OccuNet + Attention
- OccuNet + Class Weight
- ResNet50
- EfficientNetB0
- MobileNetV3
- ShuffleNetV2

## Package contents

### Tables

- tables/model_comparison.csv
- tables/paper_table.csv
- tables/dataset_verification.csv
- tables/patient_overlap_check.csv

### Figures

- figures/accuracy_comparison.png
- figures/macro_f1_comparison.png
- figures/weighted_f1_comparison.png

### Statistical analysis

- stats/friedman_test.txt
- stats/wilcoxon_pairwise_tests.csv

### LaTeX

- latex/model_comparison_table.tex

### Summary

- summary/results_summary.txt

## Evaluation protocol

All models were trained and evaluated using:

- Patient-level 5-fold cross-validation
- Identical train/validation/test fold CSVs
- Same image resolution and preprocessing pipeline
- Same evaluation metrics (Accuracy, Macro F1-score and Weighted F1-score)
- Independent test evaluation for every fold

## Notes

The revised implementation follows a stricter and more reproducible experimental protocol than the original implementation by preventing patient-level data leakage. Although the resulting performance metrics are generally lower than those obtained using the earlier protocol, they provide a more reliable estimate of real-world model generalisation.
