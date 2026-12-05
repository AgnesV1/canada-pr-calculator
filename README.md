# Canada PR Calculator

A single-page calculator for Canada's **Express Entry Comprehensive Ranking System (CRS)** and the **Ontario Immigrant Nominee Program (OINP) Ontario Workforce Priority** stream. The interface is in Simplified Chinese.

**Live page:** https://agnesv1.github.io/canada-pr-calculator/

## Features

- **CRS** under the rules in force since **November 3, 2026** (the Labour Market Integration factor: high-wage Canadian work experience and job-offer points, no LMIA required). The pre-November rules have been removed. IRCC's list of 186 high-wage occupations is built in.
- **OINP Ontario Workforce Priority** EOI score on the 132-point grid published in July 2026 (earnings factor updated October 5, 2026), with a check of the basic stream criteria.
- **Timeline**: work permit countdown, the dates Canadian experience reaches 1, 2 and 3 years, birthdays that lower age points, language test expiry, and the OINP recent-graduate window.
- **Improvement suggestions** ranked by points gained and tagged by how achievable each one is; the likely-and-worthwhile ones are starred.
- **Latest Express Entry cutoffs**, read live from IRCC's public data feed, with a built-in snapshot as an offline fallback.
- **Express Entry pool distribution** by CRS band from the same feed, with where your current score sits and roughly how many candidates are above you. For distributions published before the November 3, 2026 recalculation, that count is a lower bound, since the recalculation only added points.
- **Cutoff forecast** for the first draws after the November 2026 pause, used as the default projected range in the projection tab (editable).
- **IELTS General Training ↔ CLB table**; CELPIP-G, PTE Core and TEF Canada scores are converted too.
- **Phone-app layout** on phones and tablets: a bottom tab bar (资料 / CRS / OINP / 抽签 / 推算) that remembers each section's scroll position, a top bar with your current scores, and no pinch or double-tap zoom. *Add to Home Screen* opens it full screen with its own icon.
- **Private by design**: everything you enter stays in your browser's local storage. Use *export / import* to move a backup between browsers or devices.

## Usage

Open the live page, or download `index.html` and open it in any modern browser. There is no build step and there are no dependencies.

## Updating the rules

All point tables, the high-wage occupation list, the draw and pool snapshots and the projected cutoff ranges sit at the top of the `<script>` block in `index.html`. The rules were last checked against the official sources on **2026-10-23**; the draw snapshot, pool distribution and forecast were updated on **2026-11-23**.

## Sources

- IRCC: [CRS criteria](https://www.canada.ca/en/immigration-refugees-citizenship/services/immigrate-canada/express-entry/check-score/crs-criteria.html), [changes effective November 3, 2026](https://www.canada.ca/en/immigration-refugees-citizenship/services/immigrate-canada/express-entry/changes.html), [high-wage occupations](https://www.canada.ca/en/immigration-refugees-citizenship/services/immigrate-canada/express-entry/check-score/high-wage.html), [rounds of invitations](https://www.canada.ca/en/immigration-refugees-citizenship/services/immigrate-canada/express-entry/rounds-invitations.html), [language test equivalency](https://www.canada.ca/en/immigration-refugees-citizenship/services/study-canada/work/after-graduation/eligibility/language-results.html)
- Ontario: [Ontario Workforce Priority stream](https://www.ontario.ca/page/ontario-workforce-priority-stream), [2026 OINP updates](https://www.ontario.ca/page/2026-ontario-immigrant-nominee-program-updates)

## Disclaimer

For estimates and planning only. This is not legal advice; IRCC, the OINP and your official profile always prevail.
