# Shared initialization in exercise recommendation

Reproducibility materials for **When Independent Training Data Are Not Enough: Shared Initialization in Simulation-Based Evaluation of Exercise Recommendation**.

**[Download the full reproducibility package (ZIP, 57.1 MiB)](https://github.com/J1aBowen/kt-shared-initialization/releases/download/v1.0.0/kt-shared-initialization.zip)**

The complete materials are attached to [release v1.0.0](https://github.com/J1aBowen/kt-shared-initialization/releases/tag/v1.0.0) as `kt-shared-initialization.zip`. GitHub’s automatic source archives contain only this landing page.

## Reproduce Tables III–VII and Figures 1–3

Extract the ZIP, open the extracted folder, and run the following commands with Python 3.12 on macOS or Linux.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-tables.txt
python tables/make_tables.py
python figures/make_figures.py
```

The scripts use 300,000 simulated trajectories with renumbered student identifiers and the accompanying summaries. The table script checks 232 values at the precision reported in the manuscript. The results appear in `tables/output/` and `figures/output/`. The package README explains the experimental conditions, original data sources, and audit records.

## Integrity and licensing

SHA-256 of the full ZIP

```text
e1e06f4812902fa29ed865127862ae2b5abd6faeb0e52c820718ad2dadd1ad7d
```

The authors have not specified an open-source license for their original code. The package includes the MIT license and attribution for the adapted PyEdMine components.
