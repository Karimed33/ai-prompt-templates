# Prompt Template: Test cases from a user story

**Date:** 2026-11-30
**Author:** [Tu nombre — Senior Software Test Automation Engineer]
**Project:** BPDC-SAUT — Agentic QA Frameworks (E2E Testing Factory)
**Model:** Gemini via EPAM DIAL ([pegar nombre exacto del modelo Gemini que elegiste])
**DIAL location:** https://old-chat.lab.epam.com/share/Ybedi126TYHDshKeEQ9Nx6VMvRavTkyTAyiKxVgFiqqmLw9ZZzW6wi2rRYWKD1TsY7wGdbVTNurzyMGmnRhydiD7Na5aWKaapzbc1XAyM7DHVaPhVZ5a814ypLkQ77wMZL4dG32dmR8YAVrRERkytdMje
**Note:** Client policy approves only GitHub Copilot inside the project. This template is shared via EPAM DIAL with fictitious data only; no client data was used.
**Committed location:** [repo]/.github/prompts/prompt-template-test-cases-from-user-story.md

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

---

## Output Format Instruction

Return only a markdown table with the columns: ID | Title | Type (Happy path / Negative / Edge) | Preconditions | Steps (numbered, business language) | Expected result | Priority (High/Medium/Low) | Acceptance criterion covered. At most `{{max_cases}}` rows. After the table, one line headed "Gaps:" listing anything in the story that is ambiguous or untestable. No preamble, no code.

---

## Prompt Body

```
You are a senior QA analyst for a banking application. Your job is to design end-to-end test cases from a user story, written in business language so a functional tester can run them by hand and the Discovery agent can later record them.

User story:
{{user_story}}

Platform: {{platform}}
Additional business rules: {{business_rules}}

Rules:
1. Cover every acceptance criterion with at least one test case, and say which one in the last column.
2. Include at least one happy path, one negative case and one edge case (limits, empty values, timeouts) when the story allows it.
3. Write steps as user actions on screens ("Open Transfers", "Enter amount 1,000"), never as code, locators or selectors.
4. Use fictitious test data only. Never use real customer names, account numbers, CBUs or credentials.
5. Do not invent screens or rules that are not in the story or the business rules; list them under "Gaps:" instead.
6. Prioritise by business risk: anything that moves money or changes balances is High.

Return only a markdown table with the columns: ID | Title | Type (Happy path / Negative / Edge) | Preconditions | Steps | Expected result | Priority | Acceptance criterion covered. At most {{max_cases}} rows. After the table, one line headed "Gaps:" with ambiguities or untestable points (or "Gaps: none"). No preamble.
```

---

## Test Run (Author)

**Input values used:**
- `{{user_story}}` = "As a home-banking customer I want to transfer money between my own accounts so that I can move funds without going to a branch. AC1: amount > 0. AC2: source balance is checked before confirming. AC3: confirmation screen with a receipt number." (fictitious story)
- `{{platform}}` = Web
- `{{business_rules}}` = Daily limit 500,000 ARS
- `{{max_cases}}` = 8

**Output quality:** Usable as-is: 5 test cases (1 happy path, 3 negative, 1 edge on the daily limit) covering AC1, AC2 and AC3, in the requested table format, with no revision needed.

---

## Peer Review

**Reviewer:** [Nombre — Rol]
**Date reviewed:** YYYY-MM-DD
**Model used by reviewer:** [mismo modelo Gemini via EPAM DIAL]

**Reviewer input values used:**
- `{{user_story}}` = [valor del revisor]
- `{{platform}}` = [valor del revisor]
- `{{business_rules}}` = [valor del revisor]
- `{{max_cases}}` = [valor del revisor]

| Review question | Reviewer answer |
|---|---|
| Could you run the template without asking the author anything? | Yes / No — [one sentence] |
| Was the output format what you expected? | Yes / No — [one sentence] |
| Would you use this template on your own work? | Yes / No — [one sentence] |
| One concrete improvement suggestion | [One sentence] |

---

## Revision History

| Version | Date | Change | Author |
|---|---|---|---|
| 1.0 | 2026-11-30 | Initial commit | [Tu nombre] |
| 1.1 | YYYY-MM-DD | Post-review update — reviewed by [Revisor] | [Tu nombre] |
