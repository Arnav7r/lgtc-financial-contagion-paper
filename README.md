# lgtc-financial-contagion-paper
# Modelling Time-Varying Financial Contagion and Volatility Spillovers: A Liquid Graph Time-Constant Framework

**Authors:** Srisa P. Kaipa\* (Corresponding), Arnav Rai, L. Rajesh Chinta, Rahul Mandava, K. Dhana Sree Devi  
**Affiliation:** Department of AI&DS, GITAM School of Computer Science and Engineering, GITAM (Deemed to be University), Hyderabad, India  
**Contact:** `skaipa2@gitam.in` | `arai3@gitam.in`

> **Manuscript / Status:** LNCS draft (`LGTC_Contagion_LNCS1_2.docx`). Check publisher/venue preprint rules before making the repository public.

## Overview

We propose a **Liquid Graph Time-Constant (LGTC)** framework with a closed-form graph update (**CfGC**) for multi-horizon realized volatility forecasting and regime-dependent contagion measurement on dynamic signed asset networks. Each node's time constant $\tau$ adapts to its state and graph neighbours without numerical ODE solvers, and a stability penalty regulates decay under signed edges.

## Key Findings (NIFTY 50, 42 Stocks)

- **Data & Split:** Daily adjusted closes (1 Jan 2011 – 28 Nov 2025; fixed Yahoo Finance snapshot). Chronological purged split: train (20 Mar 2012 – 5 May 2020), validation (8 Jun 2020 – 6 Jan 2023), test (9 Feb 2023 – 27 Oct 2025), with 22-day gaps. Held-out **India VIX** is used only for post-hoc evaluation.
- **Forecasting (QLIKE, 3-seed average):** Beats classical baselines at every horizon—**5.8%** lower QLIKE than log-HAR at 5 days (`0.4949` vs `0.5251`) and **8.9%** at 22 days (`0.2315` vs `0.2540`). A larger **GCN-GRU** baseline remains stronger across horizons (`0.4825` at 5 days, `0.2206` at 22 days).
- **Adaptive Memory ($\tau$):** Mean $\tau$ rises from **0.70** (calm) to **0.75** sessions (stress), with Spearman correlation **0.27** against India VIX (decay rate $\lambda$ Spearman **-0.52**).
- **Shock Propagation & Validation:** A 2$\sigma$ shock to one stock's `|r|` and `ln(r^2 + 0.01)` raises other stocks' 5-day log variance forecast by **1.67x** on stress days vs calm days (95% CI: `1.33–2.10`). Aligns with Diebold–Yilmaz connectedness (`35.0% -> 77.3%`), while Forbes–Rigobon adjustments indicate most stress co-movement is interdependence (`99% -> 10%` significant pairs).
- **Generalisation:** Stress-regime effect holds across wider Indian samples and the US AI supply chain (`1.75`), but not in Dow 30 (`1.09`), SSE 50 (`0.88`), or global indices (`0.95`).

## Repository Structure

```text
.
├── LGTC_Contagion_LNCS1_2.docx   # LNCS manuscript draft
├── src/                           # Data prep, graph builder, LGTC-CfGC, baselines, shock tests
├── configs/                       # Experiment grids, seeds, split definitions
├── results/                       # Tables, Diebold-Mariano / MCS outputs, figures
└── README.md
