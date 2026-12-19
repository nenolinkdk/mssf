# Architecture and ADR register

## Design
Methodology (documents) -> Python core (schemas/FSM/analysis) -> adapter interfaces (LLMs, web search, corpora, SEO metrics) -> optional UI/CLI -> reports. No statistical logic in UI. Adapters return evidence records with provenance.

## Suggested technology
Python, Pydantic/JSON Schema, SQLite, pandas, NumPy, SciPy, statsmodels, SymPy, scikit-learn, NetworkX, matplotlib/Plotly, pytest. Desktop: PySide6 (Windows); docs: python-docx, ReportLab, openpyxl. Packaging: PyInstaller and Inno Setup. Versions subject to compatibility verification.

## ADRs
ADR-001 research framework not SEO-only; 002 independent Python core; 003 Windows GUI planned; 004 Mistral API initial provider; 005 provider-agnostic adapters; 006 deterministic math computed in code; 007 table-driven FSM and UI projection; 008 structured JSON interchange; 009 distinct measured/LLM/synthetic provenance; 010 reports and value tables primary deliverables; 011 conventional SEO external comparator; 012 versioned models/validity ranges; 013 separate from Text Tools; 014 headless testing mandatory; 015 API usage/cost per experiment logged.

## Adapter interface contract
`LLMProvider.generate(prompt, schema, parameters) -> structured_output + provenance + usage`;
`SearchProvider.search(query, location, language, controls, observed_at) -> result_set + provenance`;
`CorpusProvider.query(pattern, corpus_version) -> matches + metadata`.
Adapters must not silently invent observations or pretend that generative answers are search engine rankings. Model version/prompt hash/temperature/seed (where supported), request ID, elapsed time, token usage, pricing schedule and errors should be captured.

## Privacy and safety
Only approved sources; comply with provider terms, robots/access controls and rate limits. No unauthorized harvesting or personal profiling. Avoid personal attributes without consent. API keys in environment or OS credential store, never repo. Redact personal/client data from logs and prompts. Record retention choices and deletion capabilities.

## GUI
Research Studio: project manager, parameter editor, search laboratory, dataset browser, LLM laboratory, semantic graphs, mathematics lab, test manager, report manager, API settings. FSM state shown read-only, state transitions validated in core.

## Status
Specification only. No actual provider integration, working GUI or empirical validation exists yet.
