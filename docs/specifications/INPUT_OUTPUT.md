# Input/output contract — draft

## Input fields
| ID | Name | Type | Required | Notes |
|---|---|---|---|---|
| I01 | topic | string | Yes | Research problem or domain |
| I02 | language | BCP 47 tag | Yes | e.g. fr-CA; separately record script |
| I03 | country | ISO 3166-1 alpha-2 | Yes | e.g. CA |
| I04 | region | string / geographic ID | No | Québec |
| I05 | cultural_context | versioned taxonomy | No | Do not equate language and culture |
| I06 | audience | versioned categories | No | e.g. engineers |
| I07 | register | ordinal/category | No | jargon level |
| I08 | intent | categorical | No | informational, navigational, transactional etc. |
| I09 | platform | enum/string | Yes | search engine, LLM, corpus |
| I10 | strategy_ids | array of S01–S14 | Yes | composable |
| I11 | observation_period | time interval | Yes | time zone explicit |
| I12 | sample_size | integer | Yes | pre-register target |
| I13 | depth | enum A/B/C | Yes | exploratory/structural/empirical |
| I14 | baseline | reference dataset ID | No | matched classical SEO comparator |
| I15 | controls | object | Yes | device, locale, safe search, personalization etc. |
| I16 | thresholds | object | No | chosen before test |
| I17 | analysis_mode | enum A/B/C/D | Yes | deterministic / AI / hybrid / comparative |
| I18 | model_provider | provider/model/version | Conditional | only when AI enabled |
| I19 | data_source_policy | object | Yes | approved sources, restrictions |
| I20 | output_selection | array | Yes | O01–O09 |
| I21 | experiment_id | UUID | Yes | immutable linkage |
| I22 | random_seed | integer | Conditional | stochastic procedures |
| I23 | preregistration | version/ref | No | hypothesis and analytical plan |

## Output types
O01 narrative PDF/DOCX report; O02 tabular CSV/XLSX; O03 canonical JSON; O04 query/term lists; O05 graph; O06 equation and fitted parameters; O07 comparison; O08 test log; O09 trend/indication.

## Required output envelope
Every result: experiment_id, schema_version, timestamp_utc, status, analysis_mode, input_hash, source_provenance, software_version, observation_count, missing_data_summary, methods, results, uncertainties, validation_status, limits, artifact_manifest. Include error information when unsuccessful.

## Example JSON (synthetic only)
```json
{
  "schema_version": "0.0.1",
  "experiment_id": "00000000-0000-4000-8000-000000000001",
  "status": "exploratory",
  "evidence_class": "D08",
  "topic": "technical translation",
  "language": "fr-CA",
  "country": "CA",
  "result": {"indicator": "illustrative", "value": null},
  "validation_status": "not_validated"
}
```

## Input validation
No silent defaults for country/language, sampling time, provenance or validation status. Empty audience means unknown, not 'general population'. Scores need defined scale, direction, annotation rules and denominators.

## Minimum output data columns
query_id, query_text, language, country, strategy_ids, platform, observed_at_utc, source_class, source_id/url, feature_id, measured_value, unit, uncertainty, validation_flag, notes.
