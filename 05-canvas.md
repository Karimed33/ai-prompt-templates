---
case: Real engagement — Argentine provincial bank (QA test automation, new web/mobile apps + packaged core banking)
date: 2026-11-30
use_case: UC1 — Agentic E2E test generation from functional specs (from 04-use-cases.md, V5 × F5)
---

# Opportunity canvas — UC1: Agentic E2E test generation from functional specs

| Cell | Content |
|---|---|
| **Problem** | "Every time the app changes, our regression tests can't keep up, so users find broken login and 'try again later' errors before we do." — the bank automated only 10 test cases per QA per 2-week sprint (D1), and users report intermittent failures (Q1) and login breaks (Q3). |
| **Users** | **Primary:** the bank's QA Automation team (6 engineers) testing the new web and mobile banking apps and the packaged core platform. **Sub-segments:** (a) functional/manual testers who know the business flows but do not code; (b) automation engineers who review and run the generated tests; (c) QA lead who approves releases. |
| **Value** | Raises automated regression capacity from 10 to **≥25 test cases per QA per 2-week sprint** within 2 sprints, so critical flows (login, transfers) are retested on every web/mobile release. Falsified if the PI7 average stays below 20. |
| **Assumptions** | **A1.** ≥80% of generated Gherkin features pass PR review with no manual code edits (feature identical to its approved YAML). **A2.** ≥2 of 3 functional testers with no coding background produce an approved YAML for a standard flow in ≤1 working day after one guided session. **A3.** Locator healing falls back to manual review in <10% of resolutions across ≥2 consecutive releases, so maintenance does not consume the capacity gain. |
| **Solution** | A tester runs a guided Discovery session on the real flow; an agent records it and drafts a functional YAML traced to the Azure DevOps story; a person approves the YAML; a generation agent turns it into an executable Gherkin feature mapped to the framework's existing steps; the feature is reviewed in the pull request and runs in the pipeline. Agents cannot edit code or open secrets, and any risky financial action needs human confirmation. |

## Critique pass (fresh prompt: "What are the 3 weakest cells in this canvas and why?")

| Weak cell in draft v1 | Why it was weak | Rewrite (above) |
|---|---|---|
| Value: "makes test automation much faster" | A wish, not falsifiable. | "10 → ≥25 test cases per QA per sprint within 2 sprints; falsified if PI7 average < 20." |
| Assumptions: "testers will like using the agents" | Platitude, no number. | A2 with a person count and a time limit. |
| Problem: "QA is a bottleneck" | Internal jargon, not customer language, no evidence. | Problem stated in the team's words and tied to D1, Q1, Q3. |
