---
case: Real engagement — Argentine provincial bank (QA test automation, new web/mobile apps + packaged core banking)
date: 2026-11-30
use_case: UC1 — Agentic E2E test generation from functional specs (05-canvas.md)
---

# ROI sketch — UC1, three scenarios

**What "value" means here:** extra regression capacity — automated test cases the team now produces that would otherwise need more QA hours (cost avoided). It is not cash saved unless hiring or overtime is avoided. All amounts in US$; monthly = 2 sprints; team = 6 QA Automation engineers.

## Assumptions (source or flag)

| Driver | Pessimistic | Base | Optimistic | Source |
|---|---|---|---|---|
| Baseline test cases per QA per sprint | 10 | 10 | 10 | Azure DevOps Boards, PI6 sprints 4–5 (sourced, internal) |
| Test cases per QA per sprint with UC1 | 13 | 25 | 34 | Base/optimistic: Azure DevOps PI7 range 25–34 (sourced, internal). Pessimistic: **unverified** — low-adoption case |
| → Extra test cases per QA per sprint | 3 | 15 | 24 | Derived |
| Hours per test case without AI | 5.6 | 5.6 | 5.6 | Team task estimate: 1.3 h analysis + 3.3 h development + 1 h report analysis (internal estimate, **unverified** externally) |
| Blended QA cost per hour | 35 | 35 | 35 | **unverified — confirm before exec review** (no rate card used) |
| Build effort (one-off, hours) | 1,920 | 1,440 | 960 | **unverified** — team estimate of framework build |
| Training per person (one-off, hours) | 16 | 8 | 4 | **unverified** |
| Framework maintenance (hours per month) | 80 | 40 | 20 | **unverified** |
| AI run cost (per month) | 800 | 200 | 0 | **unverified** — GitHub Copilot AI Credits are paid by the client (5,000/month assigned, 20 used in Nov 2026 per the bank's usage report); no US$ price is shared, so a range is assumed |

## Cost lines

| Cost line | Type | Pessimistic | Base | Optimistic |
|---|---|---|---|---|
| Build (effort × rate) | one-off | 67,200 | 50,400 | 33,600 |
| Change management (6 people × training × rate) | one-off | 3,360 | 1,680 | 840 |
| **Total one-off** | | **70,560** | **52,080** | **34,440** |
| Inference / AI credits | monthly | 800 | 200 | 0 |
| Monitoring and maintenance (hours × rate) | monthly | 2,800 | 1,400 | 700 |
| **Total monthly run** | | **3,600** | **1,600** | **700** |

## Value lines

| Value line | Pessimistic | Base | Optimistic |
|---|---|---|---|
| Time saved — extra capacity (extra TC × 5.6 h × 6 QA × 2 sprints × rate), per month | 7,056 | 35,280 | 56,448 |
| Risk avoided — fewer escaped defects in login/transfer flows | not quantified (**unverified**) | not quantified | not quantified |
| Revenue | n/a — internal QA capability | n/a | n/a |
| **Total monthly value** | **7,056** | **35,280** | **56,448** |

## Result

| | Pessimistic | Base | Optimistic |
|---|---|---|---|
| Net monthly value (value − run cost) | 3,456 | 33,680 | 55,748 |
| **Payback period** (months until cumulative value > cumulative cost) | **≈ 21 months** | **≈ 2 months** | **≈ 1 month** |

Payback = total one-off ÷ net monthly value, rounded up.

## Top two sensitivity drivers (each moved ±20%, base case)

| Driver | −20% | +20% | Payback range | Effect |
|---|---|---|---|---|
| **Extra test cases per QA per sprint** (adoption) | 12 | 18 | 2.0 → 1.3 months | **Largest** |
| **Hours per test case without AI** | 4.5 | 6.7 | 2.0 → 1.3 months | **Largest (tied)** |
| Build effort | 1,152 h | 1,728 h | 1.2 → 1.8 months | Third |
| Blended rate | 28 | 42 | ≈ 1.5 months both ways | Almost none — moves cost and value together |

**Reading:** the bet depends on adoption (how many extra test cases each QA really produces) and on the true cost of a hand-built test case. The pessimistic case — adoption stuck at 13 test cases per sprint — takes almost two years to pay back, so adoption is the number to track monthly.
