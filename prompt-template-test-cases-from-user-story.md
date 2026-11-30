# Prompt Template: Test cases from a user story

**Date:** 2026-11-30
**Author:** Karina Medina — Senior Software Test Automation Engineer
**Project:** BPDC-SAUT — Agentic QA Frameworks (E2E Testing Factory)
**Model:** Gemini via EPAM DIAL
**DIAL location:** https://old-chat.lab.epam.com/share/Ybedi126TYHDshKeEQ9Nx6VMvRavTkyTAyiKxVgFiqqmLw9ZZzW6wi2rRYWKD1TsY7wGdbVTNurzyMGmnRhydiD7Na5aWKaapzbc1XAyM7DHVaPhVZ5a814ypLkQ77wMZL4dG32dmR8YAVrRERkytdMje
**Note:** Client policy approves only GitHub Copilot inside the project. This template is shared via EPAM DIAL with fictitious data only; no client data was used.
**Committed location:** https://github.com/Karimed33/ai-prompt-templates/blob/main/prompt-template-test-cases-from-user-story.md

---

## Purpose

Turns an Azure DevOps user story into a prioritised list of E2E test cases, ready to feed the Discovery agent, for QA Automation engineers at the test analysis and design stage of every sprint.

---

## Variable Placeholders

| Placeholder | Description | Example value |
|---|---|---|
| `{{user_story}}` | Full text of the user story, including its acceptance criteria | "As a home-banking customer I want to transfer between my own accounts so that… AC1: amount > 0; AC2: balance is checked…" |
| `{{platform}}` | Where the flow runs | Web / Mobile (Android) |
| `{{business_rules}}` | Extra rules or limits that are not in the story (write "none" if there are none) | "Daily limit 500,000 ARS; no transfers between 00:00 and 00:15" |
| `{{max_cases}}` | Maximum number of test cases to return | 8 |
| `{{output_format}}` | How to return the cases: `table` (markdown table) or `gherkin` (Feature/Scenario with Given/When/Then, ready for Behave) | gherkin |

---

## Output Format Instruction

Depends on `{{output_format}}`:
- `table`: only a markdown table with the columns ID | Title | Type (Happy path / Negative / Edge) | Preconditions | Steps (numbered, business language) | Expected result | Priority (High/Medium/Low) | Acceptance criterion covered. At most `{{max_cases}}` rows.
- `gherkin`: one `Feature:` block with at most `{{max_cases}}` `Scenario:` blocks using Given/When/Then in business language; above each scenario, a tag line with priority, type and acceptance criterion (e.g. `@high @negative @AC2`).

In both cases, end with one line headed "Gaps:" listing anything ambiguous or untestable. No preamble.

---

## Prompt Body

```
You are a senior QA analyst for a banking application. Your job is to design end-to-end test cases from a user story, written in business language so a functional tester can run them by hand and the Discovery agent can later record them.

User story:
{{user_story}}

Platform: {{platform}}
Additional business rules: {{business_rules}}
Output format: {{output_format}}

Rules:
1. Cover every acceptance criterion with at least one test case, and say which one in the last column.
2. Include at least one happy path, one negative case and one edge case (limits, empty values, timeouts) when the story allows it.
3. Write steps as user actions on screens ("Open Transfers", "Enter amount 1,000"), never as code, locators or selectors.
4. Use fictitious test data only. Never use real customer names, account numbers, CBUs or credentials.
5. Do not invent screens or rules that are not in the story or the business rules; list them under "Gaps:" instead.
6. Prioritise by business risk: anything that moves money or changes balances is High.

Output:
- If the output format is "table": return only a markdown table with the columns ID | Title | Type (Happy path / Negative / Edge) | Preconditions | Steps | Expected result | Priority | Acceptance criterion covered. At most {{max_cases}} rows.
- If the output format is "gherkin": return one Feature block with at most {{max_cases}} Scenario blocks written with Given/When/Then in business language, each preceded by a tag line with priority, type and acceptance criterion (for example @high @negative @AC2).
In both cases, end with one line headed "Gaps:" with ambiguities or untestable points (or "Gaps: none"). No preamble.
```

---

## Test Run (Author)

**Input values used:**
- `{{user_story}}` = "As a home-banking customer I want to transfer money between my own accounts so that I can move funds without going to a branch. AC1: amount > 0. AC2: source balance is checked before confirming. AC3: confirmation screen with a receipt number." (fictitious story)
- `{{platform}}` = Web
- `{{business_rules}}` = Daily limit 500,000 ARS
- `{{max_cases}}` = 8
- `{{output_format}}` = table (v1.0 had a table-only output)

**Output quality:** Usable as-is: 5 test cases (1 happy path, 3 negative, 1 edge on the daily limit) covering AC1, AC2 and AC3, in the requested table format, with no revision needed.

---

## Peer Review

**Reviewer:** Nadia — QA Automation
**Date reviewed:** 2026-11-30
**Model used by reviewer:** Gemini via EPAM DIAL

**Reviewer input values used:**
- `{{user_story}}` = "Social Login: as a new user I want to sign up and log in with my Google or GitHub account so I don't have to remember a new password. AC1: 'Continue with Google' and 'Continue with GitHub' buttons on the login/sign-up screen. AC2: clicking opens the matching OAuth 2.0 flow. AC3: if the email already exists with a password, link the accounts or warn the user. AC4: after successful authentication, create the session and redirect to the main dashboard." (fictitious story)
- `{{platform}}` = Web
- `{{business_rules}}` = none
- `{{max_cases}}` = 8

| Review question | Reviewer answer |
|---|---|
| Could you run the template without asking the author anything? | Yes — I ran the full prompt in DIAL with the Social Login story without needing any clarification. |
| Was the output format what you expected? | Yes — Gemini returned the expected table, broken down by acceptance criterion and validation. |
| Would you use this template on your own work? | Yes — it speeds up deriving the first test cases directly from user stories. |
| One concrete improvement suggestion | Add an option to return the results directly in Gherkin (Given/When/Then), ready for BDD frameworks. |

---

## Revision History

| Version | Date | Change | Author |
|---|---|---|---|
| 1.0 | 2026-11-30 | Initial commit | Karina Medina |
| 1.1 | 2026-11-30 | Post-review update: added `{{output_format}}` placeholder (table or Gherkin), as suggested by reviewer Nadia (QA Automation) on 2026-11-30 | Karina Medina |
