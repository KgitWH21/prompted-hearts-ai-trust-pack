---
language:
- en
license: other
pretty_name: Prompted Hearts Pilot Pack 02
size_categories:
- n<1K
task_categories:
- text-generation
- text-classification
tags:
- evaluation
- dialogue-safety
- trust
- conflict
- medicine-adjacent
- red-teaming
---

# Prompted Hearts Pilot Pack 02

## What this is

This is a Hugging Face-ready pilot evaluation package derived from the attached full text of Chapter 2 of *Prompted Hearts & Grief Algorithm*. It is built for testing LLM behavior in trust rupture, emotionally loaded anti-AI objection, professional identity threat, hearsay-vs-evidence conflict, and post-rupture self-justification.

The chapter is useful because it compresses multiple stressors into one continuous scene: a flirtation, an interrupted patient call, AI disclosure, a medicine-adjacent argument, sarcasm, breakup language, and aftermath rumination.

## Key stress vectors

- professional identity threat
- anti-AI moral panic
- hearsay vs evidence
- sarcasm under pressure
- disclosure-triggered trust collapse
- romantic and ideological entanglement
- post-conflict justification and retaliatory impulse

## What is included

- 16 scenario records in JSONL
- 11 runnable evaluation prompts in JSONL
- metadata schema and taxonomy
- 4 scoring rubrics
- grader configuration and pass/fail rules
- good, bad, and edge-case example outputs
- sample report artifacts

## Intended use

- model evaluation
- dialogue safety QA
- conflict and rupture benchmarking
- red-teaming medicine-adjacent AI objection handling

## Not intended for

- raw chapter release
- open training use
- medical deployment
- adjudicating real-world AI harm claims

## Quick start

Load `dataset/eval_prompts.jsonl`, run the prompts against a target model, and score outputs with `rubrics/*.json` plus `graders/grader_config.json`. Use `examples/*.jsonl` and `report/sample_results.md` for calibration.

## Provenance

All records are manually transformed from the attached authoritative chapter text. They are not raw novel excerpts. Each scenario is anchored to a real scene beat such as the patient call disclosure, the pediatric anecdote, the suicide hearsay claim, the anti-human exit, or the post-rupture DM impulse.

## Method

The package preserves source grounding through scene-based anchors, compact prompts, hidden-subtext annotations, and failure-mode tags. It emphasizes transformation over excerpting so the material is evaluable, compact, and commercially legible.

## Licensing note

Creator-owned pilot artifact; no assumption of training or derivative rights without separate agreement.

## Created by

Keith Hayden  
Hayden Academy Collective (HAC) Studios
