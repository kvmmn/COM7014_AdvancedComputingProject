# Public Status

Last updated: 2026-12-06

## Phase

Working topic selected and M1 planning complete. The project follows three phases: M1 topic field, dataset design, SMART objectives and proposal; M2 models, routing, calibration and implementation; M3 writing the project and thesis. Proposal approval, ethics approval, data collection, and artefact development have not started.

## Topic

**When to Trust a Time-Series Foundation Model: A Per-Series Reliability Framework for Routing Between Foundation Models and Classical Forecasting Models**

The title is provisional until M1 closes. The specification is in [`TOPIC.md`](../../TOPIC.md).

## Completed

- Public repository boundary defined.
- Public and private project-control layers created.
- COM7014 lesson pack inventoried locally.
- Topic discovery completed locally.
- Working topic selected on 2026-09-28.
- Phase model and problem-first proposal direction established.
- Module handbook received; deliverables, report structure, marking scheme, and submission format confirmed.
- Dataset discovery started on 2026-10-07. The evaluation corpus is selected scientifically across fields.
- Related-work review on 2026-10-08. The topic statement was revised so the contribution is stated honestly against existing routing systems.
- Dataset Discovery V2 completed on 2026-10-08: 42 logged searches across seven routes and 15 article-to-dataset extraction records. Google Scholar and publisher/index searches identified Zhang et al., CARFS and FAME as direct cross-family routing precedents.
- The corpus rationale was revised into three roles: broad comparability (GIFT-Eval), sparse-demand comparison (M5, Favorita, Car Parts and possibly NN5), and held-out-field validation (Ausgrid, subject to access, licence and overlap checks).
- A detailed public technical report and a canonical HTML project hub were published. No datasets were downloaded and no models were run.
- Model pool audited and updated on 2026-10-16: added `Timestral` (Mistral AI, 5M–209M, CPU-native, Modified MIT), `TiRex-2-Zeroshot` (xLSTM) and `FlowState-r1.1` (SSM, Apache-2.0) alongside `Chronos-2` and `TimesFM-2.5` for architectural diversity across the zero-shot Pareto front; added `MSTL` and `ADIDA` to the classical fallback; moved `MOIRAI` to reserve after verifying `Moirai-2.0` overlap flags on GIFT-Eval/fev-bench.
- Rebuilt problem-first proposal, Data Management Plan, Hybrid CRISP-DM + Agile development methodology, six SMART objectives (`O1` to `O6`), and 12-week baseline schedule (with pre-specified 6-week Minimum Viable Corpus contingency) completed and synchronised with `index.html` and `TOPIC.md` on 2026-12-06.

## Awaiting before implementation can start

- Confirmed personal submission window
- Word-count and AI-declaration policy review before M3 drafting
- Required proposal and ethics approval

## Next phase

M1 close and M2 start upon proposal and ethics approval: execute Gate G1 to G5 upstream licence and model-by-dataset overlap checks, run the bounded Apple M3 (16 GB) smoke test, and freeze the final experimental corpus and checkpoints.
