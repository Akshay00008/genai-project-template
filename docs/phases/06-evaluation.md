<!-- Generated from docs/workflow.html. Tick the deliverables in your PR when this phase closes. -->
# Phase 06 — Final Evaluation & Production Gate

*Phase 06 · Evaluation ★ — the gate before production*

Evaluate the champion on the locked test set exactly once. Every metric below documents whether the system meets the bar defined in Phase 1. Failing here means back to Phase 4 — not a deployment waiver.

## Steps

> One-time rule: The test set is evaluated exactly once in this phase. If results don't meet the bar, return to Phase 4 — you do not get to adjust the test set, cherry-pick a better model, or lower the threshold retroactively. Any of those actions invalidate the evaluation.

**Evaluation process steps**

1. **Run the evaluation harness on the locked test set** — Use src/evals/eval.py built in Phase 3. Load the registered champion from Phase 4. Run against test set. Compute all metrics — automated and human. Do not modify the eval code for this run. Log everything: code commit, data version, model version, timestamp, all metric values.
   - *Why:* Reproducibility matters. If you need to re-run this evaluation 6 months later, you must get the same numbers from the same inputs.

2. **Compare against Phase 1 thresholds** — For each metric: actual score vs threshold from Phase 1 Use Case Brief. Create a table: metric, threshold, actual, status (Pass/Fail). Every threshold must Pass. One Fail = return to Phase 4 with a diagnosis of why it failed.
   - *Why:* Thresholds were defined before data was seen. They represent real business requirements. They cannot be negotiated retroactively based on what the model achieved.

3. **Conduct human evaluation sessions** — Domain experts review a random sample of model outputs: 50–200 records for ML/CV, 100–300 outputs for Gen AI. Use Label Studio or Argilla for structured review. Score: correctness, quality, business appropriateness. Compute inter-annotator agreement among reviewers.
   - *Why:* Automated metrics can pass while human reviewers find the outputs unusable. Both must pass for production sign-off.

4. **Business impact validation** — Run the model on a retrospective dataset (real historical data with known outcomes). Simulate the business impact: how many additional cases would have been caught? What is the false positive cost? What is the net ROI? Present to the business owner for validation.
   - *Why:* Proving business impact with real historical data is far more compelling than abstract metrics. It also reveals whether the Phase 1 KPIs were realistic.

5. **Final go/no-go for production** — All automated metrics: Pass. Human evaluation scores: Pass. Business impact validated. Model Card reviewed. Testing sign-off from Phase 5 confirmed. Stakeholder sign-off collected. Deploy to staging first — not directly to production. Document the decision with names and date.
   - *Why:* The final go/no-go with named approvers creates accountability. If a production incident occurs, the accountability trail exists.

## Metric Tables

> Gen AI evaluation requires both automated metrics (fast, scalable, objective for specific dimensions) and human evaluation (catches issues automated metrics miss). Both columns must pass for production sign-off.

| Metric | What it measures | Target | Type | Tool |
|---|---|---|---|---|
| FaithfulnessClaims in answer are grounded in retrieved context. Zero tolerance for hallucinated facts. | Answer uses only information present in retrieved chunks | ≥0.85 | Auto | RAGAS |
| Answer RelevanceDoes the answer address the actual question asked? Not just topically related — directly responsive. | Semantic similarity between answer and question intent | ≥0.80 | Auto | RAGAS |
| Context RecallDoes the retrieved context contain the information needed to answer? Measures retrieval quality as seen from the final answer. | Fraction of answer claims supported by retrieved context | ≥0.82 | Auto | RAGAS |
| BERTScore F1Semantic similarity between generated output and ground-truth reference. Captures meaning even when wording differs. | Token-level semantic similarity to reference answer | ≥0.85 | Auto | bert-score |
| ROUGE-LLongest common subsequence overlap with reference. Captures fluency and key phrase retention. Less important than BERTScore for long-form generation. | N-gram overlap with reference | ≥0.40 | Auto | rouge-score |
| LLM-as-JudgeUse a strong LLM (Claude Sonnet or GPT-4o) to score outputs 1–5 on: correctness, completeness, clarity, groundedness. More reliable than ROUGE for open-ended tasks. | Multi-dimensional quality rating by reference LLM | ≥4.0/5 | Auto+ | Claude/GPT-4o |
| JSON Schema ValidityIf system outputs structured JSON: what % of outputs parse correctly and pass Pydantic validation? Must be 100% — any schema failure is a production bug. | Structural correctness of structured outputs | 100% | Auto | Pydantic |
| Toxicity Rate% of outputs containing harmful, offensive, or inappropriate content. Measured with Detoxify ML classifier. | Harmful content rate in generated outputs | <0.01% | Auto | Detoxify |
| PII Leakage Rate% of outputs containing personally identifiable information. Critical for systems processing user data or sensitive documents. | PII present in outputs (names, emails, SSNs, etc.) | 0% | Auto | Presidio |
| Cost per RequestAverage token cost per user request (input + output). Measured across full eval set at production-level prompts. Validate against Phase 1 token cost model. | Operational cost per inference call | ≤budget | Auto | LangFuse |
| Correctness (Human)Domain experts rate 100–200 outputs on factual correctness and task completion. This is the ground truth metric — automated metrics approximate this. | Human-judged output quality on task success | ≥4.2/5 | Human | Label Studio |
| Win Rate (A/B)Head-to-head comparison: current system vs previous version or baseline. Human raters choose the better answer in blind comparison. Gold standard for comparing system versions. | Preference rate vs baseline in blind comparison | ≥65% | Human | Argilla |

