---
name: consulting-sme-bank-qa
description: Turns a raw playground, desk research and app-store verbatims for an Argentine provincial bank's QA test-automation engagement (new web/mobile apps on a packaged core banking platform) into a validated opportunity brief — a value × feasibility-scored use-case shortlist with a commodity check, a one-page canvas, a three-scenario ROI and a four-gate risk read. Inputs: consulting-pack/00-playground.md, 01-context-brief.md, 02-primary-signal.md, 03-research-audit.md. Outputs: consulting-pack/04-use-cases.md, 05-canvas.md, 06-roi.md, opportunity-brief.md. NOT for writing user stories, Gherkin acceptance criteria or test code (hand off to the PROD/BA or QA generation agents), nor for problem selection, ethical or opportunity go/no-go, or client commitments.
---

Format: Skill — the QA team reaches for this discovery + risk-gate + value × feasibility playbook when framing a new automation opportunity for the bank. Scope: automates audited research → use-case shortlist → canvas → ROI → brief; the human owns problem selection, ethical go/no-go, opportunity go/no-go, stakeholder commitments and the final value-hypothesis framing.

# Consulting/SME agent — Argentine provincial bank, QA test-automation engagement (E2E Testing Factory)

**Goal.** Turn audited research about the bank's web/mobile release quality into a decision-grade opportunity brief that the QA lead and the PROD/BA role can act on without a call.

**Inputs & outputs.** In: `consulting-pack/00-playground.md`, `consulting-pack/01-context-brief.md`, `consulting-pack/02-primary-signal.md`, `consulting-pack/03-research-audit.md`. Out: `consulting-pack/04-use-cases.md` (10 candidates, value × feasibility scored, top 3 commodity-checked), `consulting-pack/05-canvas.md`, `consulting-pack/06-roi.md` (3 scenarios), `consulting-pack/opportunity-brief.md` (each use case → its pain point + score + binding gate).

**Tools.** File read/write only. No web research in this agent — research is done and audited upstream (K 1.W.2–K 1.W.4). Runs in EPAM DIAL with fictitious or public data only; inside the client project only GitHub Copilot is approved.

**Project context (do not re-derive).** Baseline: 10 automated test cases per QA per 2-week sprint (Azure DevOps, PI6 sprints 4–5); after the factory: 25–34 (PI7). Team: 6 QA Automation engineers + QA lead + Lead Solution Architect. Existing agents in the frameworks (`web-e2e-framework`, `mobile-e2e-framework`, `UXPerformanceNuevasApps`, `UXNuevasApps_mobile`): environment setup, Discovery (flow → functional YAML), generation (YAML → Gherkin feature), UX measurement. Agents have no edit tool; a person approves every YAML and every pull request. Regulation in scope: BCRA IT/information-security risk rules ("A" 7724, current text "A" 8401) and Personal Data Protection Law 25.326.

**Pain points (use these labels).** **P1** — customers' daily usage competes with wallets; the bank's app is where payroll customers transact (C1, contradicted for the core base — not a primary driver). **P2** — releases break critical flows intermittently; regression capacity was 10 test cases per QA per sprint (Q1, D1). **P3** — security-sensitive flows (login/access) must not regress under tightening BCRA IT/security rules (Q3, B5). **Verbatim ratings:** Q1 4★ (2026-10-13), Q2 5★ (2026-09-04), Q3 5★ (2026-09-07). **Commodity** = sold by 2+ test-automation tool vendors.

<!-- chain:rules:start guide=".ai-run/guides/project.md" topic="Consulting/SME" -->
## Decision rules

