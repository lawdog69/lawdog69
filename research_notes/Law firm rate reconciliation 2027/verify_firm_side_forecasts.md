# Verification of firm-side law firm financial data and 2027 rate forecasts (as of Dec 8, 2026)

Access notes (what could and could not be read):
- WebFetch failed on every host (DNS error). `curl` through the proxy worked for www.thomsonreuters.com (full HTML of the Rates Report 2027, LFFI Q3 2026, LFFI Q3 midsize analysis, and the 2026 Rates Report PDF) and www.valeopartners.com.
- lawvision.com returned HTTP 403 from the site itself (bot block, not the proxy). www.law.com redirected to a login/paywall. complexdiscovery.com returned a Cloudflare challenge. privatebank.citibank.com /insights/law-firm-group loaded, but it had no 2027 content. The /insights/citi-hildebrandt-client-advisory page did not connect.
- Blocked by the proxy: bls.gov, api.bls.gov, fred.stlouisfed.org, kiplinger.com, abajournal.com, abovethelaw.com, oldnational.com. For these sources, the findings below rest only on search-engine excerpts and are marked that way.
- Verdict key: **Verified** (primary text read, or exact match in a reliable excerpt), **Corrected** (the figure exists but is wrong or mislabeled; the right figure is given), **Unverifiable** (no access and no reliable excerpt), **Wrong** (contradicted by the source).

## 1. Thomson Reuters Law Firm Rates Report 2027

### Takeaway
Almost every Rates Report 2027 figure in Reports A, B and C is verified against the primary page (published Oct 28, 2026; data year-to-date June 2026; 184 firms). Two items need correction. First, the $786 → $673 → $613 → $553 funnel comes from the **2026** Rates Report (June 2025 data), not the 2027 edition. Second, the 3.1% inflation figure is TR's Core PCE "as of March 2026." Second Hundred growth appears as 7.2% in both editions, but the 2027 edition puts the 2025 base at 7.0% ("up 0.2 pt").

