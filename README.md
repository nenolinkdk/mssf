# MSSF — Multidimensional Search Strategy Framework

**Status:** Research specification v0.0.1 (19 December 2026). No working application is claimed.

MSSF is a research-oriented, provider-independent framework for analyzing information seeking across language, country, culture, audience, professional register, search intent, platform and time. SEO is a *comparison baseline and application*, not the sole theoretical foundation.

## Goals
1. Define measurable inputs, controlled experiments and reproducible outputs.
2. Collect empirical search evidence distinct from LLM proposals, human judgments and synthetic data.
3. Identify trends, fit mathematical models when justified, document uncertainty and limits of validity.
4. Compare MSSF with traditional marketing-oriented SEO on equivalent tasks and ground-truth outcomes.
5. Produce auditable reports, value tables, CSV/JSON datasets, graphs, models and test logs.

## Proposed architecture
- **MSSF Framework:** methodology, hypotheses, typed variables and finite-state experiment protocol.
- **MSSF Core (Python):** data normalization, statistics, semantic graphs, model fitting, validation and reporting; usable without AI or GUI.
- **Integration layer:** replaceable LLM adapters (Mistral first), search-data adapters and corpus connectors.
- **MSSF Research Studio:** planned Windows GUI using PySide6/Qt; not a prerequisite for core functionality.
- **Nenoseo SearchLab:** potential commercial SEO-facing application; separate identity.

## Documents
- [Master specification](docs/specifications/MASTER_SPEC_v0.0.1.md)
- [Input/output contracts](docs/specifications/INPUT_OUTPUT.md)
- [Architecture and decisions](docs/specifications/ARCHITECTURE.md)
- [FSM/NFDF protocol](docs/specifications/FSM.md)
- [Research design and hypotheses](docs/research/RESEARCH_PLAN.md)
- [Mathematical methods](docs/research/MATHEMATICAL_MODELS.md)
- [SEO baseline comparison](docs/research/SEO_COMPARATOR.md)
- [Test plan](docs/testing/TEST_PLAN.md)
- [Roadmap](docs/ROADMAP.md)
- [Separate SkillLab/JobLab branch](https://github.com/nenolinkdk/mssf/tree/sideproject/skill-job-intelligence) (deferred; not in main scope)
- [Working principles for Codex/Mistral Vibe](AGENTS.md)

## Initial experiment
Cross-language and cross-market exploration of technical translation and localization across Danish, Swedish, French (France/Belgium/Canada), English (UK/US/Denmark), German and Polish. The study distinguishes translated queries from natively developed search terminology.

**Evidence rule:** Preliminary examples in the documents are illustrative, not empirical findings. Do not present LLM outputs or simulated numbers as measured facts. Do not commit credentials, private client data or API tokens.
