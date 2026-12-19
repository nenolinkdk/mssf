# FSM/NFDF state protocol

**Principle:** table is authoritative; execution follows state table; GUI displays projection. Each transition produces auditable events.

| State | Meaning | Gate to next |
|---|---|---|
| S0 | Research question & scope | question, objective, intended output registered |
| S1 | Variables and controls | typed schema valid; unknowns explicit |
| S2 | Strategies & hypotheses | S01–S14 selected; preregister plan |
| S3 | Evidence acquisition | approved sources, sample and provenance checks |
| S4 | Normalization/classification | source tags, missingness and dedupe audited |
| S5 | Descriptive/mathematical analysis | estimator, candidate models and outputs documented |
| S6 | Independent validation | threshold rules, holdout and residual tests evaluated |
| S7 | Reporting | artifact manifest and limitations present |
| SN | Null/insufficient evidence | valid terminal result with explanation |
| SE | Recoverable error | documented rollback and retry without destroying provenance |

Explicit transitions: S0→S1→S2→S3→S4→S5→S6→S7. S3/S4/S5/S6 can transition to SN when no supportable conclusion exists. Failed gates lead to SE, then only authorized prior state with change log. Re-running must create a new experiment run ID and preserve the original.

Each state stores entry conditions, accepted inputs, immutable evidence references, outputs, exit criteria, test IDs, actor and timestamp. No inferred success from a UI click. GUI cannot bypass gates.

## Model lifecycle within S5–S6
M0 observation; M1 suspected trend; M2 candidate model; M3 coefficient estimation; M4 validity domain; M5 holdout testing; M6 validated or rejected. Rejected models remain inspectable; absence of a fitting equation is acceptable.

## Tests
Transitions valid/invalid; missing provenance; inconsistent language/country; missing sample; corrupted data; timeout; API errors; repeated run determinism; rollback auditability; UI state projection.
