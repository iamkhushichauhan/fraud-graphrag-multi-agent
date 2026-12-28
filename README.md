# GraphRAG + Multi-Agent Financial Fraud & Risk Investigator

Prototype fraud-investigation pipeline built on the **IEEE-CIS Fraud Detection** dataset using a temporal train/evaluation split, a **NetworkX** entity graph (56,605 nodes, 146,976 edges), a **DuckDB** historical store (50,000 rows), policy retrieval (`data/fraud_policy.md`), and a 3-stage investigator / policy / decision workflow with Pydantic schema validation.

## Architecture
1. **Temporal Split & Data Prep:** Chronological 85/15 split so historical graph/SQL lookups never leak future labels; held-out evaluation cases stored separately from labels.
2. **Entity Graph & SQL Tools:** 1-hop entity risk stats and 2-hop shared-card traversal (`card1`, `P_emaildomain`, `DeviceInfo`, `addr1`) paired with read-only DuckDB queries.
3. **Policy Retrieval & Decisioning:** Retrieves relevant rules from `data/fraud_policy.md` and outputs `APPROVE`, `HOLD`, or `BLOCK` with citations and a risk memo.

## Held-Out Evaluation Results
| System | Precision | Recall | F1 | Avg Latency (ms) |
|---|---:|---:|---:|---:|
| Amount-Only Baseline (>=500) | 0.667 | 0.08 | 0.143 | 0.0 |
| GraphRAG + Multi-Agent (BLOCK=1) | 0.711 | 0.27 | 0.391 | 115.24 |

## Error Analysis Takeaway
- Tracked false negatives (fraud routed to `APPROVE`/`HOLD`) and false positives (legitimate transactions marked `BLOCK`) to guide threshold tuning and selective LLM routing on `HOLD` cases.
