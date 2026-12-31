# Shared initialization in exercise recommendation

Reproducibility materials for **When Independent Training Data Are Not Enough: Shared Initialization in Simulation-Based Evaluation of Exercise Recommendation**.

**[Download the main package · v1.0.0 (ZIP, 57.1 MiB)](https://github.com/J1aBowen/kt-shared-initialization/releases/download/v1.0.0/kt-shared-initialization.zip)**

**[Download the CPU ranking supplement · v1.1.0 (ZIP, 0.99 MiB)](https://github.com/J1aBowen/kt-shared-initialization/releases/download/v1.1.0/kt-appendix-c-cpu.zip)**

Use the main package for Tables III–VII and Figures 1–2. **Use the CPU supplement for Figure 3 and Tables X–XI.** The main package preserves the earlier GPU version of Figure 3. GitHub’s automatic source archives contain only the landing page. Both research packages are available under [Releases](https://github.com/J1aBowen/kt-shared-initialization/releases).

## Reproduce Tables III–VII and Figures 1–2

Extract the main ZIP, open the extracted folder, and run the following commands with Python 3.12 on macOS or Linux.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-tables.txt
python tables/make_tables.py
python figures/make_figures.py
```

The scripts use 300,000 simulated trajectories with renumbered student identifiers and the accompanying summaries. The table script checks 232 values at the precision reported in the manuscript. The results appear in `tables/output/` and `figures/output/`. The package README explains the experimental conditions, original data sources, and audit records.

## Reproduce Figure 3 and Tables X–XI

Extract the CPU supplement. From the extracted folder, run the following commands with Python 3.12.

```bash
python -m pip install -r requirements-tables.txt
python AppendixC_CPU/metrics.py
```

The script writes the CPU figure and three CSV files to `output/`. The supplement includes aggregate statistics and instructions for checking the rankings without student records or trained models.

## Integrity and licensing

SHA-256 of the main ZIP

```text
e1e06f4812902fa29ed865127862ae2b5abd6faeb0e52c820718ad2dadd1ad7d
```

SHA-256 of the CPU supplement

```text
306205dde48bcd75f3dabdce84c0519dc0398ccdafd32553f62b6ca97a65d26f
```

The authors have not specified an open-source license for their original code. The package includes the MIT license and attribution for the adapted PyEdMine components.

