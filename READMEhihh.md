# Anambra State procurement analysis

An interactive analysis of 182 public tenders from Anambra State, Nigeria, dated 2013 to 2025.

**Question:** what does the state plan to buy, how competitive is the bidding, and can the published budgets be trusted?

## Findings

1. **The published budgets cannot be added up.** They total ₦991.4bn, and 30 records account for 96% of that. Seventeen road tenders in 2022 each list exactly ₦50bn (₦850bn together), while the state's whole revised 2022 budget was about [₦170bn](https://nairametrics.com/2022/05/25/anambra-to-source-40-of-revised-2022-budget-from-capital-market-to-fund-major-projects). The likely cause is a ministry-wide allocation repeated on each tender.
2. **Project-level budgets total ₦34.8bn** across 149 tenders. Works & Infrastructure (₦15.7bn) and Housing (₦10.1bn) make up 74%. The ten largest projects make up 64%.
3. **31% of tenders had one bidder** (53 of 169 with a recorded count). Direct procurement accounts for 40 of the 53. Another 12 were selective tenders, where several firms could have been invited.
4. **Bidders get less time outside open tendering.** The median bid window is 31 days for open tenders, 15 for selective and 8.5 for direct.

## Cleaning

| Issue | Records | Treatment |
|---|---|---|
| Blank rows | 25 | Removed |
| Shared budget ceilings | 30 | Flagged, left out of budget totals |
| Budget of ₦0 or ₦1 | 3 | Treated as missing |
| Bid period stored as a negative number | 84 | Recalculated from the dates |
| Broken dates (`:00Z`) | 1 to 35 per date column | Treated as missing |
| Impossible dates (year 20214, contracts ending before they start) | A few | Durations left blank |
| No usable date at all | 1 | Year (2022) taken from its title |
| Bidder count of 0 | 13 | Treated as not recorded |
| HTML codes such as `&amp;` | 40 or more | Converted to normal text |
| Missing or generic titles | 30 or more | Filled from the budget title where possible |
| Possible duplicates | 2 pairs | Flagged and kept |

A shared ceiling is an amount of ₦200m or more that one ministry repeats at least three times, or any amount of ₦50bn or more.

## Limits

- Amounts are planned budgets, not contract awards or payments.
- 118 of the 182 tenders are from 2022, and all 41 from 2019 are Housing. Year-to-year changes partly reflect which records are included.
- The flags describe data quality. They are not evidence of wrongdoing.
- The dashboard is a fixed snapshot and does not update itself.

## Files

- `anambra-dashboard.html`: the dashboard, in one file with no dependencies
- `anambra_procurement_clean.csv`: the cleaned data
- `anambra_procurement_analysis.xlsx`: summary tables with live formulas

## Tools

Python (pandas, openpyxl) for cleaning and analysis. HTML, CSS and JavaScript for the dashboard.

Source: Anambra State e-procurement records in the Open Contracting Data Standard format.

## Adding the dashboard to a website

Upload `anambra-dashboard.html` with the site's other files, then link to it or embed it:

```html
<iframe src="anambra-dashboard.html" title="Anambra procurement dashboard" style="width:100%;height:900px;border:0"></iframe>
```
