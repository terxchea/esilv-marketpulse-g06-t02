# MarketPulse - Team g06-t02

MarketPulse compares one stock with its market benchmark over the same period.

- **Instrument:** AAPL - Apple Inc.
- **Benchmark:** SP500 - S&P 500
- **Period:** 1 month, daily data
- **Results:** period return, relative performance (in percentage points) and a base-100 chart

## Data provider

The final version uses **Bloomberg stage - APPROVED_SAMPLE**.

The data come from `data/sample/bloomberg_reference_sample.json`, a sample approved by the instructor. This is **not** a live Bloomberg connection: live connectivity was not demonstrated.

A Yahoo Finance provider (`src/providers/yahoo_provider.py`, via `yfinance`) also exists from TD08.

## Install

```bash
python -m pip install -r requirements.txt
```

## Run

Run every command from the repository root.

Terminal output:

```bash
python src/main.py
```

Dashboard:

```bash
python src/dashboard.py
```

Then open http://127.0.0.1:8050. In GitHub Codespaces, open the **Ports** tab and open port 8050. Stop the server with `Ctrl+C`.

## Expected results (APPROVED_SAMPLE)

| Value | Result |
|---|---|
| AAPL return | +6.48% |
| SP500 return | +2.15% |
| Relative performance | +4.33 pts |

## Project structure

```text
src/
├── main.py               # build_market_snapshot() + terminal output
├── dashboard.py          # Dash dashboard, reads the snapshot only
├── analytics.py          # alignment, return, base 100, relative performance
└── providers/
    ├── bloomberg_provider.py
    └── yahoo_provider.py
data/sample/              # sample data
docs/                     # lab instructions and Bloomberg field mapping
evidence/                 # checkpoint evidence, one folder per student
```

Data flow: provider → canonical rows → `analytics.py` → `build_market_snapshot()` → terminal and dashboard.

## Environment constraints

- Python 3 and the packages in `requirements.txt`.
- The Yahoo provider needs internet access.
- Live Bloomberg needs the ESILV Bloomberg room; this project runs in APPROVED_SAMPLE mode.

## Team

| Member | GitHub |
|---|---|
| Timothé Compagnion | timothe28 |
| Teri Chea | terxchea |
| Yann Creteur | yann160905 |
| Alexandra Ndolo Difom | Alexandra-NdoloDifom |

## Evidence

Checkpoint evidence is in `evidence/`, one folder per student.