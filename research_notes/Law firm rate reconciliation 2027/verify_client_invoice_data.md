# Verification of client-invoice rate datasets (Brightflag, Wolters Kluwer LegalVIEW, LexisNexis CounselLink), 2025-2026

Prepared December 8, 2026. Report keys: A = other LLM's PDF, B = other LLM's Word doc, C = Claude's report.

Access log:
- brightflag.com: fetched in full (curl, HTTP 200). The 2026 report's tier, metro, UK and staffing figures are in chart images, not the page text. I downloaded and read the chart images directly.
- lexisnexis.com: fetched in full (HTTP 200). This covers the CounselLink mid-year post and the April 22, 2026 press release.
- complexdiscovery.com: fetched in full (HTTP 200).
- www.wolterskluwer.com: blocked. curl returned HTTP 403 with a Cloudflare "Just a moment..." challenge. WebFetch failed with a DNS error (ENOTFOUND). So I could not read the WK Q4 2026 page, the WK 2026-2 page or the WK Sept. 9 article directly. WK figures below come from (a) ComplexDiscovery's July 31, 2026 write-up of LegalVIEW 2026-2, which I fetched in full, and (b) search-result excerpts of the WK Q4 page and the Oct. 29 press release, which are weaker.
- financialcontent.com, bcgsearch.com, inhouseblog.com: connection refused (not on the allowlist). I could not fetch them.

Primary URLs:
- Brightflag 2026 report, "Law Firm Billing Rates Report: Trends & Drivers within the Am Law 100". Page metadata: datePublished 2026-10-14. https://brightflag.com/asset/law-firm-rates-report/
- Brightflag chart images (uploaded Oct. 2026):
  - https://brightflag.com/wp-content/uploads/2026/10/Rate-by-Role-R4-resize.jpg
  - https://brightflag.com/wp-content/uploads/2026/10/Partner-Rate-by-Metro-Area-2026-resize.jpg
  - https://brightflag.com/wp-content/uploads/2026/10/Percentage-of-Time-Billed-at-Partner-Level-2026-resize.jpg
  - https://brightflag.com/wp-content/uploads/2026/10/AmLaw100-UK-Comparison_R2-1536x864.jpg
- Brightflag 2025 rate-increase blog. Published 2025-11-02, modified 2026-04-01. https://brightflag.com/resources/law-firm-billing-rates/
- CounselLink 2026 mid-year post, dated September 10, 2026. https://www.lexisnexis.com/community/insights/legal/counsellink/b/counsellink/posts/outside-counsel-billing-rates-still-climbing-2026
- CounselLink 2026 Trends Report press release (2025 data), April 22, 2026. https://www.lexisnexis.com/community/pressroom/b/news/posts/lexisnexis-counsellink-releases-2026-trends-report-as-rising-rates-and-big-law-share-of-wallet-continue-to-climb
- ComplexDiscovery on LegalVIEW 2026-2, Jul. 31, 2026. https://complexdiscovery.com/one-benchmark-three-directions-2026-legal-rates-rise-flatten-and-fall-at-once/
- ComplexDiscovery on LegalVIEW 2025-2, Dec. 17, 2025. https://complexdiscovery.com/law-firm-rates-at-a-crossroads-why-2026-will-demand-a-new-strategy-for-legal-spend/

## Brightflag 2026 headline, tier, practice, staffing and UK claims

### Takeaway
The headline, the top-25 and M&A/corporate figures, and the AI-staffing and UK percentages are all verified on Brightflag's own page (Oct. 14, 2026). The tier table in Report A is wrong in nine of its twelve cells: only the 1-25 partner and associate figures and the 76-100 partner figure match. Brightflag's chart gives:

| Tier | Partner | Associate | Paralegal |
|---|---|---|---|
| 1-25 | $1,909 | $1,208 | $521 |
| 26-50 | $1,407 | $927 | $459 |
| 51-75 | $906 | $767 | $287 |
| 76-100 | $1,004 | $726 | $518 |

Brightflag does not publish the "associates 54.8% of hours" figure that Report B uses.

