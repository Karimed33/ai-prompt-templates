---
case: Real engagement — Argentine provincial bank (QA test automation, new web/mobile apps + packaged core banking)
date: 2026-11-30
---

# AI use cases — scored and commodity-checked

**Input:** surviving pains from `03-research-audit.md` (only sourced or flagged claims; A1–A9 excluded).
- **P1** — Customers' daily usage competes with wallets; the bank's own app is where payroll customers transact (C1, *contradicted for the core base*; T2 unverified).
- **P2 (sharpened)** — Releases break critical flows intermittently; regression capacity was 10 test cases per QA per sprint (Q1, D1).
- **P3 (sharpened)** — Security-sensitive flows (login/access) must not regress under tightening BCRA IT/security rules (Q3, B5).

**Method:** ten candidates generated with an AI assistant (classical-ML, generative and agentic options per pain), dedup pass, scoring, commodity check.

## 1. Ten candidates

| ID | Use case | Pain | Type |
|---|---|---|---|
| UC1 | Agentic E2E test generation: functional spec (YAML) → executable Gherkin feature, with human approval in the PR | P2 | Agentic |
| UC2 | Self-healing locators that absorb UI changes without code edits | P2 | Classical / rules |
| UC3 | Risk-based regression selection: rank flows to retest from code changes + defect history | P2 | Classical ML |
| UC4 | Synthetic monitoring of critical flows in production (read-only) with anomaly alerts | P2 | Classical ML |
| UC5 | App-review triage: classify store reviews into defect themes and map them to app flows | P1 | Generative |
| UC6 | Agentic discovery: record a manual tester's real flow and draft the functional YAML | P2 | Agentic |
| UC7 | BCRA compliance evidence pack: map test runs and logs to IT/security-risk requirements per release | P3 | Generative |
| UC8 | Auth-flow regression agent: generate negative and edge scenarios for login, access and session flows | P3 | Agentic |
| UC9 | Customer-facing assistant explaining app errors ("intentá en un rato") and next steps | P1 | Generative |
| UC10 | Outage prediction from app telemetry to warn before "try later" errors | P2 | Classical ML |

## 2. Dedup pass

- **Near-duplicate, consolidated:** UC6 → merged into **UC1** (discovery is the input step of the same spec → feature pipeline).
- **Partial overlap, flagged and resolved by me:** UC8 vs UC1 — UC8 reuses the UC1 pipeline but targets a different pain (P3) and a different scenario set (negative/security). **Kept separate.**
- **Survivors: 9** (UC1–UC5, UC7–UC10).

## 3. Scores (value × feasibility, 1–5)

| ID | Value | Value rationale | Feas. | Feasibility rationale (operational filter) | V×F |
|---|---|---|---|---|---|
| UC1 | 5 | Directly removes the 10-cases-per-sprint cap (D1) on every release. | 5 | Already running on real delivery with GitHub Copilot agents, contracts and PR review. | **25** |
| UC8 | 4 | Login breaks are the most visible failure (Q3) and sit under BCRA scope (B5). | 4 | Reuses the UC1 pipeline; needs approved test users and no real credentials. | **16** |
| UC4 | 4 | Catches intermittent failures users report (Q1) before many users hit them. | 4 | UX framework already measures production apps read-only. | **16** |
| UC2 | 3 | Lowers maintenance, but does not add new coverage. | 5 | Deterministic healing already in place (fallback 0% in 83 resolutions). | **15** |
| UC7 | 4 | Turns every release into audit evidence for BCRA IT/security-risk rules (B5). | 3 | Needs a reviewed mapping of the A 8401 requirements to tests; content not yet reviewed. | **12** |
| UC3 | 4 | Focuses limited regression time on risky flows. | 3 | Needs reliable defect and change history linked to flows. | **12** |
| UC5 | 3 | Adds customer voice, but reviews are few and mixed (audit note on Q1–Q3). | 4 | Public data, simple classification. | **12** |
| UC10 | 3 | Would anticipate outages. | **2** | QA team has no access to production telemetry; owned by operations. | 6 |
| UC9 | **2** | Does not fix the failure, only explains it; P1 was contradicted. | **2** | Customer-facing generative AI in a regulated bank: data, consent and approval hurdles. | 4 |

## 4. Top three by score and commodity check

*"Is this already commodity — multiple vendors, standardised, low switching cost?"*

| Rank | Candidate | Commodity? | Decision |
|---|---|---|---|
| 1 | UC1 — Agentic spec → feature generation | **Partly.** Generic AI test generation is sold by several vendors. Not commodity: contract-bound agents with no edit tool, YAML specs traced to stories, packaged-core frames/popups and bank human checkpoints. | **Keep** — position on the custom, governed layer. |
| 2 | UC8 — Auth-flow regression agent | **No.** Generic security scanners exist, but agent-generated functional auth scenarios inside the bank's own spec pipeline are not off the shelf. | **Keep** |
| 3 | UC4 — Synthetic production monitoring | **Yes.** Multiple vendors sell synthetic monitoring; standardised and low switching cost. | **Swap out** |
| 3 (swap-in) | UC2 — Self-healing locators (next by score) | **Yes.** Self-healing is a standard feature of commercial test tools. | **Skip** |
| 3 (swap-in) | **UC7 — BCRA compliance evidence pack** | **No.** Specific to Argentine BCRA rules and this bank's test evidence. | **Keep** (chosen over UC3/UC5 at equal score because it addresses P3, the other sharpened pain) |

## Top three

1. **UC1 — Agentic E2E test generation from functional specs** (V5 × F5)
2. **UC8 — Auth-flow regression agent** (V4 × F4)
3. **UC7 — BCRA compliance evidence pack per release** (V4 × F3)
