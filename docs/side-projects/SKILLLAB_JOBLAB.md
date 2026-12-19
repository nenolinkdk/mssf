# Deferred side project: SkillLab & JobLab (SP-001)

**Status:** concept only, outside MSSF v0.1 implementation. Proposed name: Skill & Job Intelligence Framework (SJIF).

## Reusable building blocks
FSM, provenance/audit system, LLM adapters, mathematical model selection, semantic networks, test harness and report generation. Skill and labor-market ontologies must be developed independently of SEO.

## SkillLab
Inputs: skills, self/externally evaluated proficiency, evidence, work history, goals, learning time, job role requirements and confidence.
Outputs: competence graph, skill gaps, possible adjacent roles, prioritized learning areas, evidence/uncertainty-aware profile and report.
Ideas: comparable skill vectors and requirement coverage; preserve hard constraints (licenses, certificates, language level); avoid claiming percentage of hiring probability.

## JobLab
Potential inputs: authorized public listings or provider APIs, employer career pages, search profiles, language, location, schedule and compensation filters. Pipeline: collect -> normalize -> deduplicate -> extract requirements -> match -> explain -> rank -> output sourced job list with time stamps.
Future research: multilingual job titles, skill co-occurrence, geography, trend changes, AI roles, salaries where reliable, career transitions and learning curves.

## Safeguards
Respect platform/API terms, licensing, rate limits, privacy, retention and bias/fairness; never scrape restricted sources or infer protected attributes. Distinguish discovered live positions from hypothetical role categories.

## Product boundary
Future independent Windows application built on reusable MSSF Core modules where suitable; no coupling to SEO-specific data structures and no development priority until MSSF prototype is established.
