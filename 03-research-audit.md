---
case: Real engagement — Argentine provincial bank (QA test automation, new web/mobile apps + packaged core banking)
date: 2026-11-30
---

# Research audit — trust ledger

**Inputs:** `01-context-brief.md` (including the original Gemini/DIAL research output) + `02-primary-signal.md`.
**Tags:** **sourced** = the source exists and says this · **unverified** = no checkable source · **cut** = 404, bare domain, misattributed, outside the 18-month window, or the source says something else.

## Survival count

**24 claims in → 15 survived (9 sourced + 6 unverified, flagged) · 9 cut.**

## Tag table

### A. Original research output (Gemini via DIAL)

| # | Claim | Cited source | Tag | Reason |
|---|---|---|---|---|
| A1 | Provincial banks are moving to a hybrid multi-channel model | Deloitte, 2025-01-14 (homepage only) | **cut** | Bare domain, no article; outside the 18-month window. |
| A2 | Banks use payroll data for embedded instant lending | Paymentology, 2024-10-10 (homepage only) | **cut** | Bare domain; outside window; not specific to provincial banks. |
| A3 | Banks are raising cyber-resilience budgets | Grant Thornton AR, 2024-11-18 (homepage only) | **cut** | Bare domain; outside window. |
| A4 | Mercado Pago and Ualá yields force banks into merchant promotions | iProUP, 2024-08-15 (homepage only) | **cut** | Bare domain; outside window. |
| A5 | Cuenta DNI passed 9 million users | gba.gob.ar, 2024-09-20 (homepage only) | **cut** | Bare domain; outdated (2026 press reports >10 million). |
| A6 | MODO expanded across bank apps | El Cronista, 2024-07-12 (homepage only) | **cut** | Bare domain; outside window. |
| A7 | BCRA "A" 7724 regulates ethical deployment of AI/ML | BCRA, 2023-03-14 | **cut** | Misattributed: the norm sets IT and information-security risk-management requirements; no AI-ethics mandate found. |
| A8 | AAIP stepped up enforcement on biometric onboarding | AAIP, 2024-05-28 (homepage only) | **cut** | Bare domain; outside window. |
| A9 | BCRA open-banking rules compel banks to open APIs | BCRA, 2024-10-05 (homepage only) | **cut** | Bare domain; outside window; "compel" not shown. |

### B. Kept research claims (01-context-brief.md)

| # | Claim | Source | Tag | Note |
|---|---|---|---|---|
| B1 | $2.53 moved digitally per $1 in cash, second four-month period of 2026 (COELSA) | S1 iProUP, 2026-09-21 | **sourced** | |
| B2 | Banks and wallets compete as ecosystems through alliances | S1 iProUP, 2026-09-21 | **sourced** | |
| B3 | Mercado Pago, Cocos and Revolut are moving into banking in Argentina | S2 iProfesional, 2026-10-29 | **sourced** | |
| B4 | Mercado Pago has requested a banking licence | S2 (headline level only) | **unverified** | Not confirmed in the S2 text that was read; needs its own source. |
| B5 | BCRA IT/info-security risk rules updated — 3rd version, "A" 8401, in force 2026-02-06 | S3 BCRA texto ordenado | **sourced** | Content of the change not yet reviewed. |
| B6 | Bank revenue band US$0.5–1.5B | none | **unverified** | Estimate from 00-playground; not used in ROI. |

### C. Pain points (01) after triangulation

| # | Pain point | Sources | Tag | Triangulation |
|---|---|---|---|---|
| C1 | Deposits and daily usage are leaving for wallets/fintechs | S1 + S2 | **sourced** | Two independent outlets; re-rated **contradicted** for the core base in 02. |
| C2 | Releases must ship faster to keep up with fintechs | S2 only | **unverified** | Single source wearing two hats (competition + speed) → drops to unverified; the **sharpened** version (reliability of critical flows) rests on Q1 + D1. |
| C3 | Tightening BCRA rules raise the cost of each untested change | S3 | **unverified** | S3 proves the rule update; "raises the cost of each untested change" is our inference. |

### D. Primary signal (02-primary-signal.md)

| # | Claim | Source | Tag | Note |
|---|---|---|---|---|
| D1 | Baseline: 10 automated test cases per QA per 2-week sprint | Azure DevOps Boards (PI6 sprints 4–5) | **sourced** | Internal engagement data. |
| Q1 | "Otras te aparece un cartel diciendo q intentes en un rato" | Google Play, 2026-10-13 (screenshot) | **sourced** | Truncated review. |
| Q2 | "Antes era un poco lento" | Google Play, 2026-09-04 (screenshot) | **sourced** | Truncated review. |
| Q3 | "estoy teniendo problema para ingresar coloco usuario y contraseña corr…" | Google Play, 2026-09-07 (screenshot) | **sourced** | Truncated review. |
| T1 | Mercado Pago solves everyday payments; savings/credit only partially | Desk teardown | **unverified** | Not a hands-on walkthrough. |
| T2 | Wallets do not replace the payroll relationship; salaries stay in banks | Desk teardown | **unverified** | Load-bearing for the competitive gap. |

## Adversarial pass

Fresh-prompt critique, run in a separate session with a different model (Claude) from the one that produced the research (Gemini): *"Which of these claims would a skeptic call AI-generated filler, and why?"*

| Skeptic's critique | Reconciliation |
|---|---|
| A1–A9 read like generic consulting language with homepage links and dates that cannot be checked. | Agreed — all nine already **cut**. |
| A7 attributes AI-ethics rules to a cybersecurity norm. | Agreed — **cut** as misattributed. |
| C2 turns one fintech article into a "release speed" pain. | Agreed — downgraded to **unverified**; only the sharpened reliability version is carried forward. |
| Three app reviews are too few and partly positive to prove a pain. | Partly agreed — kept as **sourced** quotes, but used only to sharpen pains, never as volume evidence. |
| The Mercado Pago teardown is opinion, not observation. | Agreed — T1/T2 stay **unverified**. |

**Propagation:** A1–A9 are excluded from all later katas. Use cases (K 1.W.5) may only lean on B1–B3, B5, C1, D1, Q1–Q3; unverified items must keep their flag.

## Weakest claim kept

**T2 — "Wallets do not replace the payroll relationship; salaries stay in banks."** It anchors the competitive gap but comes from a desk teardown. **Confirm before exec review.**
