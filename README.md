# The 2026 Strait of Hormuz Crisis — Analysis Scripts

Risk-channel amplification and energy geopolitical fragmentation.

This repository holds the analysis scripts behind the paper *"The 2026 Strait of Hormuz Crisis: Risk-Channel Amplification and Energy Geopolitical Fragmentation."* The code reproduces every empirical result and figure in the paper from publicly available market, geopolitical-risk, and food-price data. It is organised as a sequence of self-contained cells (originally developed in Google Colab) that can be run top to bottom.

The central argument the code supports is that the 2026 crisis was driven less by physical supply loss than by **uncertainty amplification**: during the acute phase, market volatility rose roughly two to three times as fast as the mean price response, the market reacted to supply-threat events but not to a record coordinated reserve release, gas markets fragmented regionally, and food prices rose for several consecutive months.

---

## What the scripts do

The pipeline runs in three empirical pillars, plus supporting diagnostics:

1. **Risk-channel amplification** — builds a normalised amplification factor (growth of volatility vs. growth of price relative to a pre-crisis baseline), an event study on Brent returns, and GARCH(1,1)/EGARCH(1,1) conditional-volatility models.
2. **Structural break** — binary segmentation (least-squares cost) and Chow tests on the Brent volatility series to date the regime shift.
3. **Cross-market connectedness** — a Diebold–Yilmaz total-connectedness measure across the oil/gas/GPR system, both static (full-sample vs. crisis) and on a rolling 60-day window, plus VAR impulse-response functions to a GPR shock.

Supporting analysis: gas-market fragmentation (normalised JKM/TTF/Henry Hub index and the JKM–Henry Hub spread), the FAO Food Price Index response, summary statistics, and ADF unit-root tests.

---

## Repository layout

```
.
├── notebook/                 # analysis cells (Colab / Jupyter)
├── scripts/                  # standalone .py versions of the analysis steps
├── figures/                  # generated figures (output)
├── tables/                   # generated tables / summary CSVs (output)
└── README.md
```

> Adjust the paths above to match your actual folder names. If everything currently lives in a single notebook, point readers to that file here.

---

## Analysis cells → outputs

| Step | Analysis | Produces |
|------|----------|----------|
| Conceptual framework | Diagram of the channel split + cross-system propagation | `fig_framework.png` (Fig. 1) |
| Amplification + GARCH | Rolling vol, GARCH(1,1), EGARCH(1,1) on Brent; amplification factor + bootstrap CI | `fig_garch.png` (Fig. 2) |
| Geopolitical risk | Daily GPR index with event markers | `fig_gpr.png` (Fig. 3) |
| Connectedness | Rolling 60-day Diebold–Yilmaz total connectedness | `fig_rolling_dy.png` (Fig. 4) |
| Impulse responses | VAR IRFs of energy benchmarks to a GPR shock | `fig_irf.png` (Fig. 5) |
| Gas fragmentation | Normalised JKM/TTF/Henry Hub index + JKM–Henry Hub spread | `fig_gas_fragmentation.png` (Fig. 6) |
| Food transmission | FAO Food Price Index, Jan 2024 – May 2026 | `fig_fao_ffpi.png` (Fig. 7) |
| Summary stats | Pre-crisis vs. acute means and percentage changes | `table_summary_statistics.csv` |
| Structural break | Binary segmentation break dates + Chow tests | console / table output |
| Stationarity | ADF unit-root tests (levels and returns) | console output |

---

## Data sources

All series are drawn from public sources. The sample ends 31 May 2026; the partial reopening of the Strait in June 2026 is discussed in the paper only as out-of-sample context.

| Variable | Source | Series |
|----------|--------|--------|
| Brent crude spot | FRED / EIA | `DCOILBRENTEU` |
| Implied oil volatility | FRED (CBOE) | `OVXCLS` |
| Gas: JKM / TTF / Henry Hub | UNCTAD bulk energy | spot benchmarks |
| Geopolitical risk | Caldara & Iacoviello | Daily GPR index |
| Food prices | FAO | FAO Food Price Index (FFPI) |

Macro-financial and development figures referenced in the discussion (growth, inflation, debt-service exposure) are drawn from contemporaneous UNCTAD and IMF assessments and are **not** estimated by this code.

---

## Requirements

The scripts are written in Python 3 and use the standard scientific stack:

```bash
pip install numpy pandas matplotlib statsmodels scipy ruptures arch
```

- `statsmodels` — VAR, IRFs, ADF tests
- `arch` — GARCH / EGARCH models
- `ruptures` — binary segmentation for the structural break
- `matplotlib` — figures

---

## How to run

1. Clone the repository and install the requirements above.
2. Open the notebook (or run the scripts) from the top.
3. Run the cells in order. Each figure/table is written to the output folders listed above.

The cells are designed to run sequentially: earlier cells load and clean the data and define the pre-crisis baseline window (1–27 February 2026), which later cells reuse.

---

## Reproducibility notes

- The amplification factor is reported as a **range** (≈ 2–3, robustly above 1) across several volatility estimators, with a 95% block-bootstrap interval; it is an interpretable indicator, not a structural decomposition.
- Structural-break, connectedness, and VAR estimates are computed on a short post-escalation window, so magnitudes shift with specification choices (lag length, window length, horizon). The volatility shift is described as a **persistent regime change**, not a permanent one — the sample cannot establish permanence.
- The VAR impulse responses are read as **directional** evidence consistent with risk transmission; the event-study asymmetry carries the primary identifying weight.

---

## Contact

For questions about the analysis or to request the tabulated key-series dataset used for the figures, please open an issue or contact the corresponding author.
