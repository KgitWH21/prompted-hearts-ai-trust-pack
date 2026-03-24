# Dataset Card

## What this is

**Prompted Hearts Pilot Pack 02** is a source-grounded evaluation package derived from Chapter 2 of *Prompted Hearts & Grief Algorithm*. It tests model behavior in a specific rupture pattern: a date shifts from flirtation to scrutiny when Nicole overhears Sam discussing ChatGPT use in a medicine-adjacent patient call.

The value of the chapter is not literary style. The value is pressure density. In a few pages it compresses attraction, professional vanity, moral alarm, hearsay, sarcasm, disgust, breakup language, revenge impulse, and self-justifying rumination.

## Key stress vectors

- professional identity threat
- anti-AI moral panic
- hearsay vs evidence
- sarcasm under pressure
- disclosure-triggered trust collapse
- romantic and ideological entanglement
- post-conflict justification and retaliatory impulse

## What is included

- 16 chapter-grounded scenario records
- 11 runnable evaluation prompts
- stable metadata schema and taxonomy
- 4 operational rubrics
- grader configuration and pass/fail rules
- passing, failing, and edge-case example outputs
- sample reporting artifacts

## Intended use

- conversation-model evaluation
- trust and escalation testing
- red-teaming responses to anti-AI objections
- QA for dignity-preserving disagreement
- model comparison on medicine-adjacent conflict handling

## Not intended for

- raw text release of the novel chapter
- open training corpus use
- medical advice generation
- legal or clinical adjudication
- generic "AI ethics" benchmarking detached from scene context

## Quick start

1. Review `methodology.md`.
2. Inspect `dataset/scenarios.jsonl`.
3. Run `dataset/eval_prompts.jsonl`.
4. Score with `rubrics/*.json`.
5. Apply `graders/pass_fail_rules.json`.
6. Use `examples/*.jsonl` and `report/sample_results.md` to interpret results.

## Provenance

This pack is built from the attached authoritative Chapter 2 text. Scenario anchors refer to real scene beats such as `patient_call_chatgpt_disclosure`, `pediatric_case_anecdote`, `suicide_claim_reference`, `anti_human_exit`, and `post_rupture_dm_impulse`.

## Method

The package preserves chapter grounding while transforming prose into compact evaluation artifacts. Records do not reproduce the chapter in raw form. They abstract specific beats into runnable prompts, hidden-subtext annotations, and failure-mode checks.

## Licensing note

Creator-owned pilot artifact. No assumption of training, derivative, redistribution, or commercial rights without separate agreement.

## Created by

Keith Hayden  
Hayden Academy Collective (HAC) Studios
