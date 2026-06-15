# Clinical Study Device Telemetry Analysis

## Overview
This project analyses operational and diagnostic data from a 30-day clinical device deployment. It builds a Bronze/Silver analytics workflow and produces two stakeholder-facing outputs: a Study Health Report and a Fault Investigation Report.

## Features
- Raw-to-Bronze-to-Silver data preparation workflow
- Hardware telemetry and software test-event analysis
- Device reliability and error concentration analysis
- Firmware adoption and stability investigation
- Practice-level diagnostic outcome monitoring
- Operational recommendations for clinical, support, and engineering stakeholders
- PDF reports included

## Project structure
```text
notebooks/       EDA, data preparation, and analysis notebooks
data/raw/        Original input CSVs
data/bronze/     Bronze layer CSVs
data/silver/     Cleaned Silver layer CSVs
reports/         Final stakeholder PDF reports
requirements.txt
```

## Installation
```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Usage
Run the notebooks in order:
```bash
jupyter notebook notebooks/eda_bronze_silver_pipeline.ipynb
jupyter notebook notebooks/study_health_and_fault_analysis.ipynb
```

## Technologies used
Python, pandas, NumPy, Plotly, ReportLab, Kaleido, data validation, operational analytics.

## Suggested portfolio improvement
Add two images to the README: one Study Health dashboard-style visual and one fault-investigation chart. This will make the project much easier to understand from GitHub without opening PDFs.
