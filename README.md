# FedSURE-Net

**A Self-Supervised Federated Framework for Trustworthy COVID-19 CT Classification**

FedSURE-Net is a reproducible research implementation that combines SimCLR pretraining, a ResNet18 multi-scale classifier, FedProx local training, Monte Carlo Dropout uncertainty, and reliability-aware federated aggregation.

> **Research use only.** This project is not a medical device and must not be used for clinical diagnosis or treatment decisions.

## Highlights

- Three-client cross-silo federated learning simulation
- Self-supervised CT adaptation using SimCLR
- Layer-3/Layer-4 learned feature fusion
- Channel-spatial attention
- FedProx local objective
- MC-Dropout confidence, entropy, and variance
- Reliability-aware sample-count aggregation
- Calibration, bootstrap intervals, ablation studies, and Grad-CAM

## Dataset

Kaggle: https://www.kaggle.com/datasets/mabdullah0037/federated-hospital-dataset

Expected folder structure:

```text
Hospital_A/COVID
Hospital_A/non-COVID
Hospital_B/COVID
Hospital_B/non-COVID
Hospital_C/COVID
Hospital_C/non-COVID
```

The 2,481-image public collection was divided class-wise into three nearly equal simulated clients. Each client contains 827 images and is split into 70% training, 15% validation, and 15% testing data. These client names do not represent independently acquired hospitals. See [`docs/DATASET.md`](docs/DATASET.md).

## Repository structure

```text
.
├── src/fedct/                  # Reusable Python package
├── configs/                    # Full and smoke-test configurations
├── tests/                      # Core model/aggregation test
├── notebooks/                  # Kaggle training and ablation notebooks
├── scripts/                    # Architecture-result extraction utility
├── paper/                      # LaTeX source, PDF, and figures
├── architecture/               # Editable draw.io architecture
├── results/                    # Selected result tables and figures
├── docs/                       # Dataset, model card, reproducibility guide
├── requirements.txt            # General local installation
├── requirements-kaggle.txt     # Kaggle dependencies
├── pyproject.toml              # Installable package metadata
├── CITATION.cff                # GitHub citation metadata
└── LICENSE                     # MIT License
```

## Quick start on Kaggle

1. Create a Kaggle notebook and enable a GPU.
2. Attach the dataset above.
3. Upload or import `notebooks/Federated_CT_Professional_Kaggle.ipynb`.
4. Run the notebook in smoke mode first, then full mode.

The default dataset path is:

```text
/kaggle/input/datasets/mabdullah0037/federated-hospital-dataset
```

## Local installation

Python 3.10 or newer is recommended.

```bash
git clone https://github.com/ZainShah-51/federated-self-supervised-learning.git
cd federated-self-supervised-learning
python -m venv .venv
```

Activate the environment:

```bash
# Linux/macOS
source .venv/bin/activate

# Windows PowerShell
.venv\Scripts\Activate.ps1
```

Install the package:

```bash
python -m pip install --upgrade pip
pip install -e .
```

## Run a smoke test

Update `dataset_root` and `output_dir` in `configs/kaggle_smoke.json`, then run:

```bash
fedsure --config configs/kaggle_smoke.json --stage all
```

Equivalent module command:

```bash
python -m fedct.cli --config configs/kaggle_smoke.json --stage all
```

## Run the full pipeline

```bash
fedsure --config configs/kaggle_full.json --stage all
```

Available stages:

```bash
fedsure --config configs/kaggle_full.json --stage inspect
fedsure --config configs/kaggle_full.json --stage ssl
fedsure --config configs/kaggle_full.json --stage federated
fedsure --config configs/kaggle_full.json --stage evaluate
```

Use `--overwrite` to retrain when checkpoints already exist.

## Test the installation

```bash
python tests/test_core.py
```

## Main outputs

```text
federated_ct_outputs/
├── checkpoints/
│   ├── best_simclr_encoder.pt
│   ├── best_global_model.pt
│   └── latest_global_model.pt
├── reports/
│   ├── dataset_summary.csv
│   ├── split_summary.csv
│   ├── federated_history.csv
│   ├── final_test_metrics.csv
│   ├── global_test_predictions.csv
│   └── bootstrap_95_confidence_intervals.json
└── plots/
    ├── confusion_matrix.png
    ├── roc_curve.png
    ├── calibration_curve.png
    ├── uncertainty_distribution.png
    └── gradcam/
```

## Reported result

The best round-18 global checkpoint achieved:

| Metric | Value |
|---|---:|
| Accuracy | 96.80% |
| Sensitivity | 96.30% |
| Specificity | 97.31% |
| F1-score | 96.81% |
| ROC-AUC | 0.9976 |
| ECE | 0.0303 |

These results apply to the documented 375-image held-out image-level test set. They do not demonstrate patient-level or external-hospital generalization.

## Ablation study

`notebooks/Federated_CT_Complete_Ablation_Study_Kaggle.ipynb` evaluates seven configurations from the Layer-4 FedAvg baseline to the full reliability-aware method. The reported evidence showed that the learned scale gate recovered the performance lost by fixed feature averaging. Later components did not independently improve test accuracy in the documented run.

## Paper and architecture

- Paper PDF: [`paper/FedSURE_Net_Paper.pdf`](paper/FedSURE_Net_Paper.pdf)
- LaTeX source: [`paper/main.tex`](paper/main.tex)
- Editable architecture: [`architecture/FedSURE_Net_Architecture.drawio`](architecture/FedSURE_Net_Architecture.drawio)

## Reproducibility

Read [`docs/REPRODUCIBILITY.md`](docs/REPRODUCIBILITY.md) before reporting a new result. Keep the split, seed, configuration, checkpoint rule, and prediction files with every experiment.

## Citation

GitHub can generate a citation from `CITATION.cff`. A temporary BibTeX entry is:

```bibtex
@software{fedsurenet2026,
  title  = {FedSURE-Net: A Self-Supervised Federated Framework for Trustworthy COVID-19 CT Classification},
  author = {Shah, Syed Zain and Abdullah, Muhammad and Butt, Akasha and Hassan, Shahzaib},
  year   = {2026},
  url    = {https://github.com/ZainShah-51/federated-self-supervised-learning}
}
```

## License

The source code is released under the [MIT License](LICENSE). Dataset files remain subject to the source dataset license and Kaggle terms.

## Limitations

- Simulated clients are derived from one public dataset.
- Patient identifiers are unavailable; evaluation is image-level.
- No external hospital dataset was evaluated.
- No secure aggregation, differential privacy, or encryption is implemented.
- Grad-CAM explanations are not lesion masks and were not reviewed by radiologists.
- The software is intended only for research and education.