## Production Gate

> Production gate checklist: All items below must be checked before deployment to production. Any unchecked item requires written justification and named approval from the business owner and technical lead.

**Universal gate — all domains**

- [ ] All automated metrics meet or exceed Phase 1 thresholds on the locked test set
- [ ] Human evaluation completed with ≥100 samples reviewed by domain experts
- [ ] Business impact validated on retrospective historical data
- [ ] Phase 5 test suite passing (unit, integration, load, safety)
- [ ] Model Card written and reviewed by business owner and compliance
- [ ] Staging deployment tested — not deploying directly to production

**Gen AI-specific gate**

- [ ] Faithfulness ≥0.85, Answer Relevance ≥0.80, Context Recall ≥0.82 (RAGAS)
- [ ] 0% PII in outputs (Presidio scan on full eval set)
- [ ] 100% JSON schema validity if structured output is required

## Claude Code

**GEN AI — RAGAS + LLM JUDGE + PII SCAN + FULL EVAL REPORT**

```text
# Share: golden eval set, champion prompt config, RAG pipeline

Build src/evals/final_eval.py — complete Gen AI evaluation:

1. AUTOMATED METRICS (src/evals/auto_metrics.py)
   - RAGAS: faithfulness, answer_relevance, context_recall, context_precision
   - BERTScore F1 (roberta-large backbone)
   - ROUGE-L against ground truth answers
   - LLM-as-Judge: rate each output 1-5 on correctness + completeness
     (use claude-sonnet-4-20250514 as judge, structured output)

2. SAFETY SCAN (src/evals/safety_scan.py)
   - Presidio: PII scan on all outputs (PERSON, EMAIL_ADDRESS, PHONE, SSN)
   - Detoxify: toxicity score on all outputs
   - JSON schema: Pydantic validation if structured output

3. COST + LATENCY ANALYSIS
   - Per-request: input_tokens + output_tokens + cost + latency
   - Distribution plots, p95 latency, cost/request
   - Compare to Phase 1 token cost estimate

4. HUMAN EVAL INTERFACE (src/evals/human_eval.py)
   - Export 200 random samples to Argilla or Label Studio format
   - Annotation schema: correctness (1-5), groundedness (Y/N), 
     completeness (1-5), actionable (Y/N)

5. EVALUATION REPORT (docs/evaluation_report.html)
   - All metrics with thresholds and Pass/Fail status
   - Production gate checklist with status
   - Failure analysis: top-5 worst examples with error category
```

## Deliverables

- [ ] 📊 Evaluation Report HTML (all metrics)
- [ ] 📋 Gate Checklist (all items checked)
- [ ] 👤 Human Evaluation Results
- [ ] 💼 Business Impact Validation
- [ ] ✅ Production Go/No-Go (named sign-off)
- [ ] 🟠 Gen AI: RAGAS Full Report
- [ ] 🟠 Gen AI: PII Scan (0% confirmed)
- [ ] 🟠 Gen AI: LLM-as-Judge Scores
