<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MOHAMMED-GHANIM-SIDDIQUI/MOHAMMED-GHANIM-SIDDIQUI/main/assets/provider-dark.svg"><img src="https://raw.githubusercontent.com/MOHAMMED-GHANIM-SIDDIQUI/MOHAMMED-GHANIM-SIDDIQUI/main/assets/provider-light.svg" width="100%" alt="Provider Network. Cost and quality comparison on synthetic data."></picture>

# Provider Network Analytics

A healthcare analytics project that compares doctors, hospitals and accountable care organisations (ACOs) on cost and quality. It uses synthetic data and publishes the results as an interactive dashboard.

**[Open the dashboard](https://mohammed-ghanim-siddiqui.github.io/provider-network-value-based-care-analytics/)**

All the default records are synthetic. They are not real patient, provider or payer data. If you use your own data, do not add patient details or confidential information to a public repository.

## What it covers

- Provider cost and utilisation compared with peers
- Hospital quality, safety and readmission scores
- ACO savings and quality results
- Regional cost, provider density and quality gaps
- A score to help identify providers for review or contracting

## How it works

```mermaid
flowchart LR
    User["Network analyst"] --> CLI["Pipeline CLI"]
    CLI --> Source{"Data source"}
    Source --> Synthetic["Synthetic CMS-style provider data"]
    Source --> Custom["Custom provider utilization CSV"]
    Synthetic --> Tables["Provider, facility, ACO, geography, quality facts"]
    Custom --> Tables
    Tables --> Warehouse["SQLite warehouse and CSV exports"]
    Tables --> Marts["Provider, hospital, ACO, market, contracting marts"]
    Tables --> Scores["Outlier and network value scores"]
    Marts --> Quality["Data-quality checks"]
    Scores --> Quality
    Marts --> Dashboard["Interactive dashboard"]
    Scores --> Dashboard
    Dashboard --> Pages["GitHub Pages"]
```

## Setup

```bash
git clone https://github.com/MOHAMMED-GHANIM-SIDDIQUI/provider-network-value-based-care-analytics.git
cd provider-network-value-based-care-analytics
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python scripts/run_provider_network_pipeline.py
python scripts/serve_dashboard.py
```

To change the size of the sample data, use the `--providers`, `--facilities`, `--acos` and `--seed` options. To load your own file, use `--custom-provider-utilization` with the format in `data/raw/custom_provider_utilization_template.csv`.

Run the tests with `python -m pytest`. The dashboard is published to GitHub Pages with GitHub Actions.

## Project structure

```text
provider-network-value-based-care-analytics/
|
|-- README.md
|-- requirements.txt
|-- pyproject.toml
|
|-- src/
|   |-- provider_network_analytics/
|       |-- config.py
|       |-- custom_data.py
|       |-- data_generation.py
|       |-- documentation.py
|       |-- marts.py
|       |-- scoring.py
|       |-- pipeline.py
|       |-- quality.py
|       |-- reporting.py
|       |-- warehouse.py
|
|-- scripts/
|   |-- run_provider_network_pipeline.py
|   |-- serve_dashboard.py
|   |-- build_static_site.py
|
|-- tests/
|   |-- test_pipeline.py
|
|-- docs/
|   |-- architecture.md
|   |-- custom_data_guide.md
|   |-- dashboard_spec.md
|   |-- data_dictionary.md
|   |-- data_sources.md
|   |-- kpi_dictionary.md
|   |-- model_cards.md
|
|-- data/
|   |-- raw/
|       |-- custom_provider_utilization_template.csv
```

## Tools

Python, pandas, scikit-learn, SQLite, Plotly, pytest, GitHub Actions
