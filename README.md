# Can you verify the engineering work?

[Shapers](https://shapers.si) published this unscored worksheet for technical recruiters and engineering reviewers. The brief was “Find engineers who have shipped changes to LLM request scheduling or KV cache management.” One search returned six people. We assembled the primary links afterward and shuffled the rows. Reviewing these links measures verification time. To measure discovery time, start with a fresh brief.

## Review the six records

Choose the same time limit for every row. For each source, identify the author, the change, whether it merged upstream and the subsystem affected. Record **supported** for an attributable merged scheduling or KV-cache change, **related** for attributable work on another problem, or **unverified** when the evidence cannot establish the requirement. Record timeouts and any extra source you had to find.

| Person | Source | Verdict | Credited action or missing evidence | Seconds |
|---|---|---|---|---:|
| Rui Zhang (@ruizhang0101) | [GitHub change](https://github.com/vllm-project/production-stack/pull/697) | | | |
| Jacob Slusser (@jacobslusser) | [GitHub project](https://github.com/davidfowl/Scheduling) | | | |
| Maroon Ayoub (@vMaroon) | [GitHub change](https://github.com/llm-d/llm-d-router/pull/1112) | | | |
| Yuhan Liu (@YuhanLiu11) | [GitHub change](https://github.com/vllm-project/production-stack/pull/403) | | | |
| Shaoting (@Shaoting-Feng) | [GitHub change](https://github.com/vllm-project/production-stack/pull/224) | | | |
| Yihua Cheng (@ApostaC) | [GitHub change](https://github.com/LMCache/LMCache/pull/4220) | | | |

## Try a fresh brief

Write down one required contribution, the evidence that would qualify, and your time limit. Give each tool the same brief. Save the first ten results in order (or all results if fewer), including the original links. Have a colleague hide the source tool and shuffle the rows. Score each before unmasking.

Report the requested and returned counts, the number of people whose original links established the requirement, the number who qualified after additional lookup, and median verification time. Keep empty runs in the denominator. An empty run has zero qualifying people and no review time. Reviewers can keep their findings private or publish their own assessment.

---

## 2026-12-11 Public Registry Census Datasets (Zero-PII)

Machine-readable aggregate counts queried from Shapers' PlanetScale serving database (`2026-12-11`) are published under [`datasets/`](datasets/):

- [`datasets/2026-12-11-planetscale-census.json`](datasets/2026-12-11-planetscale-census.json)
- [`datasets/2026-12-11-planetscale-census.csv`](datasets/2026-12-11-planetscale-census.csv)

All populations stay in their own source identifier spaces (zero name-only cross-population joins; business contacts and administrative roles excluded from engineering/PI rankings).

| Registry (`2026-12-11`) | Artifacts | With `public_url` | Embedded | Distinct People (`role`) |
|---|---:|---:|---:|---|
| [USPTO Granted Patents](https://shapers.si/coverage/uspto) (`2021–2026`) | `967,484` | `967,484` | `26,712` | `1,080,728` (`named_inventor`) |
| [U.S. SBIR / STTR](https://shapers.si/coverage/sbir) (`1983–2026`) | `225,137` | `0` *(verify on SBIR.gov)* | `169,655` | `42,641` (`principal_investigator`) |
| [U.S. Forest Service Treesearch](https://shapers.si/coverage/treesearch) (`1950–2026`) | `17,698` | `17,698` | `7,064` | `19,047` (`author`) |
| [U.S. NOAA](https://shapers.si/coverage/noaa) (`1966–2026`) | `14,681` | `14,681` | `6,386` | `20,795` (`author`) |
| [U.S. Army Corps ERDC](https://shapers.si/coverage/erdc) (`1950–2026`) | `14,515` | `14,515` | `7,084` | `11,934` (`author`) |

### Documentation & Interfaces

- **MCP Reference & Endpoint:** [`https://shapers.si/docs/mcp`](https://shapers.si/docs/mcp) (`https://mcp.shapers.si/mcp`)
- **Agent Skills & x402 API:** [`https://shapers.si/guides/x402-talent-search-api`](https://shapers.si/guides/x402-talent-search-api) · [`https://shapers.si/x402/SKILL.md`](https://shapers.si/x402/SKILL.md)
- **Evidence Coverage & Studies:** [`https://shapers.si/coverage`](https://shapers.si/coverage) · [`https://shapers.si/studies/sbir-sttr-and-erdc-federal-rd-census`](https://shapers.si/studies/sbir-sttr-and-erdc-federal-rd-census) · [`https://shapers.si/studies/weather-ocean-wildfire-records-census`](https://shapers.si/studies/weather-ocean-wildfire-records-census)