### Cited Findings
Source for every bullet in this list: [TR Institute, Law Firm Rates Report 2027: The AI impact you may not have been expecting, Oct 28, 2026](https://www.thomsonreuters.com/en/institute/reports/law-firm-rates-report-2027). The page HTML carries datePublished "October 28". All quotes come from the page text.
- **Worked rate growth by segment: Verified (A, B, C).** Figure 1, "Year to date, June 2026": "Am Law 100 9.7% ▲ up 0.4 pt vs 2025; Am Law Second Hundred 7.2% ▲ up 0.2 pt vs 2025; Midsize 5.4% ▼ down 0.6 pt vs 2025; All segments 7.1% ▼ down 0.2 pt vs 2025; Inflation (PCE)* 3.1% ▲ up 0.3 pt vs 2025." The text adds: "Am Law 100 firms increased worked rates by a record 9.7% thus far in 2026, while overall legal demand grew 2.8% year-to-date."
- **Inflation 3.1%: Verified, with a label nuance (B says "Core PCE").** Chart footnote: "*PCE inflation measure (as of March 2026)". Methodology: "Core Personal Consumption Expenditures (PCE) excludes volatile food and energy prices and is the Federal Reserve's (and our) preferred gauge of underlying inflation." So the 3.1% is Core PCE as of March 2026. It is not a full-year 2026 actual, so C's label "2026 actual" overstates it.
- **Q2 2026 all-segment worked rate 7.1%, peak 7.4% in Q2 2025: Verified (C).** "Worked rates have risen since 2021, peaking at 7.4% in Q2 2025, and were 7.1% in Q2 2026." Q2 2026 demand was 3.0%.
- **Average standard rate $800, $720 after discounts: Verified (B).** "The average standard rate for US firms is a startling $800 per hour, with that rate dropping to $720 after initial discounts are applied."
- **Since 2006, worked rates +137.9% vs demand +10.5%: Verified (B).** Figure 4, "indexed change since 2006, YTD June 2026": "Demand +10.5% … Worked Rates +137.9% … Fees Worked +168.2%."
- **Realization by segment: Verified (B, C).** "In Q2 2026 the Am Law 100 had billing realization of 89.4% and collection of 86.6%. The Am Law Second Hundred had 93.5% and 91.4%. Midsize had 94.2% and 92.4%."
- **Am Law 100 lost about 1.5 points of realization: Verified, but the source is TR itself (B; C cites LawVision).** "Only the Am Law 100, the segment pressing hardest, has given up any real ground, and 1.5 percentage points against 9.7% rate growth in 2026 alone is not meaningful resistance." The figure is TR's own statement. C cites it to a LawVision commentary, which is secondary.
- **Sample of 184 firms: Verified (B, C).** "Data is based on reported results from 184 US-based law firms, including 50 Am Law 100 firms, 58 Am Law Second Hundred firms, and 76 midsize firms."
- **Technology/KM expense +10.3% per lawyer: Verified, but the source is the Rates Report, not LFFI Q3.** "technology and knowledge management (KM), which clocked 10.3% growth per lawyer through June 2026, nearly double the pace of direct and overhead expenses overall."
- **Funnel $786 → $673 → $613 → $553: Corrected (B).** These dollar figures do not appear on the 2027 report page. They appear in Figure 10, "KPIs & Rates for cluster analysis," of the [TR Law Firm Rates Report 2026 PDF, Oct 2025](https://www.thomsonreuters.com/en-us/posts/wp-content/uploads/sites/20/2025/10/Law-Firm-Rates-Report-2026.pdf), panel "Rates by type – Dollars ($) per hour | YTD: June 2025." The panel's series are "Average firm, Discount more cluster, Discount less cluster, More write-offs & write-downs cluster." The 2026 report text says "all three clusters of law firms ended up collecting between $553 and $580 per hour … right in line with the all-firm average." The figures are therefore June 2025 data from the prior edition. The PDF text layout does not confirm whether the $786 series is the "Average firm" bar or a cluster bar. B's label, "calibrated average-firm profile," is plausible but unconfirmed.
- **Prior-year (2026 edition) segment figures: Verified (C).** From the [2026 Rates Report PDF](https://www.thomsonreuters.com/en-us/posts/wp-content/uploads/sites/20/2025/10/Law-Firm-Rates-Report-2026.pdf): "early indicators show worked rate growth of 7.4% against inflation of just 2.8%. The Am Law 100 segment is pushing even further ahead at 9.4%, while the Am Second Hundred and Midsize firms follow similar trajectories, achieving 7.2% and 6.0% growth, respectively." That edition used a sample of 195 US firms ("based on reported results from 195 US-based law firms").
- **Is 7.2% for the Second Hundred repeated in both years? Yes, as the published headline.** The 2026 edition reported 7.2% for YTD June 2025, and the 2027 edition reports 7.2% for YTD June 2026. However, the 2027 edition says "up 0.2 pt vs 2025," which implies a revised 2025 base of 7.0%. Other implied revisions to the 2025 base: Am Law 100 9.3% (vs 9.4% published), all segments 7.3% (vs 7.4%), inflation 2.8% (unchanged), midsize 6.0% (unchanged).

### Inferences
- The 0.1 to 0.2 point gaps between the 2026 edition's headlines and the 2027 edition's implied 2025 bases most likely reflect sample changes (195 → 184 firms) or restated data. The safe statement is that the Second Hundred was "about 7% in both years."
- All three reports correctly treat the "2027" report as 2026 data through June. The report contains no 2027 rate forecast; I found no forecast figure on the page.

### Gaps
- I could not confirm which Figure 10 series in the 2026 PDF carries $786/$673/$613/$553. The chart's text extraction loses the bar order.

## 2. TR Law Firm Financial Index (LFFI) Q3 2026

### Takeaway
The core LFFI Q3 figures are verified: index 60 → 54, demand +3.2%, direct expenses +8.9%, overhead +8.1%, worked rates +7.3%. The Am Law 100 9.4% and midsize 5.4% figures come from a separate TR LFFI Q3 midsize analysis article dated Nov 18, 2026. The 10.3% tech/KM figure is not in LFFI Q3; it is from the Rates Report. TR does not call the 7.3% an "all-time high." It says "rates holding at all-time highs," meaning rate levels.

### Cited Findings
- **Release date: Nov 3, 2026.** The page HTML carries datePublished "November 3, 2026" — [TR LFFI Q3 2026: Expense pressure dampens law firms' hottest summer](https://www.thomsonreuters.com/en/institute/reports/lffi-q3-2026-expense-pressure)
- **Index 60 → 54: Verified (C).** "The latest score is 54 in Q3 2026, down from 60 in Q2 2026." The Q3 report also says rising expenses "pulled the Thomson Reuters' Law Firm Financial Index (LFFI) down six points to 54." — [TR LFFI Q3 2026](https://www.thomsonreuters.com/en/institute/reports/lffi-q3-2026-expense-pressure)
- **Worked rates +7.3%, direct expenses +8.9%, overhead +8.1%, demand +3.2%: Verified (A, C).** "In Q3 2026, direct expenses grew 8.9%, overhead expenses 8.1% and worked rates 7.3%, while demand grew 3.2% and productivity 0.3%." Demand growth is weekday-adjusted. — [TR LFFI Q3 2026](https://www.thomsonreuters.com/en/institute/reports/lffi-q3-2026-expense-pressure)
- **"All-time high": Corrected (C's wording).** The exact text is "with rates holding at all-time highs and productivity in the black." It describes rate levels, not 7.3% as record growth, so C's "internal conflict" with the Rates Report's 7.4% peak in Q2 2025 is overstated. — [TR LFFI Q3 2026](https://www.thomsonreuters.com/en/institute/reports/lffi-q3-2026-expense-pressure)
- **Am Law 100 9.4%, midsize 5.4% (Q3): Verified, from the analysis article (C).** "Midsize worked rates grew 5.4% in Q3 2026, compared to 9.4% for the Am Law 100." — [TR Institute, LFFI Q3 analysis: midsize firms' volume-based growth strategy, Nov 18, 2026](https://www.thomsonreuters.com/en/institute/articles/lffi-q3-analysis-midsize-firms-volume)
- **Tech/KM +10.3% per lawyer: wrong attribution if credited to LFFI Q3.** The LFFI Q3 page text contains no 10.3% figure. The figure is from the Rates Report 2027 (see section 1). The LFFI Q3 report does give "overhead expenses per lawyer grew 5.8% in Q3" and "Total expenses 8.3%, total expenses per lawyer 5.5%, PPEP 12.7%." — [TR LFFI Q3 2026](https://www.thomsonreuters.com/en/institute/reports/lffi-q3-2026-expense-pressure)
- **Practice demand: Verified.** "Labor & employment was the fastest-growing practice in Q3, followed by corporate work, litigation, and bankruptcy … Labor & employment, litigation, and bankruptcy are all counter-cyclical practices, which posted a combined 3.4% weekday-adjusted growth in Q3. Transactional work was slightly more muted, growing by 2.8%." — [TR LFFI Q3 2026](https://www.thomsonreuters.com/en/institute/reports/lffi-q3-2026-expense-pressure)
- **Midsize expense pressure.** "midsize firms are the least well positioned to afford such costs given their slower rate growth." — [TR LFFI Q3 2026](https://www.thomsonreuters.com/en/institute/reports/lffi-q3-2026-expense-pressure)

### Inferences
- The 7.1% (Rates Report, Q2/YTD June) and 7.3% (LFFI Q3) figures are different periods from the same TR data. They are consistent with a plateau of about 7%, not a contradiction.
- Am Law 100 growth is 9.7% for YTD June (Rates Report) and 9.4% for Q3 (LFFI analysis). C's range of 9.4% to 9.7% is fair.

### Gaps
- None material.

## 3. Wells Fargo Legal Specialty Group, H1 2026

### Takeaway
These figures are verified only through search excerpts; abajournal.com and Bloomberg Law were blocked. The 11.4% figure is **Q1 2026** standard-rate growth, not H1. For H1, Wells Fargo reported "double digit" standard-rate growth with no exact figure found. H1 realized-rate growth of 7.3% (vs 9%), inventory +17.7%, revenue +12.4%, a 5% slower collection cycle (reported elsewhere as 8.5 days), and lawyer compensation +8.9% are consistent across excerpts. I found no source for B's H1 demand figure of +4.8%; the Q1 demand figure was 4.5%. The full-year 2025 standard-rate increase of 9.6% is supported.

### Cited Findings
- **H1 2026, search excerpt only (B, C).** Coverage of the H1 survey reports that standard rates "rose double digits again, yet realized rate growth came in at just 7.3 percent, down from 9 percent this time last year." It also reports revenue +12.4%, inventory +17.7% (Am Law 50 +19%), collection cycles slower by 5%, and lawyer compensation +8.9% (vs 10.5% a year earlier), across 140+ firms including 69 of the Am Law 100 — [ABA Journal, "BigLaw firms perform well across the board but see challenges with collections, new Wells Fargo data shows"](https://www.abajournal.com/news/article/biglaw-firms-perform-well-across-the-board-but-see-challenges-with-collections-wells-fargo-data-shows); [Bloomberg Law, "Big Law Client Bills Pile Up, Stymying Firms' Revenue Gains"](https://news.bloomberglaw.com/states-of-play/big-law-client-bills-pile-up-stymying-firms-revenue-gains). I could not confirm the article dates; B gives Aug 25, 2026.
- **Collection cycle: 5% vs 8.5 days.** Both measures appear in coverage. C correctly notes the two measures differ. B uses 5% — same sources as above.
- **Q1 2026 standard rates +11.4%: Verified via excerpt (B labels it correctly as Q1).** Average standard rates rose 11.4% in Q1 2026, demand rose 4.5%, revenue rose 13.1%, and the Q1 2025 comparison was 9.5% — [ABA Journal, "Surge in BigLaw's first-quarter revenues, new Wells Fargo data shows"](https://www.abajournal.com/news/article/wells-fargo-data-shows-surge-in-biglaws-first-quarter-revenues); [Sahm Capital/Reuters, Apr 30, 2026](https://www.sahmcapital.com/news/content/us-law-firm-revenues-surged-again-in-first-quarter-wells-fargo-2026-04-30)
- **Full-year 2025 standard rates +9.6%: Verified via excerpt.** Up from 9.1% in 2024 — [ABA Journal, "Revenue, billing rates and demand all up at law firms in 2025, survey shows"](https://www.abajournal.com/news/article/revenue-billing-rates-and-demand-all-up-at-law-firms-in-2025-survey-shows); [Bloomberg Law, "Big Law Banks Revenue Gains on Rising Billing Rates for Clients"](https://news.bloomberglaw.com/states-of-play/big-law-banks-revenue-gains-on-rising-billing-rates-for-clients)
- **H1 demand +4.8%: Unverifiable.** No excerpt gave an H1 demand figure.

### Inferences
- Any statement of "11.4% for H1" would be wrong; 11.4% is Q1 only. B's "(11.4% in Q1)" is correct. Its follow-on phrase, "realized rate growth slowed to 7.3% by mid-year," is also fine.

### Gaps
- The exact H1 standard-rate figure and the H1 demand figure. The primary ABA Journal and Bloomberg pages were blocked.

## 4. LawVision 2026 Pricing Flash Survey and the American Lawyer (Aug 13, 2026)

### Takeaway
**Unverifiable directly.** lawvision.com returned HTTP 403, law.com is paywalled, and no search excerpt reproduced the survey figures. The sample size (77 vs 80), the 59% figure, the 6–9% and 10%+ bands, the 27% vs 29% split, the July 21 date, and ALM's "about 80%" all rest only on the input reports.

### Cited Findings
- No accessible source confirmed any LawVision Flash Survey figure. Searches for "LawVision 2026 Pricing Flash Survey 59%" returned nothing relevant — [LawVision, Law firm leadership perspectives on 2026 pricing trends](https://lawvision.com/law-firm-leadership-perspectives-on-2026-pricing-trends/) (403 to curl).
- Context only: an earlier American Lawyer article on LawVision's 2024 Strategic Pricing Survey reported that about 60% of firms raised worked rates 6% or more — [Law.com/American Lawyer, Oct 18, 2024](https://law.com/americanlawyer/2024/10/18/rates-will-go-up-again-but-heres-why-profitability-might-not-be-maximized). That is a different year and does not support the 2026 figures.

### Inferences
- **Reconciling 59% vs about 80%:** the two figures are arithmetically compatible if both input descriptions are accurate. If 59% expect the same pace and the remaining 41% split roughly evenly (about 20% faster, about 20% slower), then "same or higher" is about 79–80%. ALM's "about 80% same or higher" is just 59% plus the accelerators. This is C's reading, and the arithmetic supports it. It remains unconfirmed against primary text.
- **Bands:** 44% (6–9%) + 27% (>10%) = 71%, which matches C's "~71% raised 6%+". If 27% were in the 3–6% band, the total would be 98%; with 29%, it would be 100%. The 29% (ALM) figure is therefore the more internally complete one, unless about 2% fell below 3%.
- **Sample:** A says "80 industry professionals"; C says "77 firm CFOs, COOs and pricing leaders." One may count total respondents and the other complete responses. Neither can be confirmed.

### Gaps
- All LawVision primary figures, the publication date, and the ALM Aug 13, 2026 article. Both sites blocked access.

## 5. Kiplinger Business Costs Special Report: 6%–7% for 2027

### Takeaway
The figure is **partially verified via a secondary copy only.** A search excerpt attributes this wording to Kiplinger: "Hourly rates paid to law firms, up around 6-7%, about the same as in 2026." The copy is hosted by Old National Bank under the title "Kiplinger Business Costs Special Report 2026." kiplinger.com and oldnational.com were both blocked, so the exact wording, date and edition could not be confirmed against the original.

### Cited Findings
- Excerpted wording: "Hourly rates paid to law firms, up around 6-7%, about the same as in 2026." The excerpt also mentions a shift from hourly billing to fixed fees as routine work is automated, and accounting fees +5–8% — [Old National, "Kiplinger Business Costs Special Report 2026" (reprint)](https://www.oldnational.com/resources/insights/kiplinger-business-costs-special-report-2026/); original listing at [Kiplinger](https://www.kiplinger.com/business/kiplinger-business-costs-special-report-2026). Both were blocked to direct fetch.

### Inferences
- "About the same as in 2026" implies the forecast year is 2027. That fits a report published late in 2026 under a "2026" title. This supports A's claim that Kiplinger published 6%–7% for 2027, but the date is unconfirmed.
- Kiplinger's 6–7% sits below TR's Am Law 100 growth (9.4–9.7%) and near TR's all-segment growth (7.1–7.3%). It is a general business-cost editorial forecast, not a segment forecast.

### Gaps
- The exact publication date, and confirmation on kiplinger.com that the line refers to 2027.

## 6. PERSUIT, "7 Key Trends in Law Firm Rate Negotiations in 2026"

### Takeaway
The report exists; it appeared as Above the Law sponsored content in Feb 2026. The **+11.8% average US proposed increase and +14.1% US Global 50 figures are Unverifiable**: no search excerpt contained them, and abovethelaw.com was blocked. I found no approved-vs-proposed figure.

### Cited Findings
- The report is real and is "drawing on proprietary PERSUIT data," examining "seven trends shaping rate negotiations" — [Above the Law (sponsored), Feb 2026, "7 Key Trends In Law Firm Rate Negotiations"](https://abovethelaw.com/2026/02/7-key-trends-in-law-firm-rate-negotiations/)
- The search found no source for 11.8%, 14.1% or "Global 50" — see the same URL. A related PERSUIT piece appears at [Above the Law, Mar 2026](https://abovethelaw.com/2026/03/how-law-firm-pricing-power-really-works-and-why-negotiation-alone-is-no-longer-enough/).

### Inferences
- C's statement that "No 2026 dataset publishes requested versus approved increase percentages" is consistent with what I found, but it is not proven.

### Gaps
- PERSUIT's actual figures. The primary page was blocked.

## 7. BLS Producer Price Index, Offices of Lawyers (October 2026)

### Takeaway
The October 2026 all-services level of **339.003 is Verified via FRED (search excerpt)**. FRED marks it preliminary, last updated Nov 13, 2026. October 2026 PPI data were released Nov 13, 2026, before the Dec 8 research date. The October 2025 base (318.794) and all sub-index levels are **Unverifiable** because bls.gov and FRED were blocked. Every percentage in A's table is arithmetically consistent with its own index levels.

### Cited Findings
- **Oct 2026 = 339.003.** FRED lists PPI by Industry: Offices of Lawyers (PCU541110541110) at 339.003 for Oct 2026, not seasonally adjusted, Dec 1996=100, last updated Nov 13, 2026, next release Dec 15, 2026 — [FRED PCU541110541110](https://fred.stlouisfed.org/series/PCU541110541110) (search excerpt). The BLS legal-services table marks the October values preliminary — [BLS Mid-Atlantic, PPI Legal Services table](https://www.bls.gov/regions/mid-atlantic/data/producerpriceindexlegal_us_table.htm) (search excerpt).
- **Release date: Verified via excerpt.** October 2026 PPI was released at 8:30 a.m. ET on Friday, Nov 13, 2026 (final demand +0.3% m/m SA, +6.5% y/y). November PPI is scheduled for Dec 15, 2026 — [BLS PPI release schedule](https://www.bls.gov/schedule/news_release/ppi.htm); [BLS TED, "Producer Price Index up 6.5 percent for the year ended October 2026"](https://www.bls.gov/opub/ted/2026/producer-price-index-up-6-5-percent-for-the-year-ended-october-2026.htm)
- **Series ID:** A cites "PCU5411--5411--". FRED's ID for the same industry index is PCU541110541110. A's level matches FRED's, so this is a labeling difference, not an error.
- **Arithmetic check of A's table (my calculation from A's index levels):**
  - all services: 339.003/318.794 = +6.3% ✓
  - business and commercial: 212.019/195.833 = +8.3% ✓
  - bankruptcy and other business/commercial: 214.064/196.850 = +8.7% ✓
  - real estate: 312.847/290.992 = +7.5% ✓
  - civil negligence: 255.967/242.036 = +5.8% ✓
  - tax: 225.714/210.976 = +7.0% ✓
  - IP: 197.754/186.034 = +6.3% ✓
  - labor and employment: 149.308/141.156 = +5.8% ✓
  - wills/estates: 285.134/268.544 = +6.2% ✓

  These checks confirm internal consistency only, not the levels themselves.

### Inferences
- A's statement that "The latest October observations were preliminary as of the research date" matches FRED and BLS labeling.
- Caution: October 2025 fell during the fall 2025 federal shutdown, so BLS data for that month may have been collected or published late. Check the October 2025 base value directly before relying on the +6.3% figure.

### Gaps
- The October 2025 level (318.794) and all sub-index levels. bls.gov and FRED were blocked, and no excerpt showed them.

## 8. Citi Hildebrandt 2027 Client Advisory and the Managing Partner Forum survey

### Takeaway
I found no 2027 Citi Hildebrandt Client Advisory as of Dec 8, 2026; the citibank.com law-firm group page had no 2027 content. Prior editions were released Dec 5, 2024 (2025 edition) and Dec 11, 2025 (2026 edition), so a release in mid-December 2026 is likely. C's statement on this point is **Verified**. The Managing Partner Forum figures (41% plan 4–6%, 27% plan 7%+) are **Unverifiable**.

### Cited Findings
- 2026 edition released Dec 11, 2025 — [Business Wire, Dec 11, 2025](https://www.businesswire.com/news/home/20251211402428/en/Citi-Hildebrandt-Client-Advisory-Reports-Expected-Strong-End-to-2025-and-Optimism-for-2026-for-Law-Firm-Industry)
- 2025 edition released Dec 2024 — [Citigroup press release](https://www.citigroup.com/global/news/press-release/2024/2025-citi-hildebrandt-client-advisory-reports-growth-driven-by-increasing-demand)
- No 2027 edition surfaced in search or on the [Citi Private Bank law firm group page](https://www.privatebank.citibank.com/insights/law-firm-group) (fetched Dec 8, 2026).
- Managing Partner Forum: no excerpt found — [MPF webinars 2026](https://www.managingpartnerforum.org/index.cfm/webinars/mpf-webinars-2026/) (not fetched).

### Inferences
- Report B lists "Citi Hildebrandt" among its sources and paraphrases regulatory-practice commentary. If that commentary was presented as 2027 advisory content, it cannot come from a 2027 edition. It most likely comes from the 2026 edition.

### Gaps
- MPF survey primary text.

## 9. Other published 2027 forecasts or announced 2027 increases

### Takeaway
Valeo Partners sells a "2024–2026 (plus 2027 Forecast) AmLaw 200 Hourly Rate Report," listed Oct 23, 2026, but its forecast figures are paywalled. The Law.com piece "The decoupling of legal value: planning for 2027 rates" (Nov 12, 2026) exists at its URL path but is behind a login, so its content is unverifiable. Apart from Kiplinger's 6–7%, I found no free numeric 2027 forecast.

### Cited Findings
- Valeo's report title is "Valeo 2024–2026 (plus 2027 Forecast) AmLaw 200 Hourly Rate Report," which "details average billed rates of Attorneys at the 200 largest US law firms." The Comprehensive Edition costs $49,995 and the Summary Edition $19,995. Search results for these reports are dated October 23, 2026 — [Valeo product page](https://www.valeopartners.com/product/valeo-2024-2026-and-2027-forecast-amlaw-200-hourly-rate-report-comprehensive-edition/). No forecast percentage is public.
- Law.com, Nov 12, 2026: the URL redirects to the store.law.com login, so content is unverifiable — [Law.com](https://www.law.com/2026/11/12/the-decoupling-of-legal-value-planning-for-2027-rates/)
- Context for 2027 (Am Law 100 data, secondhand): the ABA Journal, citing a Law.com survey, reports that most Am Law 100 firms saw "no change in client pushback" on rate increases, and that a LawVision principal tied rate escalation partly to AI costs — [ABA Journal, "Rising AI expenses could hinder BigLaw performance, new survey shows"](https://www.abajournal.com/news/article/rising-ai-expenses-could-hinder-biglaw-performance-new-survey-shows) (excerpt; date not confirmed).
- I found no Bloomberg Law or Reuters article giving a numeric 2027 rate forecast or a named firm's 2027 increase.

### Inferences
- As of Dec 8, 2026, the only public numeric 2027 forecast I could find is Kiplinger's 6–7%, from a secondary copy. Everything else is either 2026 actuals used as a proxy or a paywalled forecast (Valeo).

### Gaps
- Valeo's 2027 forecast numbers, the Law.com article content, and any named-firm 2027 rate letters.

---

## Scorecard by report (claims within this researcher's scope)

| Claim | A | B | C | Verdict |
|---|---|---|---|---|
| TR worked rates 7.1% / AL100 9.7% / SH 7.2% / midsize 5.4% | 7.1% ✓ | ✓ | ✓ | Verified (TR, Oct 28, 2026) |
| Inflation 3.1% | — | "Core PCE" ✓ | "2026 actual" ✗ label | Verified as Core PCE as of March 2026 |
| $800 / $720 | — | ✓ | — | Verified |
| $786→$673→$613→$553 funnel | — | presented as current | — | Corrected: 2026 Rates Report, June 2025 data |
| +137.9% rates vs +10.5% demand since 2006 | — | ✓ | — | Verified |
| Realization 89.4/86.6, 93.5/91.4, 94.2/92.4 | — | ✓ | ✓ (AL100, SH) | Verified (Q2 2026) |
| AL100 −1.5 pts realization | — | ✓ | ✓ but cites LawVision | Verified; primary source is TR |
| 184 firms | — | ✓ | ✓ | Verified (2026 edition: 195 firms) |
| 2026 edition AL100 9.4 / SH 7.2 / midsize 6.0 | — | — | ✓ | Verified; 2027 edition implies revised 2025 SH 7.0% |
| LFFI Q3: 7.3%, 60→54, demand 3.2%, direct 8.9%, overhead 8.1% | 7.3% ✓ | — | ✓ | Verified (Nov 3, 2026) |
| LFFI Q3 AL100 9.4% / midsize 5.4% | — | — | ✓ | Verified (TR analysis, Nov 18, 2026) |
| 7.3% "all-time high" | — | — | conflict claimed | Corrected: TR says rates "holding at all-time highs" (levels) |
| Tech/KM +10.3% | — | — | ✓ (attributed to Rates Report) | Verified; it is in the Rates Report, not LFFI Q3 |
| WF Q1 standard +11.4% | — | ✓ (Q1) | — | Verified via excerpt (Q1 only) |
| WF H1 realized 7.3% vs 9%, WIP +17.7%, revenue +12.4%, comp +8.9%, collections −5% | — | ✓ | ✓ | Verified via excerpt |
| WF H1 demand +4.8% | — | — | — | Unverifiable (Q1 demand was 4.5%) |
| WF FY2025 standard +9.6% | — | — | — | Verified via excerpt |
| LawVision 59%, 44%, 27%, 71%, n=77/80 | ✓ claimed | — | ✓ claimed | Unverifiable (site 403); figures internally consistent |
| ALM ~80% same or higher | — | — | ✓ claimed | Unverifiable; consistent with 59% plus about 20% faster |
| Kiplinger 6–7% for 2027 | ✓ | — | not found by C | Partially verified (secondary reprint excerpt) |
| PERSUIT 11.8% / 14.1% | ✓ claimed | — | — | Unverifiable |
| PPI Oct 2026 339.003; +6.3% | ✓ | — | — | Level verified via FRED excerpt; Oct 2025 base and sub-indices unverifiable; arithmetic consistent |
| Oct 2026 PPI released by Dec 8 | ✓ (prelim.) | — | — | Verified (released Nov 13, 2026) |
| Citi Hildebrandt 2027 not yet out | — | — | ✓ | Verified (not found as of Dec 8) |
| MPF 41% (4–6%) / 27% (7%+) | — | — | ✓ claimed | Unverifiable |
| Valeo 2027 forecast exists | — | — | ✓ | Verified (product listed Oct 23, 2026); figures paywalled |
