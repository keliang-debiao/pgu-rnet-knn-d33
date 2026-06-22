
This repository provides the reproducibility package for **PGU-RNet**, a Physics-Guided Uncertainty-Aware Residual Network for leakage-controlled (d_{33}) prediction and candidate prioritization in KNN-based lead-free piezoelectric ceramics.

PGU-RNet is designed for small-sample materials-informatics settings where high-(d_{33}) compositions are sparse, composition-series leakage can inflate random-split performance, and candidate ranking should account for both predictive uncertainty and chemical feasibility.

## Overview

Lead-free potassium sodium niobate (KNN)-based piezoelectric ceramics are promising alternatives to lead-containing piezoceramics. However, their composition-property relationships are difficult to model because high-(d_{33}) behavior is sparse, process-sensitive, and strongly affected by composition-series context.

This project implements a leakage-controlled machine-learning workflow for:

* (d_{33}) regression in KNN-based lead-free piezoelectric ceramics.
* Composition-series group-split evaluation.
* Physics-guided tabular representation learning.
* Uncertainty-aware prediction.
* High-(d_{33}) candidate prioritization.
* External-compatible validation using shared descriptors.
* Component-level ablation analysis.

The computationally prioritized candidates should be regarded as **synthesis priorities**, not experimentally validated high-performance ceramics. Batch-level synthesis, phase characterization, density measurement, poling-yield assessment, and measured (d_{33}) validation are required before any experimental performance claim can be made.

## Model

**PGU-RNet** stands for:

**Physics-Guided Uncertainty-Aware Residual Network**

The model integrates:

* Train-only preprocessing.
* Composition-series group splitting.
* Physics-guided feature gating.
* Residual MLP-based tabular learning.
* Gaussian uncertainty output.
* High-tail ranking loss.
* High-(d_{33}) auxiliary BCE loss.
* Local smoothness regularization.
* Variance regularization.
* Chemical-feasibility filtering for candidate prioritization.

## Dataset

The main dataset contains:

* 1113 KNN-based ceramic samples.
* 366 composition series.
* Experimental (d_{33}) values in pC/N.
* 65 local descriptors for the full model.

The external-compatible validation uses 63 newly reported samples and only four shared descriptors:

* ST: sintering temperature.
* IDA: ionic descriptor A.
* NMB: number of modified B-site species.
* MVB: mean valence balance.

The external validation is therefore a **four-feature compatible check**, not a direct external validation of the full 65-descriptor model.

## Main Results

Under the strict composition-series group-split protocol over five random seeds, PGU-RNet achieved:

| Metric   |            Result |
| -------- | ----------------: |
| RMSE     | 82.00 ± 8.12 pC/N |
| MAE      | 59.00 ± 5.57 pC/N |
| (R^2)    |     0.570 ± 0.104 |
| Pearson  |     0.770 ± 0.062 |
| Spearman |     0.760 ± 0.066 |

The results support protocol-specific competitive performance under the evaluated KNN dataset and split setting. They should not be interpreted as universal generalization across all lead-free piezoceramic systems.

## External-Compatible Validation

Using only ST, IDA, NMB, and MVB on 63 external samples, the four-feature compatible PGU-RNet obtained:

| Metric            |             Result |
| ----------------- | -----------------: |
| External RMSE     | 100.00 ± 9.73 pC/N |
| External MAE      |  72.00 ± 5.85 pC/N |
| External (R^2)    |      0.220 ± 0.173 |
| External Pearson  |      0.640 ± 0.099 |
| External Spearman |      0.670 ± 0.086 |

These results suggest moderate ranking transferability under restricted feature availability, while absolute prediction accuracy remains limited.

## Candidate Prioritization

Candidate ranking uses:

[
\mathrm{Score}(c)=\tilde{\mu}(c)-0.5\tilde{\sigma}(c)+q(c)+S_{\mathrm{local}}(c)
]

where:

* (\tilde{\mu}(c)) is the normalized predicted (d_{33}).
* (\tilde{\sigma}(c)) is the normalized predictive uncertainty.
* (q(c)) is the high-tail auxiliary score.
* (S_{\mathrm{local}}(c)) is the normalized local-support score.

