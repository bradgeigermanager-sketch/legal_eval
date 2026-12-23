# Benchmark Data Governance

## Preserve source datasets

Existing datasets are immutable baselines. Improvements are additive:
- preserve original items and answer keys;
- assign stable item IDs and versions;
- record corrections as reviewed revisions;
- retain prior versions and change rationale;
- distinguish transcription from editorial normalization.

## Required source metadata

A benchmark item is not ready for gold scoring until its legal proposition is traceable to authoritative sources appropriate to the jurisdiction and issue. Record source title, issuing body, citation or official URL, publication date, effective date, retrieval date, authority level, and relevant passage or section.

## Lifecycle

draft → structurally_validated → authority_review → expert_adjudicated → active → superseded_or_retired

Structural validity does not establish legal correctness. A source check does not establish that an answer key has been independently adjudicated.

## Incomplete or ambiguous items

Do not fill blank options, answer keys, or explanations by guessing. Mark the item incomplete or needs_review, document missing information, and exclude it from scored evaluation until resolved.

## Version control

Every material change records item ID, previous version, changed fields, reason, supporting source and date, reviewer, review date, and effect on prior scores and comparability.

## Limitations

Report jurisdictional, practice-area, language, temporal, and sampling limitations. Do not describe a narrow dataset as a general measure of legal competence.
