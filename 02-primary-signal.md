---
case: Real engagement — Argentine provincial bank (QA test automation, new web/mobile apps + packaged core banking)
date: 2026-11-30
---

# Primary signal — provincial bank's mobile banking app

**Input:** the three strategic pain points from `01-context-brief.md`.
**Source limitation:** public Google Play reviews of the bank's own mobile app (rating 4.0 from 50,269 ratings, captured 2026-11-30). Reviews are short and shown truncated ("…"); quotes below are exact up to the truncation. Reviewer names omitted.

## 1. Three verbatims

| # | Exact quote | Source |
|---|---|---|
| Q1 | "La utilizo algunas veces. Normalmente funciona bien y es clara. Otras te aparece un cartel diciendo q intentes en un rato p…" | Google Play review, 4★, 2026-10-13 |
| Q2 | "Excelente funcionamiento del homebanking, se puede usar siempre sin inconvenientes. Antes era un poco lento e…" | Google Play review, 5★, 2026-09-04 |
| Q3 | "es una buena app hace mucho que la uso,pero estoy teniendo problema para ingresar coloco usuario y contraseña corr…" | Google Play review, 5★, 2026-09-07 |

**Clustering (themes, exact quote kept):**
- **Intermittent availability** — "Otras te aparece un cartel diciendo q intentes en un rato" (Q1) → candidate pain: critical flows fail intermittently.
- **Login breaks for loyal users** — "estoy teniendo problema para ingresar coloco usuario y contraseña corr…" (Q3) → candidate pain: authentication flow regressions.
- **Perceived improvement** — "Antes era un poco lento" (Q2) → candidate pain: none; recent releases improved speed.

## 2. Competitor teardown — Mercado Pago (wallet)

**Limitation:** desk teardown from public product knowledge, not a timed hands-on walkthrough (time constraint). Treat as weaker evidence.

| Area | Status for a provincial-bank customer | Note |
|---|---|---|
| Everyday payments (QR, transfers, top-ups) | **Solved** | Fast, single app, used daily for small payments. |
| Savings and credit | **Partial** | Remunerated balance and consumer credit, but not the full bank product range. |
| Payroll account for public-sector employees, branch support, provincial programmes | **Unsolved** | Salaries are still paid into bank accounts; wallets do not replace the payroll relationship. |

**Gap it leaves:** the bank keeps the payroll relationship, so its own app is where salary customers transact first — if that app fails, the wallet is one tap away.

## 3. Pain points re-rated

| Pain point (from 01-context-brief.md) | Rating | What moved it |
|---|---|---|
| 1. Deposits and daily usage are leaving for wallets and fintechs | **Contradicted** (for the core base) | Long-time users are satisfied with the app (Q2, Q3: "hace mucho que la uso"); the teardown shows payroll stays with the bank. Loss is driven by wallet convenience, not by app rejection. |
| 2. Digital releases must ship faster to keep up with fintechs | **Sharpened** | Users do not ask for more features; they report reliability: "Otras te aparece un cartel diciendo q intentes en un rato" (Q1). The pain is releasing without breaking critical flows, not raw speed. |
| 3. Every release must stay compliant with tightening BCRA IT/security rules | **Sharpened** | Security-sensitive flows are where users notice breaks: login fails with correct credentials (Q3). Regression coverage must prioritise authentication and access flows. |
