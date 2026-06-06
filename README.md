# RSM8445 Service Analytics for Management Analysis — Assignment 2 (Group 6)

**Course:** RSM8445 · University of Toronto, Rotman School of Management  
**Term:** February – April 2026

---

## Overview

This repository contains Group 6's analysis for Assignment 2, covering three business cases that apply service analytics, recommendation systems, and queuing theory to real-world management decisions.

---

## Cases Covered

### 1. Customer Analytics at Bigbasket — Product Recommendations
An analysis of how India's largest online grocery retailer can leverage customer purchase history to power two key features:

- **Smart Basket** — pre-fills a personalized grocery basket for each customer using association rules (Apriori algorithm), with Personalized PageRank as an alternative approach.
- **"Did You Forget?"** — a checkout prompt that recommends missing items based on the current basket and individual purchase history, implemented using cosine similarity.

Key modeling decisions include member-specific (vs. cross-customer) recommendation logic, handling of data sparsity and cold-start problems, and evaluation via Hit Rate and Precision@m with train/test splits.

### 2. Innovation at Uber — The Launch of Express POOL
An examination of Uber's A/B and switchback experimentation methodology in the context of the Express POOL product rollout. Analysis focuses on:

- The trade-off between longer rider wait times (lower cost per ride) and higher cancellation rates.
- Whether Uber should break the 5-week moratorium on the 12-city synthetic control experiment to increase wait times mid-study.
- Principles of clean causal inference in marketplace experimentation.

### 3. LHSC Multi-Organ Transplant Program — Pooling Ontario's Kidney Transplant Wait-Lists
A queuing theory analysis of whether merging London and Toronto's separate kidney transplant wait-lists would reduce average wait times across Ontario. Covers:

- M/M/1 and M/M/c queue modeling for patient arrivals and transplant service rates.
- Impact of wait-list pooling on both London and Toronto patients.
- Sensitivity analysis under varying arrival rates and donor supply scenarios.

---

## Repository Contents

| File | Description |
|---|---|
| `Service_A2_G6.html` | Full assignment notebook (exported from Jupyter), including code, visualizations, and written analysis |

---

## Methods & Tools

- **Python** (Pandas, NumPy, Matplotlib, Scikit-learn)
- **Association Rule Mining** — Apriori algorithm
- **Graph-based Recommendation** — Personalized PageRank
- **Similarity-based Recommendation** — Cosine similarity
- **Queuing Theory** — M/M/1 and M/M/c models
- **Experimental Design** — A/B testing, switchback experiments, synthetic control

---

## Authors

Group 6 · Rotman Master of Management Analytics (MMA), 2026
