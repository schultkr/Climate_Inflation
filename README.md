# Weather Shocks, Agricultural Production, and Inflation Transmission

This repository contains the data processing scripts, empirical analysis, and figure generation code for the paper:

> **Weather Shocks, Agricultural Production, and Inflation Transmission**

The project studies how high-frequency weather fluctuations and extreme temperature exposure affect agricultural production and how these supply-side shocks propagate to producer price inflation.

---

## Repository Structure

```text
.
├── data/
│   ├── raw/                # Raw input data (weather, production, prices)
│   ├── processed/          # Cleaned and merged datasets
│   └── external/           # Climate disaster and auxiliary datasets
│
├── code/
│   ├── weather/            # Temperature construction and degree-day measures
│   ├── regressions/        # Daily and aggregated regression models
│   ├── inflation/          # Price transmission analysis
│   └── validation/         # Robustness and validation exercises
│
├── figures/                # All figures used in the paper
│
├── tables/                 # Regression tables and summary statistics
│
├── paper/
│   ├── main.tex            # Main LaTeX manuscript
│   └── appendix.tex        # Appendix and supplementary material
│
├── slides/                 # Presentation materials
│
├── README.md
└── LICENSE
# Climate_Inflation
