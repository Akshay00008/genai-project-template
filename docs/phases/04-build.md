<!-- Generated from docs/workflow.html. Tick the deliverables in your PR when this phase closes. -->
# Phase 04 — Build, Modelling & Experimentation

*Phase 04 · Build — maximum domain divergence*

Log everything. Start with the dumbest baseline. Build complexity only when simpler approaches fail. Register the champion model before Phase 5.

## Steps

> Build in one branch per phase per experiment. Use the eval harness built in Phase 3 to score every experiment — not intuition. The champion model is the one with the best validated metric on the validation set. Never evaluate on the test set during this phase.

**Universal build steps**

1. **Log every experiment from the first one** — Every training run, prompt test, or architecture experiment gets logged: code commit hash, data version, hyperparameters, all metrics, training time, model size. No exceptions. Name experiments descriptively: "lgbm-v1-no-leakage-fix" not "experiment_47".
   - *Why:* The best model is often experiment #12. Without tracking you cannot reproduce it, compare it, or explain it to stakeholders.

2. **Start with the naive baseline — always** — For ML: DummyClassifier first. For CV: pre-trained model with no fine-tuning (zero-shot). For Gen AI: simplest possible prompt with no examples. Score it against the eval harness. This is experiment #1. Every subsequent experiment must beat it or be discarded.
   - *Why:* Starting with complexity means you'll never know if the complexity was necessary. The baseline sets the floor every experiment must beat.

3. **Optimise for business-aligned metrics only** — Use the business metric from Phase 1 as the primary optimisation target. If accuracy alone doesn't capture business value (e.g. false negatives cost 10× more than false positives), build a custom loss or decision threshold. Never optimise for a metric stakeholders can't explain.
   - *Why:* Optimising the wrong metric is the most common way to build a technically impressive model that fails in production.

4. **Register the champion model with all artifacts** — When a model/prompt beats the current best on the validation set, register it immediately: model weights, preprocessing config, feature list, eval scores, experiment metadata, training data version. The champion is what moves to Phase 5 — not "the latest version".
   - *Why:* Without a registered champion, Phase 5 testing is done on an ambiguous target. "Which version did we test?" is a question that should never arise.

## Domain Split

#### GENERATIVE AI — Prompt Engineering Ladder

- **Version every prompt in git** — Store prompts as files: prompts/v1.0.0/system.txt, prompts/v1.0.0/user_template.txt. Log every prompt version in LangFuse. Branch per prompt experiment. Never edit a prompt in a notebook without committing it first.
- **Follow the prompt complexity ladder** — Level 1: zero-shot (model knowledge only). Level 2: 3-shot examples. Level 3: 5-shot examples with reasoning. Level 4: Chain-of-Thought (think step by step). Level 5: ReAct (reason + act + observe). Level 6: Step-Back prompting. Score each with eval harness. Most problems are solved at Level 1–3.
- **A/B test prompting strategies rigorously** — When comparing prompt strategies: run both on the full eval set (not a sample), compute all metrics, log to LangFuse, then decide. "Feels better" is not a valid criterion — eval scores determine the champion.
- **Multi-model comparison** — Before fine-tuning: run your best prompt on Claude, GPT-4o, and Gemini. Score all three on the eval harness. The best base model is the right foundation. Cost × quality × latency determines the final choice.
- **Fine-tune only when prompt ceiling is hit** — Fine-tune is justified when: best prompt scores plateau, you need consistent formatting/style, domain-specific vocabulary is critical, or inference cost reduction is required. Fine-tune using the golden examples + domain data. Always compare fine-tuned vs best prompt on full eval set.

## Mistakes

- **Skipping the naive baseline [all domains]** — Teams jump to XGBoost or fine-tuning without establishing a floor. Fix: experiment #1 is always the simplest possible approach. Every subsequent experiment must beat it. This creates discipline and prevents premature complexity.
- **Evaluating on the test set during experimentation [all domains]** — Once the test set is "peeked" at, it can no longer serve as an honest final evaluation. Fix: the test set is touched exactly once — in Phase 6 final evaluation. All experimentation uses the validation set only.
- **Judging prompts by vibe instead of eval scores [Gen AI]** — "This response looks better to me" is not a valid experiment result. Fix: all prompt comparisons use the eval harness. Scores decide. Vibe does not override metrics — but if metrics and vibe strongly disagree, investigate why.

## Claude Code

**GEN AI — PROMPT EXPERIMENT HARNESS + LANGFUSE LOGGING**

```text
# Share: golden eval set path, LLM choice, task type

Build src/evals/prompt_experiments.py — full experiment harness:

1. EXPERIMENT RUNNER
   - Load golden eval set from data/evals/golden_examples.json
   - For each experiment: run all examples through pipeline
   - Compute: RAGAS (faithfulness, relevance, context_recall), 
     BERTScore F1, ROUGE-L, LLM-as-Judge (1–5 scale via Claude)
   - Log to LangFuse: prompt_version, model, all metrics, cost, latency

2. PROMPT LADDER (run in order, stop when plateau)
   - v1: zero-shot baseline
   - v2: 3-shot examples from golden set
   - v3: 5-shot + "think step by step" CoT instruction
   - v4: ReAct format (Thought → Action → Observation)
   - v5: Step-Back prompting (general principle → specific answer)

3. MULTI-MODEL COMPARISON
   - Run best prompt on: claude-sonnet-4-20250514, gpt-4o-2024-11-20,
     gemini-1.5-pro-002
   - Compare: all metrics + cost/call + p95 latency
   - Output: docs/model_comparison.html

4. EXPERIMENT REGISTRY
   - Save best configuration to configs/champion_prompt.json:
     {model, system_prompt, user_template, hyperparams, eval_scores}
   - This is the artifact that moves to Phase 5
```

## Deliverables

- [ ] 📊 Experiment Log (all experiments tracked)
- [ ] 🏆 Champion Model/Prompt Registered
- [ ] 📈 Validation Metrics (val set only, test set untouched)
- [ ] 📋 Experiment Summary Report
- [ ] 🟠 Gen AI: Prompt Ladder Results (all versions scored)
- [ ] 🟠 Gen AI: Multi-Model Comparison Report
- [ ] 🟠 Gen AI: Champion Prompt Config (committed to repo)