### Cited Findings
- **Blended rate (A, B, C): Verified.** The Am Law 100 blended rate is $1,248, up 8.1%. Prior years: 8.3% in 2025 and 10% in 2024. Quote: "The blended hourly rate among the Am Law® 100 rose by 8.1% in 2026, reaching $1,248 per hour. This increase is roughly in line with the 8.3% year-over-year increase seen in 2025. It continues a three-year trend beginning with 2024's 10% hike." — [Brightflag, Oct. 14, 2026](https://brightflag.com/asset/law-firm-rates-report/)
- **Period (A, C): Verified.** The 2026 figures cover Jan. 1 to Jun. 30, 2026; other years use full-year data, and all figures are billed rates. Quote: "For the 2026 analysis, billed rates from January 1 through June 30, 2026 were included. For other years, full-year data were used." — [Brightflag](https://brightflag.com/asset/law-firm-rates-report/)
- **Top-25 rates (A, B, C): Verified.** Quote: "partners at the top 25 firms charged an average of $1,909 per hour—a 16.7% increase over 2025, and nearly double the $1,004 average charged by partners at firms ranked 76–100… associates at top 25 firms billed $1,208 per hour." — [Brightflag](https://brightflag.com/asset/law-firm-rates-report/)
- **Tier table (Report A, p. 4-5, citing "Brightflag, 2026 rates by role and firm tier, chart"): Wrong except three cells.** Source is the chart "Rate by Role & Am Law Tier — 2026". — [Brightflag chart](https://brightflag.com/wp-content/uploads/2026/10/Rate-by-Role-R4-resize.jpg)

  | Tier | Report A (partner / associate / paralegal) | Brightflag chart | Verdict |
  |---|---|---|---|
  | 1-25 | $1,909 / $1,208 / $641 | $1,909 / $1,208 / $521 | Paralegal Corrected to $521 |
  | 26-50 | $1,695 / $1,139 / $461 | $1,407 / $927 / $459 | All three Corrected |
  | 51-75 | $971 / $778 / $379 | $906 / $767 / $287 | All three Corrected |
  | 76-100 | $1,004 / $828 / $306 | $1,004 / $726 / $518 | Associate and paralegal Corrected |

  - Note that the chart's 76-100 paralegal rate ($518) is higher than 26-50 ($459) and 51-75 ($287). That is unusual but is what the chart shows.
  - Report A's own text "An associate in the top 25 cost $204 more per hour than [a 26-50 partner?]" should be rechecked against the corrected values.
- **M&A and corporate partners (B, C): Verified.** Quote: "M&A partners at top-25 firms billed $2,089 per hour, a 13.3% increase from 2025. Corporate partners followed at $1,940 per hour, which represented a 14.6% increase year-over-year." — [Brightflag](https://brightflag.com/asset/law-firm-rates-report/)
  - Brightflag's 2025 blog gives top-25 M&A partners at "$1,680 per hour" in 2025 — [Brightflag 2025 blog](https://brightflag.com/resources/law-firm-billing-rates/)
  - $2,089 / 1.133 = about $1,844, which matches the $1,843 base Report C mentions. The $1,680 figure in the 2025 blog likely reflects an older vintage. Report C was right to flag the base as uncertain.
- **Am Law 101-200 decline (B, C): Verified.** Quote: "2026 marked the first year since we began tracking data in 2021 where firms in the Am Law® 101–200 tier show a statistically significant decrease in rates." Brightflag publishes no magnitude. — [Brightflag](https://brightflag.com/asset/law-firm-rates-report/)
- **Partner share of hours (B): Verified, with Brightflag's wording.** Partners billed 33.1% of hours at the top 25 firms and 47.5% at firms ranked 76-100. Chart "Percentage of Time Billed at Partner Level 2026" shows partner shares of 33.1% (1-25), 27.5% (26-50), 42.5% (51-75) and 47.5% (76-100). — [Brightflag chart](https://brightflag.com/wp-content/uploads/2026/10/Percentage-of-Time-Billed-at-Partner-Level-2026-resize.jpg)
- **"Associates 54.8% of hours" (B): Unverifiable / not in Brightflag.** The figure does not appear in the page text or the 2026 charts. Brightflag's chart shows 66.9% "Other Fee Earner" time at the top 25, which covers associates, paralegals and others combined. — [Brightflag chart](https://brightflag.com/wp-content/uploads/2026/10/Percentage-of-Time-Billed-at-Partner-Level-2026-resize.jpg)
- **Hours per matter (B): Verified.** Quote: "The average number of hours billed per matter fell from 98.8 in 2025 to 59.2 in 2026—a significant 40% reduction." — [Brightflag](https://brightflag.com/asset/law-firm-rates-report/)
- **Junior staffing (B): Verified.** Quote: "0.85 junior associates staffed on each matter in 2026—a 23.4% decline from 2025." — [Brightflag](https://brightflag.com/asset/law-firm-rates-report/)
- **UK offices (B): Verified.** UK partner medians were 27% lower, associates 21% lower and paralegals/law clerks 29% lower, FX-adjusted. — [Brightflag](https://brightflag.com/asset/law-firm-rates-report/)
  - The chart "Am Law 100 UK Office Rate Comparison 2026" gives medians, which reconcile to the percentages:

    | Role | Am Law 100 | UK offices |
    |---|---|---|
    | Partner | $1,557 | $1,135 |
    | Associate | $1,095 | $858 |
    | Paralegal / law clerk | $451 | $316 |

    — [Brightflag chart](https://brightflag.com/wp-content/uploads/2026/10/AmLaw100-UK-Comparison_R2-1536x864.jpg)
  - Out of scope for a US-only report.

### Inferences
- These are medians, not averages. The overall Am Law 100 median partner rate in H1 2026 is $1,557, a useful all-tier partner benchmark that none of the three reports uses.
- Report B's "Brightflag 2026–2027 report" label is loose. The report covers H1 2026 billed data and contains no 2027 forecast.

### Gaps
- Brightflag publishes no 2025 tier-by-role values or 2026 percentage changes by tier other than the top 25. Increases by tier cannot be computed from Brightflag's public material.

## Brightflag metro partner rates: Report A vs Report B, and the "$1,242" figure

### Takeaway
Both reports are wrong for six of the ten metros. Brightflag's own 2026 metro chart shows these 2026 partner rates:

| Metro | Brightflag 2026 |
|---|---|
| New York | $2,038 |
| Chicago | $1,907 |
| Los Angeles | $1,753 |
| San Francisco | $1,588 |
| Washington | $1,465 |
| Boston | $1,418 |
| Baltimore | $1,310 |
| Seattle | $1,248 |
| Atlanta | $1,204 |
| Kansas City | $823 |

Only NY, Chicago, LA and KC are right in Report A (2026 column) and Report B. The $1,354 / $1,347 / $1,328 / $1,242 / $1,175 / $953 values that Report B presents are not 2026 figures. Whether they are Brightflag's 2025 values could not be confirmed because the 2025 metro exhibit is no longer online at the fetched URLs.

### Cited Findings
- **Brightflag 2026 metro chart.** Chart "Partner Rate by Metro Area 2026" lists the values in the table above. — [Brightflag chart](https://brightflag.com/wp-content/uploads/2026/10/Partner-Rate-by-Metro-Area-2026-resize.jpg); page text confirms NY $2,038, Chicago $1,907, LA $1,753, KC $823 — [Brightflag](https://brightflag.com/asset/law-firm-rates-report/)
- **Report A, Section 8 table (2026 column): Corrected for six metros.**

  | Metro | Report A 2026 | Brightflag 2026 | Report A's change | Correct change if A's 2025 values hold |
  |---|---|---|---|---|
  | Washington, DC | $1,682 | $1,465 | +24.2% | +8.2% |
  | San Francisco | $1,586 | $1,588 | +19.4% | +19.6% |
  | Boston | $1,507 | $1,418 | +11.9% | +5.3% |
  | Seattle | $1,261 | $1,248 | +7.3% | +6.2% |
  | Baltimore | $1,229 | $1,310 | -1.0% | +5.5% |
  | Atlanta | $1,031 | $1,204 | +8.2% | +26.3% |

  - Report A's claims that DC was "the fastest increase" and that "Baltimore's average fell slightly" are Wrong under the correct 2026 values.
  - San Francisco is off by only $2, but the published value is $1,588.
- **Report A's NY, Chicago, LA and KC 2026 values: Verified** — [Brightflag](https://brightflag.com/asset/law-firm-rates-report/)
- **Report A's 2025 values for NY, Chicago and LA ($1,795 / $1,697 / $1,601): consistent with Brightflag's own text.** Brightflag says the three cities' "rates rose by an average of 11.9% compared to 2025." Sum of 2026 values = $5,698; sum of A's 2025 values = $5,093; ratio = +11.9%. — [Brightflag](https://brightflag.com/asset/law-firm-rates-report/)
- **Report B's metro table: Wrong for six metros.** B presents DC $1,354, Boston $1,347, SF $1,328, Baltimore $1,242, Seattle $1,175 and Atlanta $953 as the current figures ("H1 2025 Brightflag Am Law 100 baseline") alongside 2026 values for the other cities. Brightflag's actual 2026 values are DC $1,465, Boston $1,418, SF $1,588, Baltimore $1,310, Seattle $1,248 and Atlanta $1,204. B also labels the 2025 values "H1 2025", but Brightflag's prior years are full-year data ("For other years, full-year data were used"). — [Brightflag](https://brightflag.com/asset/law-firm-rates-report/)
- **Report B's KC 2025 value: possible inconsistency.** B lists KC as $823 (2026), "up from $790". Report A's 2025 column agrees on $790.
- **Report C:** gives only NY, Chicago, LA and KC for Brightflag, which is correct. It shows "n/a" for the other six metros, which is now fillable from the chart above.
- **"$1,242 average partner rate" (Report C table, sourced to Major, Lindsey & Africa 2026; flagged as possibly a Brightflag mix-up): Unverifiable.**
  - It cannot be Brightflag's 2026 Baltimore figure, which is $1,310.
  - Reports A and B both list $1,242 as Baltimore 2025, but I could not fetch the Brightflag 2025 metro exhibit. The 2025 blog says only that "rates in New York are more than double those charged in Kansas City" and names no Baltimore value — [Brightflag 2025 blog](https://brightflag.com/resources/law-firm-billing-rates/)
  - BCG Search and InHouseBlog (the secondary sources) were not reachable.
  - Coincidence to note: Brightflag's 2026 Seattle partner value ($1,248) equals the 2026 Am Law 100 blended rate ($1,248). Blog mix-ups between metro and blended figures are plausible.

### Inferences
- Report A's 2026 values for DC, SF, Boston, Seattle, Baltimore and Atlanta do not appear in any Brightflag material I could access. They look fabricated or taken from another source, and its 2027 projections for those cities inherit the error.
- Report B appears to have taken 2025 values from a secondary source (likely BCG Search) for six cities and mislabelled them as current.

### Gaps
- I could not verify the Brightflag 2025 metro values for DC, SF, Boston, Seattle, Baltimore, Atlanta or KC. The 2025 report PDF/exhibit and the BCG Search page were not reachable.
- I could not determine whether "$1,242" is Brightflag 2025 Baltimore or an MLA survey figure. The MLA page was not checked because it is not on the allowed list.

## Wolters Kluwer LegalVIEW Insights 2026 Q4 and 2026-2

### Takeaway
The Q4 figures (IP +13.9% / +4.7%, health care +10.0%, Am Law 26-50 +9.1% / +8.8%) are consistent across search excerpts of WK's Q4 page and the Oct. 29, 2026 press release. They could not be read on the primary page because wolterskluwer.com is behind a Cloudflare 403. Several "Q4" figures in the reports actually come from LegalVIEW 2026-2 (published July 27, 2026; YTD through March 2026), which ComplexDiscovery documents in detail:

| Figure | Value |
|---|---|
| Regulatory and compliance | -0.9% |
| Am Law 151-200 associates | -10.2% |
| San Francisco / Chicago / Philadelphia / Boston | +17.3% / +13% / +9.8% / +8.8% |
| NY / DC blended | $993 / $979 |
| NY third-quartile partner | $1,949 |
| Manufacturing, 2025 | led all industries |

### Cited Findings
- **Q4 date (C says Oct. 23; B says Oct. 29): Partly verified.** The press release is dated Oct. 29, 2026 per the FinancialContent/BusinessWire URL slug "bizwire-2026-10-29-wolters-kluwer-legalview-insights-finds-billing-rates-tell-only-part-of-the-legal-cost-story". — [FinancialContent](https://www.financialcontent.com/article/bizwire-2026-10-29-wolters-kluwer-legalview-insights-finds-billing-rates-tell-only-part-of-the-legal-cost-story) (URL from search; fetch not allowed)
  - The Q4 report page's own date (Oct. 23?) is Unverifiable because the page was blocked. — [WK Q4 page](https://www.wolterskluwer.com/en/expert-insights/legalview-insights-2026-q4-outside-counsel-rates)
  - Safe citation: "LegalVIEW Insights 2026 Q4; press release Oct. 29, 2026."
- **IP rates (A, B, C): Verified at the search-excerpt level.** IP partners rose 13.9% YTD against a 5.0% historical YTD average; IP associates rose 4.7%. Excerpt: "IP partner rates are up 13.9% YTD, compared with a 5.0% historical YTD average, while IP associate rates are up just 4.7%." — [WK Q4 page](https://www.wolterskluwer.com/en/expert-insights/legalview-insights-2026-q4-outside-counsel-rates) (search excerpt only)
- **Health care and Am Law 26-50 partners (B, C): Verified at the search-excerpt level.** Excerpt: "In 2026 YTD, health care partner rates increased 10.0%, Am Law 26–50 partner rates increased 9.1%, and intellectual property partner rates increased 13.9%, all above their respective historical YTD trends." The excerpt also says health care and tech & telecom "were the only industries running above historical trends for both partners and associates." — [WK Q4 / Oct. 29 press release](https://www.financialcontent.com/article/bizwire-2026-10-29-wolters-kluwer-legalview-insights-finds-billing-rates-tell-only-part-of-the-legal-cost-story) (search excerpt)
- **Am Law 26-50 associates +8.8% (C):** Not seen in any excerpt I obtained. Unverifiable.
- **Tech & telecom partners +8.2% (B):** Not seen in any excerpt. Unverifiable.
  - For comparison, LegalVIEW 2026-2 (through March) had tech & telecom at 9.5% and health care at 11.1%. Quote: "Health care is tracking an 11.1 percent increase against 7.3 percent last year, and technology and telecom 9.5 percent against 6.4 percent." — [ComplexDiscovery, Jul. 31, 2026](https://complexdiscovery.com/one-benchmark-three-directions-2026-legal-rates-rise-flatten-and-fall-at-once/)
  - A Q4 value of 10.0% for health care is plausible as a later YTD reading. These are different periods, not a contradiction.
- **Regulatory and compliance -0.9% (C): Verified, but the source is LegalVIEW 2026-2 (July 27, 2026), not Q4.** Quote: "Regulatory and compliance rates slipped 0.9 percent, which the report ties to a softer enforcement climate in 2025." — [ComplexDiscovery](https://complexdiscovery.com/one-benchmark-three-directions-2026-legal-rates-rise-flatten-and-fall-at-once/)
  - Note the quote's wording ("softer enforcement climate in 2025"). The period may be 2025 rather than 2026 YTD, so treat it as ambiguous.
- **Am Law 151-200 associates -10.2% (C): Verified, but the source is LegalVIEW 2026-2, three months of 2026 data.** Report C cites it to "2026 Q4" in one place. Quote: "rates at Am Law 151 to 200 firms fell from an average of $434 an hour to $390." — [ComplexDiscovery](https://complexdiscovery.com/one-benchmark-three-directions-2026-legal-rates-rise-flatten-and-fall-at-once/)
- **City growth (C): Verified, source LegalVIEW 2026-2, through March 2026.** Quote: "San Francisco did, at 17.3 percent through March, followed by Chicago at 13 percent, Philadelphia at 9.8 percent and Boston at 8.8 percent. Los Angeles went nearly flat at 0.3 percent." — [ComplexDiscovery](https://complexdiscovery.com/one-benchmark-three-directions-2026-legal-rates-rise-flatten-and-fall-at-once/)
  - Los Angeles at +0.3% is new information that none of the reports gives.
- **NY and DC blended, NY third-quartile partner (C): Verified, source LegalVIEW 2026-2.** Quote: "New York City and Washington hold the highest blended rates… at $993 and $979… with third-quartile New York partner rates at $1,949." — [ComplexDiscovery](https://complexdiscovery.com/one-benchmark-three-directions-2026-legal-rates-rise-flatten-and-fall-at-once/)
- **SF third-quartile partner $1,504 (C): Unverifiable.** It does not appear in the ComplexDiscovery text. C's source for it is Legal.io (not fetched).
- **Manufacturing among highest-increase industries in 2025 (A, C): Verified, and stronger than stated: manufacturing led all industries.** Quote: "Manufacturing led all industries in 2025 with a reported 12.2 percent average rate increase. Its average blended timekeeper rate reached $765 and its third-quartile partner rate reached $1,340… moderating in 2026… manufacturing to 8.6 percent year-to-date." — [ComplexDiscovery on LegalVIEW 2026-2](https://complexdiscovery.com/one-benchmark-three-directions-2026-legal-rates-rise-flatten-and-fall-at-once/)
- **No-rate-change share at the largest companies, 19.8% to 36.9% (C): Verified. The source is LegalVIEW 2025-2 (released Dec. 2025).** Quote: "In 2024, the largest companies had only 19.8% of timekeepers with no rate change. In 2025, that figure rose to 36.9%." The same piece says top-25 firm partner increases fell to a mean of 6.3% in 2025 from 10.4%. — [ComplexDiscovery, Dec. 17, 2025](https://complexdiscovery.com/law-firm-rates-at-a-crossroads-why-2026-will-demand-a-new-strategy-for-legal-spend/)
- **Corporate work (C): Verified.** Corporate work rose 9.9% YTD to a blended $936, with a third-quartile partner rate of $1,469 (LegalVIEW 2026-2). — [ComplexDiscovery](https://complexdiscovery.com/one-benchmark-three-directions-2026-legal-rates-rise-flatten-and-fall-at-once/)

### Inferences
- Several Report C figures (-0.9%, -10.2%, city growth) are correct but should be attributed to LegalVIEW 2026-2 (Jul. 27, 2026, Jan-Mar 2026 data) rather than the Q4 edition.
- Report A cites manufacturing to "LegalVIEW Insights 2026-2", which is correct.
- The 2026-2 data cover only three months. ComplexDiscovery itself warns the figures "may look different in December."

### Gaps
- The WK Q4 page, the WK 2026-2 page and the Sept. 9 article were blocked by a Cloudflare 403 (wolterskluwer.com is allowlisted but challenge-protected). Unconfirmed as a result:
  - the exact Q4 publication date;
  - associates +8.8% (Am Law 26-50);
  - tech & telecom partners +8.2%;
  - SF third-quartile partner $1,504;
  - Report A's "9.2" LegalVIEW patent figure;
  - the 38% vague-task figure.

## LexisNexis CounselLink 2026 Mid-Year Special Edition

### Takeaway
The rate and distribution claims are verified on LexisNexis's Sept. 10, 2026 post. The phrase "highest since 2013" applies to the partner increase. The AFA shares (IP ~22%, L&E 27%) and the realization figures (85.2% / 77.7% / 78.8%) do not appear in any CounselLink material I could access. The 61%-to-40% premium narrowing and privacy +8.4% are 2025 data from the April 2026 Trends Report, not the mid-year edition.

### Cited Findings
- **Partner and associate increases (A, B, C): Verified.** Partners rose 5.6% and associates 7.9% (Jan-Jul 2026 vs the same period of 2025). The partner figure is the "highest increase recorded since LexisNexis CounselLink began tracking this data in 2013." Prior years: 5.1% in both 2024 and 2025. Data are actual paid invoices. — [CounselLink, Sept. 10, 2026](https://www.lexisnexis.com/community/insights/legal/counsellink/b/counsellink/posts/outside-counsel-billing-rates-still-climbing-2026)
  - Report B's "steepest annual increase since tracking began in 2013" for partners is fine.
- **Distribution of partner increases (A, C): Verified.** Quote: "Roughly one in five partners saw no rate increase at all in 2026, while more than 15% experienced a rate decrease… the top 20% posted a median increase of approximately 8%, while the bottom 60% saw median increases of or near zero." — [CounselLink](https://www.lexisnexis.com/community/insights/legal/counsellink/b/counsellink/posts/outside-counsel-billing-rates-still-climbing-2026)
- **Associates at 750+ lawyer firms (A): Verified.** Quote: "At firms with more than 750 lawyers, associate rate increases averaged 11.1%, compared with 7.9% for partners. Among the largest quartile of firms within that group, associate increases reached approximately 14%." — [CounselLink](https://www.lexisnexis.com/community/insights/legal/counsellink/b/counsellink/posts/outside-counsel-billing-rates-still-climbing-2026)
  - Extra figures from the same post:
    - the top-20% of associates had a median increase of 11.4%;
    - some associates billed $2,200 or more, approaching $2,500;
    - senior associates billed at 88% of the partner rate;
    - share of spend: 750+ lawyer firms 50.7% to 52.2%; 50-or-fewer firms 23.2% to 24.3%; 201-750 lawyer firms 16.6% to 14.3% (2024 to 2026).
- **Privacy partners +8.4% in 2025, median above $1,000 (A, C): Verified, but it is 2025 data from the April 22, 2026 Trends Report, not the mid-year edition.** Quote: "Mergers & Acquisitions partner rates increasing 8.8% and Data Privacy rising 8.4%… Data Privacy… median partner rates exceeding $1,000 per hour." — [LexisNexis press release, Apr. 22, 2026](https://www.lexisnexis.com/community/pressroom/b/news/posts/lexisnexis-counsellink-releases-2026-trends-report-as-rising-rates-and-big-law-share-of-wallet-continue-to-climb)
  - The mid-year post says only that Data Privacy and Environmental had "particularly significant" larger increases, with no numbers.
- **Largest-firm premium narrowed from 61% to 40% (C): Verified, as 2025 data from the April 22, 2026 Trends Report.** Quote: "median partner rates 40% higher than those of the next tier, down from 61% in the prior year." — [LexisNexis, Apr. 22, 2026](https://www.lexisnexis.com/community/pressroom/b/news/posts/lexisnexis-counsellink-releases-2026-trends-report-as-rising-rates-and-big-law-share-of-wallet-continue-to-climb)
  - Report C attributes it correctly to the 2026 Trends Report.
- **AFA shares, IP ~22% and L&E 27% (B): Unverifiable.** They do not appear in either LexisNexis page. The only published AFA figure is the overall 2025 share: "8.3% of matters and 6.3% of total spend." — [LexisNexis, Apr. 22, 2026](https://www.lexisnexis.com/community/pressroom/b/news/posts/lexisnexis-counsellink-releases-2026-trends-report-as-rising-rates-and-big-law-share-of-wallet-continue-to-climb)
  - The mid-year post says the full report covers AFA adoption but gives no figures in public text. — [CounselLink](https://www.lexisnexis.com/community/insights/legal/counsellink/b/counsellink/posts/outside-counsel-billing-rates-still-climbing-2026)
  - Sector AFA shares of 22-27% look implausibly high against an overall 8.3%. Treat them as suspect.
- **Realization, M&A 85.2% / litigation 77.7% / L&E 78.8% (B): Unverifiable / not CounselLink.** CounselLink's public material contains no realization metrics. Realization is a firm-side metric (e.g., TR / Wells Fargo), not something client-paid-invoice data measures in this form.

### Inferences
- The partner rise at 750+ lawyer firms (+7.9%) equals the all-firm associate average (+7.9%). That coincidence could cause mix-ups in secondary summaries.

### Gaps
- The full Mid-Year Special Edition PDF (gated) was not obtained. The AFA-by-practice and realization claims can only be confirmed from it, if they exist at all.

## Newer releases (Nov-Dec 2026) with 2027 data

### Takeaway
I found no new rate dataset from any of the three vendors dated after October 2026.

### Cited Findings
- **Brightflag:** the resources hub, fetched Dec. 8, 2026, lists a "2027 Predictions: Brightflag's Kevin Cohn on Legal Ops & Legal Tech" blog and a "2026 Outside Counsel Benchmarking Report" webinar, but no new rate data beyond the Oct. 14, 2026 report. — [Brightflag resources](https://brightflag.com/blog/)
- **LexisNexis:** the newsroom, fetched Dec. 8, 2026, lists items through Dec. 3, 2026, including "Five Predictions for the Legal Office in 2027" (Dec. 2, 2026). None is a CounselLink rate release; the last CounselLink rate item is the Sept. 10 mid-year post. — [LexisNexis newsroom](https://www.lexisnexis.com/community/pressroom/b/news)
- **Wolters Kluwer:** could not check (the site is blocked). LegalVIEW 2025-2 came out in mid-December 2025 (ComplexDiscovery, Dec. 17, 2025), so a LegalVIEW 2026-3 or year-end edition with full-2026 data may appear in mid-to-late December 2026. — [ComplexDiscovery, Dec. 17, 2025](https://complexdiscovery.com/law-firm-rates-at-a-crossroads-why-2026-will-demand-a-new-strategy-for-legal-spend/)

### Inferences
- None of the client-invoice vendors publishes a 2027 rate forecast. Any "2027" figure attributed to Brightflag, WK or CounselLink in the three reports is the report author's own projection.

### Gaps
- The WK newsroom was not checked for Nov-Dec 2026 items (blocked).
