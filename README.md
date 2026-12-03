# Zortex Research — Public Measurement Artifacts

This repository publishes the raw measurement outputs, per-query outcomes, timing samples, and aggregate counts cited by Zortex research articles on [zortex.me/journal](https://zortex.me/journal).

These artifacts contain only experimental data and measurement records so that published tables and charts can be independently inspected and recomputed. No product source code, deployment configurations, or user data are included.

## Contents

| Directory | Files | Study & Scope |
| --- | --- | --- |
| [`app-continuity/`](./app-continuity/) | `raw.json` | Synthetic cross-app project matching (`exact_match` vs. `graph_match`, abstentions, and false joins). |
| [`context-budget/`](./context-budget/) | `raw.json` | Synthetic retrieval coverage across context budgets (per-query rankings and gold-record counts). |
| [`linked-retrieval/`](./linked-retrieval/) | `raw.json` | Synthetic alias-resolved retrieval (canonical names vs. aliases, gold document in top 3). |
| [`local-indexing/`](./local-indexing/) | `raw.json` | Pure-Python local indexing scaling (all 7 timing samples per corpus size, workload counters, and platform info). |
| [`prompt-permissions/`](./prompt-permissions/) | `raw.json` | Synthetic outbound prompt permission filtering (per-request record selections, unauthorized canary checks, and allowed evidence retention). |
| [`sec-adversarial/`](./sec-adversarial/) | `results.json`, `results.csv` | 8x8 digit-classifier (`scikit-learn load_digits`) FGSM/PGD and PGD-trained accuracy counts (`seed=1709`, `test_n=450`). |
| [`sec-binary/`](./sec-binary/) | `results.json` | Partial binary neural network on `scikit-learn load_digits` (`seed=2609`, accuracy, state-tensor payload sizes, and CPU forward timings). |

## Important Boundaries

- All synthetic experiments (`app-continuity`, `context-budget`, `linked-retrieval`, `local-indexing`, `prompt-permissions`) are controlled, seeded toy evaluations generated locally with zero personal data, network access, or live product connectors.
- Security evaluations (`sec-adversarial`, `sec-binary`) use the public `scikit-learn` `load_digits` benchmark dataset.
- Every number plotted or tabulated in the corresponding articles on `zortex.me` can be recomputed directly from the JSON and CSV records in this repository.