Chemical feasibility is applied as a hard filter before ranking. Candidates failing KNN-base, lead-free, composition-range, sintering-temperature, or template-level chemical-validity checks are excluded.

The reported candidate outputs are computational synthesis priorities only.

## Recommended Repository Structure

```text
pgu-rnet-knn-d33/
├── README.md
├── LICENSE
├── requirements.txt
├── data/
│   ├── raw/
│   ├── processed/
│   └── external/
├── splits/
│   ├── seed_2026/
│   ├── seed_2027/
│   ├── seed_2028/
│   ├── seed_2029/
│   └── seed_2030/
├── src/
│   ├── preprocessing.py
│   ├── model.py
│   ├── losses.py
│   ├── train.py
│   ├── evaluate.py
│   ├── ablation.py
│   ├── uncertainty.py
│   └── candidate_prioritization.py
├── configs/
│   ├── pgu_rnet_main.yaml
│   ├── pgu_rnet_external_4feature.yaml
│   └── ablation.yaml
├── results/
│   ├── main_group_split/
│   ├── random_split/
│   ├── external_validation/
│   ├── ablation/
│   └── candidates/
├── figures/
└── supplementary/
```

## Installation

Create a clean Python environment:

```bash
conda create -n pgu-rnet python=3.10
conda activate pgu-rnet
pip install -r requirements.txt
```

Suggested dependencies include:

```text
numpy
pandas
scikit-learn
scipy
torch
matplotlib
seaborn
pyyaml
tqdm
```

## Reproducibility Protocol

The main evaluation uses:

* Composition-series group split.
* 70% / 15% / 15% train-validation-test split by composition series.
* Five random seeds: 2026, 2027, 2028, 2029, 2030.
* Train-only median imputation.
* Train-only StandardScaler.
* Train-only target standardization.
* Validation RMSE for model selection.
* Test set used only once for final evaluation.

## Example Usage

Train the main 65-descriptor PGU-RNet model:

```bash
python src/train.py --config configs/pgu_rnet_main.yaml --seed 2026
```

Evaluate a trained model:

```bash
python src/evaluate.py --config configs/pgu_rnet_main.yaml --seed 2026
```

Run the four-feature external-compatible validation:

```bash
python src/evaluate.py --config configs/pgu_rnet_external_4feature.yaml --seed 2026
```

Run component ablation experiments:

```bash
python src/ablation.py --config configs/ablation.yaml
```

Run candidate prioritization:

```bash
python src/candidate_prioritization.py --config configs/pgu_rnet_main.yaml
```

## Ablation Study

The repository supports ablation experiments for:

* w/o physics gate.
* w/o uncertainty head.
* w/o high-tail ranking loss.
* w/o high-tail auxiliary BCE.
* w/o local smoothness regularization.
* w/o variance regularization.
* w/o residual blocks.
* Plain MLP with the same features.
* Four-feature compatible reduced-feature variant.

These experiments are intended to evaluate protocol-specific component contributions under the strict composition-series group-split setting.

## Important Notes

This repository is intended for computational reproducibility. The candidate-prioritization outputs should not be interpreted as experimentally verified high-(d_{33}) ceramic compositions.

Before experimental claims can be made, prioritized candidates require:

* Batch-level synthesis.
* Phase characterization.
* Density measurement.
* Poling-yield assessment.
* Blind measured (d_{33}) validation.
* Repeated-batch reproducibility testing.

## Data Availability

The original data are derived from the publicly available Ma et al. KNN (d_{33}) supplementary dataset and corresponding newly reported external samples. Processed feature matrices, split indices, seed-level predictions, ablation logs, evaluation scripts, and candidate-generation logs may be provided in this repository or made available from the corresponding author upon reasonable request, subject to the redistribution conditions of the original dataset providers.

## Citation

If you use this repository, please cite the associated manuscript:

```text
PGU-RNet: A Physics-Guided Uncertainty-Aware Residual Network for Leakage-Controlled High-d33 Prediction and Candidate Prioritization in KNN-Based Lead-Free Piezoelectric Ceramics.
```

## License

Please add an appropriate license before public release. For academic reproducibility repositories, common choices include MIT, Apache-2.0, or CC BY-NC 4.0, depending on whether code, data, or documentation are being released.

## Contact

For questions about this repository, please contact the corresponding author or open an issue in the GitHub repository.
