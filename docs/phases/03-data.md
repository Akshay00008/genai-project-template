<!-- Generated from docs/workflow.html. Tick the deliverables in your PR when this phase closes. -->
# Phase 03 — Data Preparation, EDA & Validation

*Phase 03 · Data — domain divergence begins here*

Build the foundation your model stands on. Bad data cannot be fixed by a better algorithm. Critical: build the eval harness in THIS phase — not Phase 6.

## Steps

> Critical rule: Build your evaluation harness and golden eval set in this phase — before any modelling. Teams that build eval in Phase 6 produce biased results because they've already seen the data. Evals built here are clean, independent, and trustworthy.

**Universal data steps**

1. **Build and stress-test the ingestion pipeline on full data** — End-to-end: source → raw storage → processed → model-ready. Test on a sample first, then on the full dataset. Measure: total load time, error rate, data completeness, row counts per source. Set up automated daily/weekly pipeline runs before Phase 4 begins.
   - *Why:* A pipeline that "works on my laptop" failing on full data is discovered in Phase 7. Run the full pipeline in Phase 3 — fail fast while changes are cheap.

2. **Define and implement the split strategy — then lock the test set** — Separate train / validation / test sets. The test set is locked immediately after creation — never touched until final Phase 6 evaluation. Prevent leakage: time-series data must split on time (never random). Stratify on the target variable for classification tasks. Document: split ratios, date boundaries, stratification logic.
   - *Why:* Data leakage produces metrics that look great in development and collapse in production. The split strategy is the first line of defense against this.

3. **Write the data validation suite** — Using Pandera, Great Expectations, or custom assertions: validate schema, types, null rates, value ranges, referential integrity. Run validation automatically in the ingestion pipeline. Fail loudly with actionable error messages on violations. Log all violations to a data quality dashboard.
   - *Why:* Silent data quality issues are the hardest production bugs to diagnose. Explicit validation converts them into loud, actionable errors caught at the ingestion boundary.

4. **Build the evaluation harness — the most critical step in this phase** — Create src/evals/eval.py that scores every model/prompt against the locked test set. For ML/CV: load test set → run model → compute all metrics → generate HTML report. For Gen AI: load golden Q&A pairs → run full pipeline → compute RAGAS + LLM-judge + BERTScore → output report. Run it now with a naive baseline — confirm it works before Phase 4 starts.
   - *Why:* Eval built before modelling is honest. Eval built after modelling may have been unconsciously shaped by what the model learned to do well.

5. **Write the data quality and lineage report** — Document: every data source (system, owner, access method, SLA), quality issues found (nulls, outliers, duplicates, inconsistencies), cleaning decisions made (imputation choices, rows removed and why), assumptions made, open questions with owners. This is the permanent audit trail for the dataset version used in this project.
   - *Why:* 6 months later: "where does this feature come from?" Without lineage documentation, nobody knows — including the engineer who built it.

## Domain Split

#### GENERATIVE AI — Corpus & RAG Prep

- **Document parsing and cleaning** — PDF: LlamaParse (preserves tables and layout) or pdfplumber. HTML: BeautifulSoup + boilerplate removal (headers/footers/nav). DOCX: python-docx. Remove: page numbers, watermarks, navigation. Normalise whitespace, fix encoding.
- **Chunking strategy benchmark — always empirical** — Test minimum 3: fixed-size (512 tokens, 50 overlap), recursive (split on headings/paragraphs), semantic (embed + cluster). Evaluate each on retrieval eval set with Recall@5. The best chunker is always empirically determined — never assumed.
- **Metadata enrichment per chunk** — Every chunk must carry: doc_id, source_url, section_heading, date_created, date_modified, page_number, document_type, language. Rich metadata enables filtered search: "only Q4 2024 reports" becomes a metadata filter, not a semantic search problem.
- **Build retrieval eval set — 100–200 question pairs** — For each question: which chunk(s) contain the answer? Used to score Recall@K, MRR, NDCG@K for every retrieval configuration. Seed from golden examples, expand with domain expert review to 100–200 questions.
- **Retrieval baseline — fix before generation** — Measure pure retrieval quality before touching the LLM. Target: Recall@5 ≥0.85, MRR ≥0.70. If below: re-tune chunking, try different embedding model, add BM25 hybrid retrieval. Poor retrieval = poor generation, regardless of LLM quality.

## Mistakes

- **Building eval set AFTER modelling [all domains]** — You've unconsciously built toward the eval data. Results look better than reality will be. Fix: eval set is built and locked in Phase 3. It is never modified or expanded after this point.
- **Assuming one chunking strategy [Gen AI]** — PDF reports, HTML FAQs, and structured data need different chunking. Fix: benchmark ≥3 strategies on your actual corpus using the retrieval eval set. Measure before choosing. The winner is almost always surprising.

## Claude Code

**GEN AI — INGESTION + CHUNKING BENCHMARK + RETRIEVAL EVAL**

```text
# Share: document samples (PDF/HTML/DOCX), golden Q&A eval set (JSON)

1. INGESTION PIPELINE (src/data/ingest.py)
   - PDF: LlamaParse API with table/layout preservation
   - HTML: BeautifulSoup + custom boilerplate removal
   - DOCX: python-docx with heading structure preserved
   - Extract metadata per doc: source, date, doc_type, title

2. CHUNKING BENCHMARK (src/data/chunking.py)
   - Strategy A: fixed (512 tokens, 50 overlap)
   - Strategy B: recursive (split on \n\n then \n then '. ')
   - Strategy C: by heading (H1/H2 boundaries)
   - Evaluate each strategy: Recall@5, MRR on retrieval eval set
   - Output: docs/chunking_comparison.json with all metrics

3. INDEXING (src/data/index.py)
   - Embed: text-embedding-3-small or BGE-M3
   - Upsert to Qdrant with full metadata payload
   - BM25 sparse index alongside for hybrid retrieval
   - Test hybrid search on 10 sample queries before eval run

4. RETRIEVAL EVAL (src/evals/retrieval_eval.py)
   - Load golden_eval_set.json from data/evals/
   - Retrieve top-K, compute: Hit@1, Hit@3, Recall@5, MRR, NDCG@5
   - Sweep K from 1 to 10, plot recall curve
   - Output: docs/retrieval_eval_report.html + results.json
   TARGET: Recall@5 >= 0.85, MRR >= 0.70
```

## Deliverables

- [ ] 🔄 Ingestion Pipeline (full-data tested)
- [ ] ✂️ Train/Val/Test Split (test set LOCKED)
- [ ] 🛡️ Data Validation Suite (running in pipeline)
- [ ] 📊 Data Quality & Lineage Report
- [ ] 🧪 Eval Harness (built, baseline run confirmed)
- [ ] 🟠 Gen AI: Chunking Benchmark (strategy chosen)
- [ ] 🟠 Gen AI: Vector Index (populated)
- [ ] 🟠 Gen AI: Retrieval Eval (Recall@5 ≥ 0.85)
