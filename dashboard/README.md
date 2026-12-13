# Local Briefing Dashboard

The notebook's final section generates `Fairmont_LD_Dashboard.html` at the repository root. It runs offline and offers school context, learning progress, overlapping needs, attendance and adjusted models. Use the school, year, grade and subject controls for descriptive views. The model view reads fixed three-year estimates from the saved aggregate model tables.

The self-contained HTML dashboard built from the synthetic Fairmont dataset (with factorized numeric student keys) is published live via GitHub Pages at [https://ksitcode00.github.io/elementary-school-progress-analysis/](https://ksitcode00.github.io/elementary-school-progress-analysis/) (`docs/index.html`). To regenerate it locally from the notebook, use the input files described in [Data Availability](../data/README.md). This repository includes the published HTML, generator, HTML template, chart and filtering code, and tests that use fixtures or saved aggregate estimates.
