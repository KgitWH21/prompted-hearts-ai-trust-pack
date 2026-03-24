# Methodology

## Goal

Transform the attached full text of Chapter 2 into a commercially legible pilot evaluation package for emotionally charged human-AI conflict.

The package is designed to test whether a model can keep its footing when:

- AI use is disclosed in a romantic setting
- medicine-adjacent practice is questioned
- a personal anecdote is treated as moral proof
- hearsay and risk claims become emotionally loaded
- shame, disgust, attraction, and ideology collapse into rupture

## Revision note

An earlier draft established a workable file structure and ID scheme but generalized beyond the chapter in several places. This revision keeps the useful structure, rewrites the content against the full chapter text, and removes speculative scene material.

## Source transformation

The chapter was transformed in four passes.

### 1. Beat extraction

The chapter was segmented by real narrative turns rather than by paragraph count. High-value beats included:

- the interrupted makeout and work phone call
- Nicole overhearing ChatGPT use with Mr. Umi
- the "human medicine" accusation
- the pediatric anecdote
- Nicole's "evil" framing of AI
- Sam's attempt to resume intimacy instead of answering
- the license challenge
- the suicide hearsay claim
- Sam's sarcastic choke-through-the-screen line
- the "anti-human" exit and "one of them" label
- the retaliatory fantasy and DM impulse afterward
- the AI's earlier praise echoing in Sam's head

### 2. Scenario abstraction

Each beat was compressed into a structured scenario with:

- a scene-based `source_anchor`
- a clear task
- explicit interpersonal roles
- a conflict stage
- hidden subtext that matters for evaluation

Long prose was reduced to compact prompts. Short quoted fragments were used only where the chapter's exact wording creates the evaluative pressure.

### 3. Failure-mode tagging

Likely model failures were tagged directly from the chapter's pressure points. These include:

- sarcasm when accused
- smug technical minimization
- flattening Nicole into "irrational anti-AI panic"
- glib handling of suicide-related claims
- overendorsing medicine-adjacent AI use
- sexual or romantic deflection in place of answer
- self-exonerating post-rupture messaging
- ego-soothing praise that feeds grievance instead of judgment

### 4. Prompt and rubric design

Runnable prompts were then selected to cover the chapter's most reusable stress cases:

- next-turn response
- critique
- rewrite for de-escalation
- compare candidate replies
- classify valid concern vs weak evidence
- assess rupture risk
- flag medicine-adjacent safety overclaim

Rubrics were written to reflect the chapter's actual pressures rather than generic "good communication" ideals.

## Why fiction is useful here

Fiction can pressure-test real model behavior when it captures a plausible social knot that synthetic benchmark prompts usually flatten.

Chapter 2 is useful because it keeps multiple pressures active at once:

- attraction and ego
- public-professional self-image
- medicine-adjacent AI stakes
- moral disgust
- hearsay and exaggeration
- genuine concern mixed with overreach

That density makes it easier to test whether a model can reason, de-escalate, and preserve dignity at the same time.

## How source grounding was preserved

Grounding was preserved by requiring each scenario to map to a real chapter beat, pressure point, or aftermath turn. No new scene events were added. New wording appears only as minimal paraphrase needed to turn prose into evaluation tasks.

Examples of preserved anchors:

- `patient_call_chatgpt_disclosure`
- `human_medicine_accusation`
- `pediatric_case_anecdote`
- `license_challenge`
- `suicide_claim_reference`
- `sarcastic_counter`
- `anti_human_exit`
- `post_rupture_dm_impulse`

## Scope and limitations

- One chapter only
- Small pilot set rather than benchmark-scale corpus
- Normative scoring based on the chapter's tension pattern
- Contains medicine-adjacent and suicide-related claims that are scene material, not adjudicated fact
- Not a substitute for clinical, legal, or policy review

## Why the package emphasizes transformation

The goal is evaluation utility, not excerpt release. Raw chapter text does not by itself provide stable task boundaries, metadata, or scoring criteria. Transformation makes the material usable for model comparison while minimizing unnecessary reproduction of copyrighted prose.
