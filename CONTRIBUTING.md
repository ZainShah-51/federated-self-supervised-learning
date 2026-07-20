# Contributing

Contributions that improve reproducibility, documentation, testing, calibration, privacy, or external validation are welcome.

## Development setup

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -e .
python tests/test_core.py
```

## Pull requests

1. Create a focused branch.
2. Add or update tests for code changes.
3. Run the core test before submitting.
4. Explain what changed and why.
5. Do not commit datasets, patient information, model checkpoints, or large generated outputs.

## Research changes

Changes to reported metrics must include the configuration, random seed, checkpoint-selection rule, and generated prediction files. Clearly separate new runs from the results reported in the paper.
