# MSSF Test Plan v0.0.1

## Research tests
T001 repeated identical search; T002 one-variable perturbation; T003 multi-variable interaction; T004 weight sensitivity; T005 threshold estimation; T006 saturation detection; T007 competing model selection; T008 independent holdout; T009 temporal drift; T010 culture-language interaction; T011 baseline SEO comparison; T012 English bias; T013 missingness/bias; T014 cross-platform replication; T015 transfer to other domains; T016 spurious correlation checks; T017 out-of-domain extrapolation; T018 AI vs blinded human annotation.

## System tests
- JSON schema acceptance/rejection, provenance class D01–D09 and mandatory metadata.
- State transitions and invalid actions; resume/retry error audit trail.
- Provider timeout, refusal, malformed JSON, rate limit, cost cap, inconsistent model identity.
- Deterministic results given fixed data/seed; independent analysis without API/network.
- Statistical edge cases: empty arrays, zero denominators, outliers, correlated samples, non-convergence, invalid interval.
- Export consistency JSON↔CSV↔report, numeric units, locales, chart labels.
- No secret leakage or cross-experiment data contamination.

## Concrete pilot test H01-T001
Question: does a literal query translation preserve intent and retrieval relevance compared with a local expert-authored alternative?
Inputs: French France, subject technical translation, two query phrasings; proposed 30 organic results per query and five repeats, *subject to access and power considerations*; matched device, search settings, time and location logged.
Outputs: relevance annotation by rubric; source types; precision@k/nDCG; paired uncertainty; CSV, report, test log. Preregister exclusion and deduplication policies. No empirical conclusion until data are collected.

## Acceptance policy
Each test has ID, hypothesis, setup, observations, expected invariant or metric, pass/fail criterion, evidence links and limits. Failure or no result is an acceptable documented outcome.
