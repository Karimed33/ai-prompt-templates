---
case: Real engagement — Argentine provincial bank (QA test automation, new web/mobile apps + packaged core banking)
date: 2026-11-30
---

# Context brief — mid-size Argentine provincial bank

**Playground (from 00-playground.md)**
1. Industry: retail and commercial banking — mid-size provincial bank running a packaged core banking platform plus new web and mobile banking apps.
2. Region: Argentina, single-province footprint with a statewide branch network.
3. Revenue band: mid-size, est. US$0.5–1.5B annual revenue (unverified).
4. Regulatory pressure: BCRA Communication "A" 7724 (IT and information-security risk management) and Personal Data Protection Law 25.326.
5. Dominant business problem: test automation throughput capped at 10 automated test cases per QA per 2-week sprint, so regression coverage lagged every web/mobile release.

**Method:** one research query (Gemini via EPAM DIAL, web search), then source check. The first output cited homepages only and mostly pre-June-2025 dates, so those claims were dropped; three dated sources from the last 18 months were kept and opened.

## Market trends
- Everyday money movement has shifted from cash and branches to apps: in the second four-month period of 2026, $2.53 moved digitally between banks and wallets for every $1 in cash (COELSA data). [S1]
- Competition is now between financial ecosystems — banks and wallets form alliances to be the customer's daily interface. [S1]

## Competitive moves
- Mercado Pago, Cocos and Revolut are moving into the core banking business in Argentina (Mercado Pago with a banking licence request, Revolut entering the market). [S2]

## Regulatory shifts
- BCRA's consolidated rules "Minimum requirements for the management and control of technology and information-security risks" (origin: "A" 7724) were updated again — 3rd version via Communication "A" 8401, in force from 06/02/2026. [S3]

## Three strategic pain points
1. **Deposits and daily usage are leaving for wallets and fintechs**, so the bank's app is where it wins or loses customers. — S1, S2
2. **Digital releases must ship faster to keep up with fintech feature speed**, but slow regression testing caps release pace. — S2 (market pressure) + our engagement data (10 test cases per QA per sprint). Single-source risk: competitive pressure rests on S2 only.
3. **Every release must stay compliant with tightening BCRA IT/security-risk rules**, which raises the cost of each untested change. — S3

## Sources
| # | Domain | Publication | Title | Date | URL |
|---|---|---|---|---|---|
| S1 | Market | iProUP | Bancos y billeteras arman alianzas y crean ecosistemas para quedarse con los usuarios | 2026-09-21 | https://www.iproup.com/finanzas/71535-bancos-billeteras-alianzas-ecosistemas-financieros-usuarios-argentina-septiembre-2026 |
| S2 | Competitive | iProfesional | Así es como 3 gigantes fintech se meten de lleno en el negocio de los bancos en Argentina | 2026-10-29 | https://www.iprofesional.com/negocios/467852-3-gigantes-fintech-se-meten-en-el-negocio-de-los-bancos-en-argentina |
| S3 | Regulatory | BCRA | Requisitos mínimos para la gestión y control de los riesgos de tecnología y seguridad de la información — texto ordenado, versión 3a, Com. "A" 8401 | 2026-02-06 | https://www.bcra.gob.ar/archivos/Pdfs/Texord/t-rmgcti.pdf |
