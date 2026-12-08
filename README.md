# Generative AI — project template

For **LLM · RAG · agents · fine-tuning** projects.

## Start a new project
1. Copy this repository (on GitHub: **Use this template**).
2. Do the three planning steps in [`docs/discovery/`](docs/discovery/) before writing code.
3. Fill in [`CLAUDE.md`](CLAUDE.md) and [`configs/`](configs/).
4. Install: `pip install -e ".[dev]"`, then run `pytest`.
5. Work through the 8 phases below.

## Read first
| Document | What it gives you |
|---|---|
| [docs/discovery/framework.html](docs/discovery/framework.html) | The 3 steps before building: problem, data check, data gaps |
| [docs/discovery/Data Assessment Template.xlsx](docs/discovery/Data%20Assessment%20Template.xlsx) | Scores every data source and sets its status |
| [docs/workflow.html](docs/workflow.html) | The full 8-phase workflow as one interactive page |

GitHub shows HTML files as source code. Download or clone, then open them in a browser. The same workflow is readable on GitHub in the phase files:

## The 8 phases
| Phase | Guide |
|---|---|
| 01 | [Use Case Definition & Scoping](docs/phases/01-use-case.md) |
| 02 | [Technical Requirements & Architecture](docs/phases/02-architecture.md) |
| 03 | [Data Preparation, EDA & Validation](docs/phases/03-data.md) |
| 04 | [Build, Modelling & Experimentation](docs/phases/04-build.md) |
| 05 | [Testing, Bias Audit & Sign-off](docs/phases/05-testing.md) |
| 06 | [Final Evaluation & Production Gate](docs/phases/06-evaluation.md) |
| 07 | [Deployment & Rollout](docs/phases/07-deployment.md) |
| 08 | [Monitoring, Drift Detection & Retraining](docs/phases/08-monitoring.md) |

## Code map
Every file under `src/` is a stub that says what to build.

| File | Phase | Purpose |
|---|---|---|
| `src/data/chunking.py` | 03 | Compare at least three chunking strategies. |
| `src/data/index.py` | 03 | Embed chunks and load the vector store (plus BM25). |
| `src/data/ingest.py` | 03 | Parse PDF/HTML/DOCX and attach metadata. |
| `src/evals/eval.py` | 03 | Evaluation harness. Build it BEFORE modelling and use it for every experiment. |
| `src/evals/retrieval_eval.py` | 03 | Recall@K and MRR before touching generation. |
| `src/evals/prompt_experiments.py` | 04 | Prompt ladder and model comparison. |
| `src/models/pipeline.py` | 04 | Retrieve, prompt, call the LLM, validate output. |
| `src/evals/safety_scan.py` | 05 | PII, toxicity and schema checks. |
| `src/evals/final_eval.py` | 06 | One-time evaluation on the locked test set, then the production gate. |
| `src/api/main.py` | 07 | Service with /predict, /health and /metrics endpoints. |
| `src/monitoring/alerts.py` | 08 | Send alerts when thresholds in configs/monitoring.yaml are crossed. |
| `src/monitoring/health_report.py` | 08 | Monthly health report for stakeholders. |
| `src/monitoring/online_eval.py` | 08 | LLM-judge on a daily sample of production traffic. |

## Folders
| Folder | Contents |
|---|---|
| `data/raw/` | Original data, never edited. Not committed to git. |
| `data/processed/` | Model-ready data and the train/val/test splits. Not committed. |
| `data/evals/` | Golden examples / locked scenarios used for evaluation. |
| `docs/decisions/` | Architecture Decision Records: ADR-001-<topic>.md. Copy ADR-000-template.md. |
| `notebooks/` | Exploration only. Production code goes in src/. |
| `scripts/` | One-off and operational scripts. |
| `tests/unit/` | Fast tests for individual functions. |
| `infra/k8s/` | Deployment manifests (Phase 7). |
| `infra/grafana/` | Dashboard definitions (Phase 8). |
| `configs/` | Settings, pass/fail thresholds, alert limits |
