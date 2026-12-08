# Verification of small-firm, state-level and practice-level rate data (Clio, 8am, Michigan, Texas, AIPLA, other bars)

Prepared December 8, 2026. Reports: A = other LLM's PDF, B = other LLM's Word doc, C = Claude's report.

**Access note (read first).** No primary page could be opened directly in this session.
- `www.clio.com`: curl got HTTP 403 (bot block); WebFetch could not resolve the host.
- `www.8am.com`, `www.abajournal.com` and `calattorneysfees.com`: WebFetch could not resolve the host.
- `michbar.org`, `aipla.org` and `texasbar.com`: curl got no connection (status 000).

Everything below comes from web-search result extracts. Those extracts quote the primary pages, including Clio's own state pages, the Michigan Bar PDF, the Texas Bar summaries and the AIPLA PDF excerpt. "Verified" means a search extract quoted the figure from the primary source, or from a secondary source that cites it. No full table was read end to end. To finish cell-by-cell checks, these hosts must be allowed in the session's network settings: www.clio.com (it also needs to stop 403-ing the proxy), www.8am.com, www.michbar.org, www.aipla.org and www.texasbar.com.

## 1. Clio national averages (2026): lawyer $362, non-lawyer $194, firm $323

### Takeaway
**Verified.** Clio's compare-rates page, marked "Updated October 2026", gives $362 for lawyers, $194 for non-lawyers and $323 for the law firm rate. Clio describes the lawyer rate as a 4% change from the prior year. The 2025 lawyer average was $349, so the exact change is +3.7%. B's "+4%" (Clio's rounding) and C's "+3.7% from $349" are both correct.

A's "$349 to $366, +4.9%" mixes two different series:
- $366 is a real Clio figure: the July 2026 monthly point (2026-01 $358, 2026-04 $363, 2026-07 $366).
- $349 is Clio's 2025 annual average. I found no July 2025 monthly value.

A's figure is therefore **Unverifiable as a like-for-like July-to-July change, and probably mismatched**.

### Cited Findings
- National 2026 averages, per Clio's page: $362 lawyer, $194 non-lawyer, $323 law firm. The page gives the lawyer change as 4% year over year. — [Clio, Compare Average Lawyer Hourly Rate by State, updated Oct. 2026](https://www.clio.com/resources/legal-trends/compare-lawyer-rates/)
- A secondary article citing Clio says lawyers average $362 in 2026, "up 3.7% from $349 in 2025". — via search of [AttorneyReview](https://attorneyreview.com/blog/lawyer-cost-per-hour-by-state) / [Hendy](https://www.hendy.io/en/blog/lawyer-hourly-rates)
- Clio's historical table lists a lawyer rate of $366 for 2026-07, $363 for 2026-04 and $358 for 2026-01. The same extract shows the row "2026-07 | $366 | $324 | $194 | $334", whose other columns were not labeled. — [Clio compare-rates page](https://www.clio.com/resources/legal-trends/compare-lawyer-rates/)
- 2025 national figures per a secondary source: lawyer $349, non-lawyer $187, blended firm $311. — search extract citing Clio, [Clio compare-rates page](https://www.clio.com/resources/legal-trends/compare-lawyer-rates/)
- The Clio 2026 Legal Trends Report uses $362 as "lawyers' average hourly rate" in its AI value projection. — [2Civility, Oct. 2026](https://www.2civility.org/lawyers-are-billing-more-time-as-ai-adoption-grows-according-to-2026-clio-legal-trends-report/)

### Inferences
- The July 2025 monthly lawyer value is not public in anything I found. A's +4.9% therefore compares a 2026 monthly point with a 2025 annual average. Use $349 to $362 (+3.7%) as the clean annual comparison.

### Gaps
- No July 2025 monthly value was found. The labels for the extra columns in the monthly table are unknown.

## 2. Clio state lawyer rates, 2026 and 2025, and B's extra columns

### Takeaway
**The 2026 state lawyer rates in A and B are correct for every state I could check.** The 2025 column in A uses an older vintage. Clio's current state pages show slightly different, revised 2025 rows: IN $291 vs A $290, MI $297 vs $296, KY $245 vs $244, DC $492 vs $490, NY $428 vs $420. That makes A's percentage changes about 0 to 2 points off for some states.

B's non-lawyer, blended firm and RPP-adjusted columns all exist in Clio's data. Every B cell I could check matched.

**C's Indiana row is wrong and mislabeled.**
- $291 is the 2025 lawyer rate.
- $278 is Indiana's 2026 law-firm (blended) rate, and also Clio's 2024 Indiana lawyer rate.
- The correct 2026 Indiana lawyer rate is $306.

### Cited Findings
- **Delaware $506 (highest) and West Virginia $205 (lowest), 2026:** Verified. — [Clio compare-rates](https://www.clio.com/resources/legal-trends/compare-lawyer-rates/)
- **DC $498 (2026):** Verified (secondary source citing Clio). 2025-era write-ups give DC $492, while Consumer Shield's 2025 chart gives $490 (A's number). — [Consumer Shield trends chart](https://www.consumershield.com/articles/how-much-lawyer-cost-per-hour); [Real Cost Report](https://www.realcostreport.com/legal/family-law-divorce/divorce-lawyer-hourly-cost/)
- **DC law firm rate $464, above Delaware's $432:** Matches B's blended column. — search extract, [Clio compare-rates](https://www.clio.com/resources/legal-trends/compare-lawyer-rates/)
- **Indiana:**
  - 2026: lawyer $306 and law firm $278, per Clio's October 2026 update. — [AttorneyReview citing Clio](https://attorneyreview.com/blog/lawyer-cost-per-hour-by-state); [Clio IN page](https://www.clio.com/resources/legal-trends/compare-lawyer-rates/in/)
  - 2025, from Clio's IN page: lawyer $291, non-lawyer $171, law firm $267, range $154–$460. — [Clio IN](https://www.clio.com/resources/legal-trends/compare-lawyer-rates/in/)
  - 2024 Clio table: Indiana $278. — [Attorney at Work](https://www.attorneyatwork.com/solo-and-small-firm-lawyer-hourly-rates/)
  - Verdicts: A and B's $306 for 2026 is **Verified**. A's $290 for 2025 is **Corrected to $291** on the current Clio page. C's "$291 or $278" is **Wrong**: wrong vintage, and it mislabels the blended rate as the lawyer rate.
  - B's Indiana non-lawyer $173 and RPP-adjusted $332 are unverified. Only the 2025 non-lawyer figure of $171 was seen.
- **New Jersey 2026:** lawyer $349, law firm $318, cost-of-living-adjusted $320, range $173–$511. These match B exactly ($349 / $318 / $320). The 2025 figure of $363 (A's claimed decline) did not appear in any result, so it is **Unverifiable**. — [Clio NJ](https://www.clio.com/resources/legal-trends/compare-lawyer-rates/nj/)
- **Illinois 2026:** nominal $361 and adjusted $365. Both match B. — [Clio IL](https://www.clio.com/resources/legal-trends/compare-lawyer-rates/il/)
- **Kentucky, Michigan, Minnesota, Wisconsin:**
  - 2026: KY $253, MI $305, MN $342, WI $287. All match A and B. — [Clio KY](https://www.clio.com/resources/legal-trends/compare-lawyer-rates/ky/), [MI](https://www.clio.com/resources/legal-trends/compare-lawyer-rates/mi/), [MN](https://www.clio.com/resources/legal-trends/compare-lawyer-rates/mn/), [WI](https://www.clio.com/resources/legal-trends/compare-lawyer-rates/wi/)
  - 2025 state-page values: KY $245, WI $278, MI $297. A has KY $244, WI $278 and MI $296. Consumer Shield's 2025 chart matches A's KY $244. — [Consumer Shield](https://www.consumershield.com/articles/how-much-lawyer-cost-per-hour)
- **New York:** 2026 $440 (all three reports), seen only via secondary sources. Clio's NY page shows a 2025 row of lawyer $428, non-lawyer $235 and law firm $397. A's 2025 figure of $420 matches the older vintage, so A's +4.8% would be +2.8% on the current page. — [Clio NY](https://www.clio.com/resources/legal-trends/compare-lawyer-rates/ny/)
- **California 2026 $430:** Matches A, B and C. The 2025 figure is $420 (A, C) or $422 (Real Cost Report's 2025 figure, with $375 adjusted). — [Real Cost Report](https://www.realcostreport.com/legal/family-law-divorce/divorce-lawyer-hourly-cost/)
- **Texas 2026 $380:** Verified via a secondary source citing Clio. B's Texas RPP-adjusted $391 is **Unverifiable**: the search found no Texas adjusted figure. — [AttorneyReview](https://attorneyreview.com/blog/lawyer-cost-per-hour-by-state); [Clio TX](https://www.clio.com/resources/legal-trends/compare-lawyer-rates/tx/)
- **Ohio, Missouri and Florida:** The 2026 figures (OH $287, MO $314, FL $378) and 2025 figures (OH $276, MO $300) are identical across A, B and C, and C cites the Clio state pages. I did not independently re-extract them, so they are **likely correct but not independently re-verified**. — [Clio OH](https://www.clio.com/resources/legal-trends/compare-lawyer-rates/oh/), [MO](https://www.clio.com/resources/legal-trends/compare-lawyer-rates/mo/), [FL](https://www.clio.com/resources/legal-trends/compare-lawyer-rates/fl/)
- **Adjusted rates:** Clio's method note says "Adjusted hourly rates are calculated using regional price parities (RPPs)". This confirms that B's RPP column is a real Clio field. — [Clio compare-rates](https://www.clio.com/resources/legal-trends/compare-lawyer-rates/)

### Inferences
- Clio appears to revise past years on its live pages. A's 2025 column, and therefore its "Change" and "2027 if trend repeats" columns, rest on the older 2025 vintage. Changes are overstated by roughly 0.3 to 2.9 points where revisions exist (NY, MI, KY, IN, DC). The 2026 column in A and B is reliable.
- No wrong 2026 cell was found in A or B among the roughly 16 states checked. The verifiably wrong cell is C's Indiana row. C's Michigan and New York rows ("via secondary sources") are correct in value.
- A's New Jersey decline from $363 to $349 cannot be confirmed. Treat it as unverified until Clio's NJ historical row is read.

### Gaps
- The full 51-row tables in A and B could not be checked cell by cell, because clio.com is blocked.
- Unchecked: B's non-lawyer column except DC and DE blended and NJ, and B's RPP column except NJ and IL.
- 2025 values for NJ, FL, TX, MN, DE and WV were not confirmed from the current state pages.

## 3. Clio practice-area rates, 2026 vs 2025

### Takeaway
**Verified:** Corporate Litigation $484 is the highest-rate practice area in 2026, and Juvenile $132 is the lowest. These match A and B.

**C's conflict:** Clio has no separate "Corporate" category in the 30-area list. The $461 that C gave for "corporate" is the Intellectual Property figure in both A and B. So C's "corporate $461" is **Wrong** (a label error), and "corporate litigation $484" is correct.

The 2025 practice-area values in A (corporate litigation $460, bankruptcy $456, employment $385, small claims $260 giving +18.1%) **could not be verified**. No search surfaced Clio's national 2025 practice table.

### Cited Findings
- "Corporate Litigation has the highest average hourly rate at $484, while Juvenile has the lowest average rate at $132." — [Clio compare-rates, Oct. 2026](https://www.clio.com/resources/legal-trends/compare-lawyer-rates/)
- State-level examples, 2026 pages:
  - Bankruptcy: FL $432, NY $522, TX $532.
  - Corporate litigation: FL $451, NY $575, TX $535.
  - IN bankruptcy $335, OH $349, NV $554.

  — [Clio FL](https://www.clio.com/resources/legal-trends/compare-lawyer-rates/fl/), [NY](https://www.clio.com/resources/legal-trends/compare-lawyer-rates/ny/), [TX](https://www.clio.com/resources/legal-trends/compare-lawyer-rates/tx/), [IN](https://www.clio.com/resources/legal-trends/compare-lawyer-rates/in/)
- Indiana practice examples cited from Clio: personal injury $341, employment $444, contracts $316, real estate $313, civil litigation $259, criminal about $216. These are likely the 2025 vintage. — [Clio IN](https://www.clio.com/resources/legal-trends/compare-lawyer-rates/in/) via search extract

### Inferences
- A and B agree on every 2026 national practice value: bankruptcy $481, IP $461, employment/labor $388, government $254, contracts $384, real estate $399, small claims $307. That agreement and the verified endpoints ($484 and $132) make the 2026 column probably correct, but each cell is unconfirmed.
- B's practice-level non-lawyer and blended columns are plausible Clio fields, since Clio publishes all three measures per segment, but they are unverified.
- C also flagged "juvenile $132 vs $135". $132 is the 2026 figure.

### Gaps
- The national 2025 practice table, needed for A's 2025 column and its +18.1% small-claims change, was not obtained.
- B's practice non-lawyer and blended values were not obtained.

## 4. Clio 2026 Solo and Small Firm Report vs 2026 Legal Trends Report

### Takeaway
**B misattributes two figures.** "85% use AI" and "42% utilization (3.4 hours/day)" come from **Clio's 2026 Legal Trends Report** (Oct. 2026), not the Solo and Small Firm report. The 42% is a full-year **projection** based on data through Q2. The Solo and Small Firm report (May 4, 2026) gives AI use of 71% for solos and 75% for small firms. So B's numbers are **Corrected**: right numbers, wrong report, and the 42% should be described as projected.

C's "86% of solos and 78% of small firms made no pricing changes due to AI" (vs 51% mid-market and 46% enterprise) is **Verified**.

### Cited Findings
- 85% of surveyed legal professionals report some AI adoption, up from 79% in 2025. Utilization is projected at 42% in 2026 vs 39% in 2025, which Clio calls the largest single-year rise, equal to about 3.4 billable hours in an 8-hour day. — [Clio 2026 LTR press release via Morningstar/PR Newswire, Oct. 26, 2026](https://www.morningstar.com/news/pr-newswire/20261026va80448/clios-2026-legal-trends-report-reveals-record-gains-in-billable-time-as-ai-reshapes-law-firm-economics); [LegalTech.ca, Oct. 26, 2026](https://legaltech.ca/2026/10/26/clio-legal-trends-report-projects-record-gain-in-lawyers-billable-time/); [2Civility](https://www.2civility.org/lawyers-are-billing-more-time-as-ai-adoption-grows-according-to-2026-clio-legal-trends-report/)
- The 42% is a projection from data through Q2 2026. — [Above the Law, Oct. 2026](https://abovethelaw.com/2026/10/clio-says-ai-is-boosting-billable-hours-maybe-i-was-wrong-or-maybe-not/)
- No pricing change since adopting AI: 86% of solos and 78% of small firms, vs 51% mid-market and 46% enterprise. Other findings in the same report:
  - AI use: 71% of solos, 75% of small firms.
  - Revenue grew since adopting AI for only 32% of solos and 31% of small firms.
  - Released May 4, 2026.

  — [Clio press release, 2026 Solo & Small Firm Report](https://www.clio.com/about/press/2026-solo-small-firm-report/); [Law360 Pulse](https://www.law360.com/pulse/articles/2473002/small-law-ai-use-isn-t-translating-into-revenue-report-says)

### Inferences
- B's sentence "Clio's 2026 Solo and Small Firm Report notes that 85%..." should be re-attributed to the Legal Trends Report. Used for small firms, the 85% overstates small-firm AI use, which is 71–75%.

### Gaps
- None material.

## 5. 8am SMB Law Billing and Payments Report, Fall 2026

### Takeaway
The report was released **Oct. 22, 2026**, from first-half 2026 data on more than 60,000 MyCase and LawPay firms.

**Verified:**
- Hourly rates were flat for three of four firm-size bands. Only "medium" firms (6–10 employees) raised rates, by **4.3%**.
- Firms billing only by the hour were **47.7%** (up from 46.6%). About **10%** were flat-fee only. 10.3% is plausible but was seen only rounded.
- Revenue per hour billed rose 3–5%.

**Unverifiable:** dollars billed per case +6.0% in the 2–5 employee cohort. A secondary source gave about 7% per-case growth for large firms only.

**$262 to $274 (+4.4%)** is **Verified but from a different 8am analysis.** That is the July 2026 small-firm billing-trends release on MyCase bills from April 2024 to March 2026, not the Fall report. C handled this correctly and kept the two separate.

### Cited Findings
- Released Oct. 22, 2026, covering H1 2026 across more than 60,000 firms. Firm sizes: solo (1), small (2–5), medium (6–10), large (11+). Only 6–10 employee firms raised hourly rates, by 4.3%. — [8am press release](https://www.8am.com/press-releases/hourly-billing-outpaces-flat-fees-smb-law-firms/); [Legal IT Insider](https://legaltechnology.com/8am-data-law-firms-bill-more-without-raising-rates-as-hourly-rates-hold-firm/); [8am report page](https://www.8am.com/reports/smb-law-billing-payments-report-fall-2026/)
- 47.7% billed entirely hourly in H1 2026, up from 46.6%. Hourly outpaces flat fee by more than 4 to 1 (about 48% vs 10%). Earnings per hour billed rose 3–5%, and total billings rose 5–8% per month. — [LawNext, Oct. 2026](https://www.lawnext.com/2026/10/reports-of-the-billable-hours-demise-are-greatly-exaggerated-8am-data-finds.html); [ABA Journal](https://www.abajournal.com/news/article/hourly-billing-remains-dominant-among-small-and-midsize-firms-new-8am-data-shows)
- Billed dollars per hour rose 4.4%, from $262 to $274, on several million MyCase bills from April 2024 to March 2026. Other findings: 6.5 more billed hours per firm per month, 30-day collection up from 58% to 63%, and hours per case up 32% in bankruptcy. — [8am blog, Small Law Firm Billing Trends](https://www.8am.com/blog/small-law-firm-billing-trends/); [Above the Law, Jul. 2026](https://abovethelaw.com/2026/07/small-law-firms-billing-more-hours-per-case-the-opposite-of-what-ai-promised-but-at-least-theyre-getting-paid/)

### Inferences
- A's statement that "in 8am's 2–5 employee cohort hourly rate was flat while dollars billed per case rose 6.0%" is half verified: the flat rate is confirmed, the 6.0% is not.
- C's claim that the July and Fall 8am readings conflict is fair. They use different metrics (billed dollars per hour vs standard hourly rate) and different periods.

### Gaps
- The 2–5 cohort per-case figure and the exact 10.3% flat-fee-only share need the 8am PDF. 8am.com is blocked.

## 6. State Bar of Michigan, 2026 Economics of Law (2025 data)

### Takeaway
**Verified:**
- All-practice median of **$350** (2,102 attorneys in the rate table).
- New attorneys (1–2 years) **$283**, up from $250.
- Securities **$625** as the highest practice area, with medical malpractice $550 second.
- Insurance defense **$200** (80 respondents per the table extract).
- 1-attorney office **$313** and 11–20 attorney office **$395**. The 2–10 brackets run $325–$350, which matches A's table.
- Downtown Detroit and New Center median **$555** (n=137), via a secondary source citing the bar PDF.

**Unverifiable:** 21–50 office median $450, employment defense $400 (77 responses), business/commercial litigation $455 (285), environmental $410, plaintiff insurance $500, and "elsewhere in Detroit $300". An extract of a Detroit-outside-downtown row (n=47) showed figures near $250 and $300, which is consistent with A's $300 but has unlabeled columns.

### Cited Findings
- Median $350 for all practice types, highest in Detroit downtown and New Center. The survey ran in early 2026 on 2025 data, and a fuller report is to follow. — [SBM news, 2026 Economics of Law Short Report](https://www.michbar.org/news/newsdetail/2026-Economics-of-Law-Short-Report-Now-Available?nid=6269); [SBM PDF, EOL_SurveyResults26](https://www.michbar.org/file/pmrc/pdfs/EOL_SurveyResults26.pdf); [Legal News](https://legalnews.com/Home/Articles?DataId=1630510)
- New attorney median $283 (up from $250). Securities $625 is highest, with medical malpractice $550. Insurance defense median $200 (n=80). — [SBM PDF](https://www.michbar.org/file/pmrc/pdfs/EOL_SurveyResults26.pdf)
- Office-size medians: 1 FTE $313, 2–10 FTE $325–$350, 11–20 FTE $395. A secondary source gives more than 50 FTE $593 (n=223). — [SBM PDF](https://www.michbar.org/file/pmrc/pdfs/EOL_SurveyResults26.pdf); [Sartori Global](https://sartoriglobal.com/insights/salary/lawyer-salary-michigan-2026/)
- Downtown Detroit and New Center median $555 (n=137; 75th percentile $810), vs $308 (n=172) in the 2020 survey. — [Sartori Global citing SBM](https://sartoriglobal.com/insights/salary/lawyer-salary-michigan-2026/); [SBM 2020 report](https://www.michbar.org/file/pmrc/articles/0000155.pdf)
- C's 26–35-year attorney figure ($384, up from $346) was not re-checked.

### Inferences
- A's office-size table respondent counts add up to 1,828 through the 21–50 bracket. Adding the secondary source's 223 for more than 50 gives 2,051, close to the 2,102 total. That makes A's table structurally plausible.
- C's "Michigan bar median $350 vs Clio $305" is a correct comparison of different populations.

### Gaps
- Table 3 practice rows (employment defense, business litigation, environmental, plaintiff-side insurance) and the 21–50 row were not readable through search.

## 7. Texas: 2025 Income and Hourly Rate Report, and paralegals

### Takeaway
**Verified.**
- The median for full-time private practitioners in 2025 is **$368**, up $43 from the 2023 estimate (rates were not surveyed in 2023). Austin-Round Rock had the highest metro median at $398.
- The paralegal median of **$129** is from the 2025 Paralegal Compensation Survey but covers calendar **2024**, up from $123 in 2019, with 982 responses. C's "Texas paralegals billed a median $129 in 2024" is correctly dated. Any report calling it a 2025 rate needs correcting.

### Cited Findings
- "The median hourly rate charged by full-time private practitioner respondents in 2025 was $368." The 2019 median was $291. — [State Bar of Texas, 2025 Income and Hourly Rate Report](https://www.texasbar.com/AM/Template.cfm?Section=Demographic_and_Economic_Trends&Template=%2FCM%2FContentDisplay.cfm&ContentID=72113)
- "In 2024, the median hourly rate reported was $129, a 5% increase from $123 reported in 2019." The survey had 982 responses and covered calendar 2024. — [State Bar of Texas, 2025 Paralegal Compensation Survey](https://www.texasbar.com/AM/Template.cfm?Section=Home&ContentID=71840&Template=%2FCM%2FContentDisplay.cfm)

### Inferences
- The Texas Bar's $368 vs Clio's $380 is a population difference: all full-time private practitioners vs Clio small-firm users.

### Gaps
- Response counts for the attorney report came only from a secondary source (about 6,363).

## 8. AIPLA 2025 Report of the Economic Survey

### Takeaway
**Confirmed:** the report exists (released Feb. 2026). Q41 is "Average hourly billing rate in 2024 – Private Firm, Equity Partner" with **186** respondents. A's framing ("work in 2024") is correct.

**A's equity partner median of $510 is Unverifiable, and possibly wrong.** The visible Q41 row reads "$600 | $400 | $500 | $700 | 186". In AIPLA's usual layout that is probably mean $600, first quartile $400, median $500, third quartile $700. That would make the median **$500**, not $510, but the columns were not labeled in the extract.

**Unverifiable:** the mechanical/aerospace $480 (n=40) and all metro medians (Chicago $640, NYC $580, CA $560, TX $540, DC $520, Boston $470, Minneapolis $390). The survey is member-gated and aipla.org is blocked.

### Cited Findings
- The 2025 Report of the Economic Survey was released February 2026. — [AIPLA](https://www.aipla.org/detail/journal-issue/2025-report-of-the-economic-survey)
- Q41 extract: "Average hourly billing rate in 2024 (Q41) — Private Firm, Equity Partner: $600, $400, $500, $700, 186." — [AIPLA 2025 survey PDF excerpt](https://www.aipla.org/docs/default-source/adr-neutrals/aipla-2025_report_protected_updated-address.pdf)
- The USPTO uses the 2025 AIPLA average IP billing rate of $550 per hour, up from $447 in the 2023 survey per a secondary source. — [Federal Register, July 17, 2026](https://www.govinfo.gov/content/pkg/FR-2026-07-17/html/2026-14389.htm); [Lumenci](https://lumenci.com/blogs/patent-litigation-costs-2026/)
- In the prior edition (2022 data), the equity partner median was $500. — [AIPLA 2023 extract](https://www.aipla.org/docs/default-source/adr-neutrals/2023-report_extract.pdf?sfvrsn=12ee81d8_1)

### Inferences
- If $500 is the median, A's $510 is a transcription error. The city cells, all with 7 to 24 respondents, cannot be checked publicly.

### Gaps
- Metro and technology-background breakdowns need the full member PDF.

## 9. Indiana, Ohio, Illinois and Kentucky bar rate surveys

### Takeaway
**No 2025–2026 Indiana State Bar Association or Indianapolis bar hourly-rate survey was found.** C's statement that none exists stands. For Indiana, Clio is the only systematic source.

Ohio: the OSBA publishes a "Profile of the Legal Profession in Ohio" (2024) and a historic "Economics of Law Practice" study. A secondary source quotes a $250 median for new solos (0–2 years). Year labels are inconsistent across sources.

Illinois and Kentucky: no current bar rate surveys surfaced. Coverage was limited.

### Cited Findings
- Ohio State Bar Association, 2024 Profile of the Legal Profession in Ohio. — [OSBA PDF](https://www.ohiobar.org/globalassets/public-resources/profile-of-legal-profession/pdfs/polp_public-2024.pdf)
- Ohio's earlier economics studies: [OSBA 2013 Economics of Law Practice](https://www.ohiobar.org/globalassets/home/member-benefits/personal-finance/osba_econoflawpracticeohio.pdf); [OSBA 2019 study intro](https://www.ohiobar.org/member-tools-benefits/practice-resources/practice-library-search/practice-library/2019-ohio-lawyer/introducing-the-new-study-of-the-economics-of-law-practice-in-ohio/)
- Ohio new solo (0–2 years) median of $250 per hour, with seniority medians of $250 to $303. This is a secondary attribution with uncertain year. — search extract, [Ohio Legal](https://www.ohiolegal.org/post/how-much-does-an-ohio-attorney-charge)

### Inferences
- For Indianapolis and the wider Midwest, Clio state pages plus the Michigan and Texas bar surveys remain the only usable public benchmarks.

### Gaps
- The Illinois State Bar Association and Kentucky Bar Association were not searched in depth because of the tool budget. Whether the Ohio 2024 profile contains rate tables was not confirmed.

## Scorecard by report

| Claim | Report(s) | Verdict |
|---|---|---|
| Clio $362 / $194 / $323 (2026) | B, C | Verified (Clio page, Oct. 2026) |
| +4% (B) / +3.7% from $349 (C) | B, C | Both verified: 4% is Clio's rounding, 3.7% is exact |
| $349 to $366, +4.9% July series | A | Unverifiable. $366 is July 2026 monthly, $349 is the 2025 annual; series mismatched |
| Indiana 2026 $306 | A, B | Verified |
| Indiana 2025 $290 | A | Corrected to $291 on the current Clio page |
| Indiana "$291 or $278" | C | Wrong ($291 = 2025 lawyer; $278 = 2026 firm rate, also the 2024 lawyer rate) |
| DE $506, DC $498, WV $205, NY $440, CA $430, TX $380, IL $361, MI $305, KY $253, MN $342, WI $287 (2026) | A, B, C | Verified (search extracts of Clio or secondary sources) |
| OH $287, MO $314, FL $378 (2026) | A, B, C | Consistent; not independently re-extracted |
| NJ $363 to $349 decline | A | 2026 $349 verified; 2025 $363 unverifiable |
| B NJ blended $318 / RPP $320; IL RPP $365; DC blended $464; DE blended $432 | B | Verified; RPP column exists in Clio |
| B TX RPP $391; IN non-lawyer $173 / RPP $332 | B | Unverifiable |
| A 2025 column, NY $420 / MI $296 / KY $244 / DC $490 | A | Older vintage. Current Clio rows: NY $428, MI $297, KY $245, DC $492 |
| Corporate litigation $484 (top), juvenile $132 (bottom) | A, B, C | Verified |
| "Corporate $461" | C | Wrong ($461 = IP in A and B) |
| Practice 2025 values; small claims +18.1% | A | Unverifiable |
| 85% AI; 42% utilization; 3.4 hrs/day | B | Corrected: from the 2026 Legal Trends Report (Oct. 2026), not the Solo/Small report; 42% is a projection |
| 86% solos / 78% small no pricing change | C | Verified (Clio, May 4, 2026) |
| 8am: flat at 3 of 4 sizes; 6–10 employees +4.3%; 47.7% hourly-only; about 10% flat-only | A, C | Verified (10.3% seen only as about 10%) |
| 8am: 2–5 cohort per-case +6.0% | A | Unverifiable |
| 8am $262 to $274 (+4.4%) | C | Verified, but it is the July 2026 release (Apr. 2024–Mar. 2026), not the Fall report |
| Michigan $350; $283; securities $625; insurance defense $200; 1-atty $313; 11–20 $395 | A, C | Verified |
| Michigan downtown Detroit $555 | A | Verified (secondary source citing SBM) |
| Michigan 21–50 $450; employment defense $400 (77); business litigation $455; environmental $410; plaintiff $500 | A | Unverifiable |
| Texas $368 (2025) | C | Verified |
| Texas paralegal $129 | C | Verified; 2024 data |
| AIPLA equity partner median $510 (186) | A | n=186 verified; $510 unverifiable, extract suggests $500 |
| AIPLA mechanical $480; metro medians | A | Unverifiable (member-gated) |
| No Indiana, Ohio, Illinois or Missouri bar 2025–26 survey | C | Consistent with my search (Indiana confirmed none; Ohio has a 2024 OSBA profile) |
