# Public Status

Last updated: 2026-10-16

## Phase

Working topic selected. A supervisor has been allocated and the first meeting was held on 2026-10-05. The project now follows the supervisor's staging: M1 topic field and quality leading to the proposal, M2 models and evaluations plus implementation, M3 writing the project and thesis. Proposal approval, ethics approval, data collection, and artefact development have not started.

## Topic

**When to Trust a Time-Series Foundation Model: A Per-Series Reliability Framework for Routing Between Foundation Models and Classical Forecasting Models**

The title is provisional until M1 closes. The specification is in [`TOPIC.md`](../../TOPIC.md).

## Completed

- Public repository boundary defined.
- Public and private project-control layers created.
- COM7014 lesson pack inventoried locally.
- Topic discovery completed locally.
- Working topic selected on 2026-09-28.
- First supervisor meeting held on 2026-10-05. The project phase model and the problem-first proposal direction were set.
- Module handbook received on 2026-10-07. Deliverables, report structure, marking scheme, and submission format are now confirmed.
- Dataset discovery started on 2026-10-07. The evaluation corpus is being selected scientifically across fields.
- Related-work review on 2026-10-08. The topic statement was revised so the contribution is stated honestly against existing routing systems.
- Dataset Discovery V2 completed on 2026-10-08: 42 logged searches across seven routes and 15 article-to-dataset extraction records. Google Scholar and publisher/index searches identified Zhang et al., CARFS and FAME as direct cross-family routing precedents.
- The corpus rationale was revised into three roles: broad comparability (GIFT-Eval), sparse-demand comparison (M5, Favorita, Car Parts and possibly NN5), and held-out-field validation (Ausgrid, subject to access, licence and overlap checks).
- A detailed public technical report and a readable supervisor-facing HTML summary were added. No datasets were downloaded and no models were run.
- Model pool audited and updated on 2026-10-16: added `Timestral` (Mistral AI, 5M–209M, CPU-native, Modified MIT), `TiRex-2-Zeroshot` (xLSTM) and `FlowState-r1.1` (SSM, Apache-2.0) alongside `Chronos-2` and `TimesFM-2.5` for architectural diversity across the zero-shot Pareto front; added `MSTL` and `ADIDA` to the classical fallback; moved `MOIRAI` to reserve after verifying `Moirai-2.0` overlap flags on GIFT-Eval/fev-bench.

## Awaiting before implementation can start

- Confirmed deadline and submission window
- Word-count policy detail
- Current AI-use policy or declaration requirement
- Topic confirmation with the supervisor
- Required proposal and ethics approval

## Next phase

M1. Verify licences, stable access routes and model-training overlap for the shortlisted datasets; obtain supervisor confirmation of the contribution and three-role corpus; then rebuild the proposal problem-first. No data collection or artefact development will begin before the required ethics approval.
