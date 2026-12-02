# Soura AGI — Research Thesis (Wedge A: Continual Learning & Episodic Memory)

## 1. Core Problem
Compact neural and statistical models suffer from **catastrophic forgetting** and **distribution drift** when updated sequentially across non-stationary tasks or streams without full retraining. Replaying all historical data violates memory and compute budgets, while naive weight updates overwrite prior capabilities.

## 2. Research Hypothesis
Pairing a compact base model with a structured **episodic memory store** (selective write gating, retrieval-augmented context, and bounded consolidation/update rules) can preserve prior-task accuracy under sequential updates while staying within strict local RAM and compute constraints.

## 3. Scope & Constraints (Phase 1)
- **Operating Mode:** Solo stealth research (`soura-agi/core`), independent IP ownership.
- **Compute Target:** Local execution on laptop CPU/iGPU (16 GB RAM) without cloud GPU dependency.
- **Schedule Guardrail:** Minimal, high-signal commits through mid-December 2026 exams; deeper experimentation post-exams.

## 4. Target Evaluation Metrics
- **Average Accuracy (AA):** Mean accuracy across all seen tasks after sequential training.
- **Backward Transfer (BWT):** Change in accuracy on earlier tasks after learning new tasks (measures forgetting/retention).
- **Forward Transfer (FWT):** Zero/few-shot performance gain on new tasks from prior experience.
- **Systems Overhead:** Wall-clock latency, peak RAM usage, and memory/index growth per task.

## 5. Phased Execution Plan
1. **Baseline & Harness:** Build a clean sequential-task benchmark runner and logging format (`configs/baseline.yaml`, `experiments/run_log.md`).
2. **Episodic Memory Prototype:** Implement bounded episodic buffer + similarity/salience retrieval + selective update policy (`src/memory/`, `src/models/`).
3. **Ablations & Consolidation:** Compare naive fine-tuning, replay/memory variants, and consolidation intervals across retention vs. footprint trade-offs.
