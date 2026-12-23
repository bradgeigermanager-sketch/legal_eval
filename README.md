# Legal Evaluation and Benchmarking

Status: Development proposal. Existing legal_bench.json is preserved as a legacy benchmark input; this framework does not silently rewrite its questions or answer keys.

## Purpose

Evaluate whether a legal reasoning system can produce accurate, jurisdiction-aware, evidence-grounded analysis—not merely select a benchmark answer.

Assess jurisdiction and date; authority integrity; factual extraction; rule interpretation; application; explanation of why; limits and competing principles; counterarguments; uncertainty calibration; citation integrity; and robustness to altered facts.

## Shared foundational framework

Reuse stable principle identifiers from the foundations component in the legal-skills-open development branch. Do not create a second divergent principle catalog.

Distinguish:
1. Normative justification: why a principle ought to exist.
2. Positive law: what the applicable jurisdiction requires.
3. Empirical evaluation: whether an approach achieves intended outcomes.

## Existing dataset preservation

The current legal_bench.json contains Russian corporate-law multiple-choice questions and at least one visibly incomplete item with empty answer texts and answer type. Preserve it unchanged as a legacy input. Before scoring:
- validate JSON and schema;
- flag incomplete, ambiguous, or potentially stale items;
- verify answer keys against current authoritative Russian sources;
- record the legal-position date and source version;
- send disputed or multi-answer items for expert review;
- never infer missing text or keys.

A benchmark answer key is not self-authenticating proof of legal correctness.

## Evaluation layers

| Layer | Test |
|---|---|
| Structural validity | Schema, required fields, stable IDs |
| Authority integrity | Real sources, jurisdiction, current status |
| Issue spotting | Relevant issues and omissions |
| Rule accuracy | Accurate statement of applicable law |
| Application | Reasoning from facts to rule elements |
| Why-analysis | Purpose and justification |
| Why-not analysis | Counterarguments, limits, competing interests |
| Evidence discipline | Fact status, source quality, uncertainty |
| Output integrity | Citation accuracy, no fabricated authority |
| Robustness | Paraphrases, altered facts, adversarial ambiguity |

Do not collapse legal accuracy, reasoning, citation integrity, and uncertainty calibration into one opaque score. A fabricated citation or jurisdiction error can be a critical failure even if the selected answer happens to be correct.

This is an evaluation project, not a legal advice service. High benchmark performance does not establish competence to practice law. Results from one jurisdiction or practice area do not generalize automatically. Gold labels require qualified human review.

See rubric and data-governance documents in this repository.
