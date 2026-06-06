# Service Analytics: Recommendation Systems, Experimentation & Queuing Theory

This project applies data analytics and operations research methods to three real-world service management problems, spanning e-commerce recommendation systems, marketplace experimentation design, and healthcare operations optimization.

---

## Projects

### 1. Grocery Recommendation System (Bigbasket)
Built two personalized recommendation features for an online grocery retailer using individual customer purchase history:

- **Smart Basket** — predicts items a customer is likely to buy in their next order, using association rule mining (Apriori algorithm) and Personalized PageRank on co-purchase graphs.
- **"Did You Forget?"** — identifies items missing from a customer's current basket at checkout using cosine similarity against historical baskets.

Models are evaluated using Hit Rate and Precision@m on a time-based train/test split.

### 2. A/B & Switchback Experimentation (Uber Express POOL)
Analyzed the causal inference challenges in Uber's launch of Express POOL across 12 U.S. cities. Key focus areas:

- Trade-off between increased rider wait times (cost efficiency) and higher cancellation rates (user experience).
- Whether mid-experiment changes to a synthetic control study invalidate causal conclusions.
- Best practices in switchback experiment design for two-sided marketplaces.

### 3. Queuing Theory — Kidney Transplant Wait-List Pooling (LHSC)
Modeled the impact of merging two independent hospital kidney transplant wait-lists (London and Toronto, Ontario) using queuing theory:

- M/M/1 and M/M/c queue models for patient arrivals and transplant service rates.
- Analysis of how pooling affects average wait times for both populations.
- Sensitivity analysis under varying arrival and donor supply assumptions.

---

## Methods & Tools

- **Python** (Pandas, NumPy, Matplotlib, Scikit-learn)
- **Association Rule Mining** — Apriori algorithm
- **Graph-based Ranking** — Personalized PageRank
- **Similarity Metrics** — Cosine similarity
- **Queuing Theory** — M/M/1 and M/M/c models
- **Experimental Design** — Switchback experiments, synthetic control, A/B testing