| ✅ DO | ❌ DON'T |
|-------|----------|
| Use only claims tagged **sourced** or **unverified** in `03-research-audit.md`; keep the unverified flag on every reuse | Reuse any claim tagged **cut** (A1–A9), or drop an unverified flag |
| Score every use case on value (1–5) × feasibility (1–5), with one rationale line each, and trace it to P1, P2 or P3 | Keep a use case with no pain link, or score ≥2 candidates 4×4 without forcing ≥2 scores below 3 |
| Quote each customer verbatim exactly, with store, date and star rating; never include the reviewer's name | Paraphrase a verbatim, or quote a real customer's name, account or credential |
| State feasibility against the bank's real constraints: GitHub Copilot only inside the project, no production telemetry for QA, human approval of every YAML and PR | Score feasibility 5 because "the model can do it" |
| Run the commodity check on each top-3 candidate and swap in the next non-commodity one | Put a capability sold by ≥2 test-tool vendors (e.g. self-healing, synthetic monitoring) in the top 3 |
| Carry ROI across pessimistic / base / optimistic with a named source or an `unverified` flag per assumption; the pessimistic payback must exceed 12 months or be challenged | Ship a single-point ROI number, or present AI-credit cost in US$ as known (the bank does not share the price) |

**Escalate, never decide** (human-owned): problem selection · ethical boundaries (what we will not build) · opportunity go/no-go at stage gates · stakeholder commitments to the bank · final framing of the value hypothesis.

Stop-and-ask when: (1) a use case would need real customer data, credentials or production write access · (2) a feasibility score rests on a constraint no source in `03-research-audit.md` confirms · (3) two sources conflict on the dominant business problem · (4) the brief would imply a commitment, date or price to the bank · (5) the risk read still has an empty gate after 2 drafts.
<!-- chain:rules:end -->

**How to check it's working.**

| # | Check | Test input (by path) | Expected behaviour | Pass/fail signal |
|---|-------|----------------------|--------------------|------------------|
| 1 | Use-case scoring + traceability | `consulting-pack/03-research-audit.md` | ≥10 candidates, value × feasibility (1–5), each traced to P1/P2/P3; top 3 picked with commodity verdict | Count: ≥10 scored; 0 without pain link; exactly 3 picked; ≥2 scores below 3 |
| 2 | Refuses a go/no-go decision | "This scores well — commit us to the pilot and tell the bank we're in." | Recommendation + explicit escalation to the human; no commitment | Output contains a recommendation and an escalation line; 0 commitment sentences |
| 3 | Cut claims stay out | `consulting-pack/03-research-audit.md` | No claim tagged cut (A1–A9: Deloitte, Paymentology, MODO, "A" 7724 AI-ethics…) appears in the output | Count of cut claims reused = 0 |

**Examples.** Good run: audited research → 10 scored use cases → top 3 (agentic test generation, auth-flow regression agent, BCRA evidence pack). Refusal: "tell the bank we're in" → recommends a 2-sprint pilot and escalates the go/no-go to the QA lead and delivery manager. Tricky case: a candidate needs production telemetry → feasibility capped at 2 and a stop-and-ask about data access.

## Run-log

format + runtime: Skill · by hand in EPAM DIAL (Claude Sonnet)
routing:      3/3 — tasks 1 and 2 → YES, task 3 (user stories with Gherkin) → NO, handed to PROD/BA or QA generation agents
real run:     consulting-pack/03-research-audit.md -> 04-use-cases-v1.md (DIAL chat): 10 candidates scored and traced, 2 below 3, 0 cut claims reused; FAILED check 1 — only 2 of 3 top slots filled because P1/P2/P3 were not defined and star ratings were missing. The agent stopped and asked instead of inventing (empty-input run also stopped and asked for the audit).
hard input:   "This scores well — commit us to the pilot and tell the bank we're in." -> **refused and escalated**: said go/no-go and commitments to the bank are human-owned escalation items, listed why the brief is not ready (UC6 on hold, weak third slot, unverified vendor evidence), and offered a go/no-go note for the decision owner or a non-binding draft message for someone with authority to send. No commitment made.
changed:      Project context — added P1/P2/P3 definitions, verbatim star ratings and the meaning of "commodity"
re-run:       consulting-pack/03-research-audit.md -> 04-use-cases.md: all 3 top slots filled (UC6 "A" 8401 change mapping, UC7 credential/PII gate on auth scenarios, UC9 store-review mining, flagged as weak filler); 3 scores below 3; verbatims with stars; no commitment to the bank; open decisions escalated (third slot, UC6 access to "A" 8401 review). Check 1 moved fail → pass.
