# Evaluasi Rekayasa Fitur Temporal dan Optimasi Threshold untuk Deteksi Kegagalan Kompresor Kereta Api pada Data Tidak Seimbang

Final Project EAS Machine Learning II — Track A: Imbalanced Classification

## Research Team

- Karina Auralia
- Tiara Audrey Anugerah Hadin

Program Studi Sains Data

## Research Overview

Kegagalan kompresor kereta api dapat mengganggu operasional dan meningkatkan kebutuhan pemeliharaan. Namun, pengembangan sistem deteksi berbasis machine learning menghadapi tantangan berupa ketidakseimbangan kelas dan perubahan karakteristik data antarperiode.

Penelitian ini mengevaluasi efektivitas rekayasa fitur temporal dan optimasi threshold dalam mendeteksi kegagalan kompresor kereta api menggunakan pendekatan machine learning klasik dengan validasi kronologis.

## Dataset

| Characteristic | Description |
|---|---|
| Dataset | MetroPT-3 |
| Source | UCI Machine Learning Repository |
| Observations | 1,516,948 |
| Sensor Features | 15 |
| Failure Events | 4 |
| Normal Class | 98.03% |
| Failure Class | 1.97% |
| Imbalance Ratio | 49.64:1 |

Dataset: https://archive.ics.uci.edu/dataset/791/metropt+3+dataset

## Research Methodology

1. Data understanding and exploratory data analysis.
2. Failure event labeling.
3. Chronological data splitting.
4. Baseline modeling.
5. Class Weight and SMOTENC experiments.
6. Temporal feature engineering.
7. Model regularization.
8. Threshold optimization.
9. Ablation study.
10. Final testing and temporal generalization analysis.
11. Confidence interval and paired block bootstrap.
12. Data leakage audit.

## Final Model

Random Forest with temporal feature engineering and light regularization.

- Number of estimators: 100
- Maximum depth: 15
- Minimum samples per leaf: 10
- Random seed: 42
- Number of features: 78
- Decision threshold: 0.005384615384615384

## Experimental Results

| Metric | Validation | Testing |
|---|---:|---:|
| Accuracy | 99.25% | 98.69% |
| Balanced Accuracy | 98.34% | 87.09% |
| Precision | 93.56% | 18.43% |
| Recall | 97.27% | 75.40% |
| F1-Score | 95.38% | 29.62% |
| Average Precision | 96.30% | 25.36% |
| ROC-AUC | 98.82% | 95.29% |

## Key Findings

- Class Weight and SMOTENC did not consistently improve validation performance at the default threshold.
- Temporal feature engineering improved the ability of Random Forest to discriminate between normal and failure observations on the validation set.
- Threshold optimization substantially improved failure recall on the validation set.
- The decline in testing performance indicates limitations in temporal generalization to a previously unseen failure event.
- High accuracy alone is insufficient to assess the reliability of failure detection on imbalanced data.

## Repository Structure

- `data/` — Dataset information and acquisition instructions.
- `notebooks/` — Research implementation.
- `documents/` — Research proposal, IEEE report, model card, datasheet, and contribution statement.
- `presentation/` — Research presentation.
- `results/` — Experimental results and statistical evaluation.
- `figures/` — Original experimental visualizations.
- `config/` — Experiment configuration and environment information.

## Reproducibility

Install the required dependencies listed in `requirements.txt` and obtain the original MetroPT-3 dataset from the official UCI repository.

The research notebook contains the implementation, experimental configurations, evaluation procedures, and saved outputs.

## Research Limitations

This study uses data from a single monitored system with a limited number of documented failure events. The results should not be interpreted as evidence of generalization across different trains or compressor systems.

The model detects documented failure conditions rather than predicting the remaining time before failure.

## Academic Integrity

The experimental results are obtained from the research implementation. Generative AI assistance was used in code development, documentation, and presentation preparation. The authors are responsible for reviewing, validating, and interpreting the research outputs.

## References

The complete references are provided in the IEEE research report in the `documents/` directory.
