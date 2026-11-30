# Maturity Gap Analysis

**Date:** 2026-11-30
**Author:** Karina Medina — Senior Software Test Automation Engineer (AI Champion)
**Project:** BPDC-SAUT — Agentic QA Frameworks / E2E Testing Factory (QA Automation Team, 8 people)
**Committed location:** https://github.com/Karimed33/ai-prompt-templates/blob/main/maturity-gap-analysis.md

---

## Scorecard

| Dimension | Level (L1 / L2 / L3) | Score (1.0 / 2.0 / 3.0) | Evidence (2–3 sentences) |
|---|---|---|---|
| AI Capabilities | L3 | 3.0 | Agents handle defined sub-tasks on every delivery: the Discovery agent records the real flow and writes the functional YAML, the generation agent produces the feature from that YAML, and the setup agent prepares the environment once per sprint. 100% of features are generated from YAML (never hand-written) and 62.9% of the team's total effort is AI-assisted, measured per SDLC stage. A person still starts every run and approves risky actions, by design. |
| Reusability | L2 | 2.0 | Agents, skills and prompts are versioned as contracts in `.github/` of four repositories (web, mobile, UX web, UX mobile) and every QA uses the same ones; a contract test checks agents against the code on every change. There is no automatic improvement loop that updates agents or prompts from results, and reusable prompts outside the frameworks (like the Kata 2 template) live in a personal repo, not a team location. Rated L2 rather than L3 because the "auto improvement loops" part of L3 is not met. |
| AI Champions | L2 | 2.0 | Two designated AI Champions: Karina Medina (QA Automation) and Christian Oviedo (Lead Solution Architect). The QA lead, the program/delivery managers and the functional testers the factory is built for have no Champion of their own, and there is no Champions network beyond the team. |
| Performance Tracking | L2 | 2.0 | Throughput is measured in Azure DevOps Boards (10 → 25–34 test cases per QA per sprint, PI6 vs PI7) and quality in Azure Pipelines (85% of 270 E2E Web scenarios green, 90.43% coverage). AI cost is tracked in GitHub Copilot AI Credits from the bank's usage report (5,000/month assigned), but per user, not per test case. Cycle time (1–2 days → 2–3 test cases/day) and hours saved (113 h per QA per sprint) are team estimates, and there is no regular review cadence — so not L3. |
| DAU | L2 | 2.0 | 8 of 8 team members (100%) reported daily AI use in a team survey answered by everyone in November 2026 (GitHub Copilot: 8, Microsoft 365 Copilot: 5). The figure comes from one point-in-time survey, not from continuous tool telemetry, so sustained daily use above 80% is not yet proven; scored L2 after peer review (was L3 in v1.0). |
| **Average** | | **2.2** (11.0 ÷ 5) | |
| **Overall Level** | **L2** | | L1 = 1.0–1.9 / L2 = 2.0–2.9 / L3 = 3.0 |

---

## Gap Analysis

All gaps found: Performance Tracking (estimates instead of measurements, no review cadence), AI Champions (only 2, no coverage of non-automation roles), Reusability (no improvement loop, prompts outside the frameworks not in a team location), DAU (survey-based, no continuous telemetry; can be closed with the bank's daily GitHub Copilot usage report as part of Step 1). The two most damaging for delivery are below.

### Gap 1

**Dimension:** Performance Tracking
**Current level:** L2
**Why this gap is most damaging:** Our two strongest impact numbers (cycle time and hours saved) are estimates, so the client and the L2/L3 validation cannot verify the factory's value, which blocks funding and scaling it to other teams.
**Root cause:** Azure DevOps work items do not record when AI-assisted work starts and ends per test case, and no recurring meeting owns reviewing metrics and AI cost, so the numbers are only assembled by hand when a milestone asks for them.

---

### Gap 2

**Dimension:** AI Champions
**Current level:** L2
**Why this gap is most damaging:** The factory exists so functional testers can automate from business knowledge, but all agent know-how sits with two people, so when they are unavailable adoption and fixes stop (AP-3: Individual Hero, Team Zero).
**Root cause:** The Champion role was assigned informally to the two people who built the factory, with no mandate to name a Champion per core role (QA lead, functional testing, delivery) and no time allocated for them to coach others.

---

## 30-Day Improvement Plan

### Step 1 — addresses Gap 1

| Field | Value |
|---|---|
| **Action** | Add two fields to the "Automation QA" test-case work items in Azure DevOps ("AI-assisted: Yes/No" and the date the QA started the case, closed date already exists), create an Azure DevOps dashboard "AI Flow Time" showing cycle time per test case, throughput and AI Credits used, and hold a first 30-minute monthly AI metrics review with minutes committed to the team repo. |
| **Owner** | Karina Medina |
| **Timeline** | 2026-12-23 |
| **Success metric** | The "AI Flow Time" dashboard shows measured cycle time for 100% of test cases closed in the December sprint, and 1 review minutes file is committed to the repo by 2026-12-23. |

---

### Step 2 — addresses Gap 2

| Field | Value |
|---|---|
| **Action** | Name one AI Champion for each core role not yet covered (QA lead, functional testing, delivery management), publish the Champions list with names and roles in the team repo, and have each new Champion run the full Discovery → YAML → feature flow on one real test case, coached by Christian Oviedo. |
| **Owner** | Christian Oviedo |
| **Timeline** | 2026-12-29 |
| **Success metric** | Champions list committed with ≥5 named Champions covering ≥4 roles, and ≥2 of the new Champions have each generated and run 1 feature from a YAML without hands-on help, recorded in the decision log. |

---

## Peer Review

**Reviewer:** Nadia Ocampos — Senior QA Automation Engineer
**Date reviewed:** 2026-11-30

| Review question | Reviewer answer |
|---|---|
| Is the evidence for each dimension specific and observable — not aspirational? | Most of the evidence is concrete and observable in tools, repos, and metrics, except for DAU, which relies on a single point-in-time survey rather than ongoing telemetry. |
| Which score do you challenge, and why? | I challenge DAU (currently 3.0 / L3) and propose 2.0 / L2, because a one-off November survey shows daily usage at that moment but does not prove sustained, continuous daily adoption through tool telemetry. |
| Is each root cause a structural/behavioural cause — not a symptom? | Yes — missing work-item cycle timestamps, no recurring metrics review cadence, informal Champion assignment, and lack of dedicated coaching time are structural and behavioural causes rather than surface symptoms. |
| Are the success metrics measurable without asking the author? | Yes — anyone can verify the "AI Flow Time" dashboard data, the committed review minutes file, the Champions list in the repo, and the decision log entries independently. |
| Would you sign off on this plan as a teammate? | Yes — the gaps are honest, well-prioritized for delivery, and the 30-day actions are practical and testable. |

---

## Revision History

| Version | Date | Change | Author |
|---|---|---|---|
| 1.0 | 2026-11-30 | Initial commit | Karina Medina |
| 1.1 | 2026-11-30 | Post-review update after review by Nadia Ocampos (2026-11-30): DAU changed from L3 (3.0) to L2 (2.0) as challenged by the reviewer; average 2.4 → 2.2; overall level unchanged (L2). | Karina Medina |
