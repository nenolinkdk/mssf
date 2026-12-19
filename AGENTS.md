# Development instructions — MSSF

Read the master specification and ADRs before coding. Preserve modular boundaries. An experiment is an explicit, versioned state machine, not a series of ad hoc UI callbacks.

## NFDF/FSM principles
- State table is the authoritative model; execution must obey allowed transitions; GUI is a projection of state.
- Every stage has typed input, output, invariants, error states, evidence and gate tests.
- Fail closed on missing evidence, unexpected data source provenance or invalid schema.
- Never silently replace measured data with LLM-generated or synthetic data.

## Technical constraints
- Python package under src/mssf; GUI under src/mssf/gui, optional and thin.
- Deterministic analysis runs without GUI, LLM or network.
- LLM providers are adapters; Mistral first, others optional. Log model ID/version, prompt/template version, parameters, cost/usage where available, time, provenance and output hash.
- API keys via OS secret store or environment; no keys in repository or logs.
- Prefer Pydantic/JSON Schema, SQLite, NumPy/SciPy/statsmodels/SymPy, pandas, NetworkX and pytest.
- Record seeds, timestamps, locales, search parameters, raw versus normalized data, missingness and computation versions.
- Every fitted model documents coefficients, uncertainty, residuals, train/test split, validity domain and failure criteria.
- A valid result may be 'no trend' or 'insufficient data'.
- Development tasks must include tests; no GUI-only business logic.
- Do not claim academic validation before independent replication.

## Delivery policy
Implement phased increments in docs/ROADMAP.md. Keep SkillLab/JobLab development on sideproject/skill-job-intelligence; do not merge domain-specific job functionality into main.
