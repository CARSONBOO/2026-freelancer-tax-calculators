# 2026 Freelancer Tax & Rate Calculators

Free, offline, single-file browser calculators for freelancers, independent contractors, gig workers, and online sellers. Each file in [`calculators/`](calculators/) is a complete HTML page: the stylesheet, fonts, and JavaScript are embedded, so you can download a file, open it in any modern browser, and use it with no internet connection, no install, and no account.

Nothing you type is uploaded or saved. The offline copies in this repository contain no analytics or tracking code.

**Live versions:** [five-buck-shop.pages.dev](https://five-buck-shop.pages.dev/)

**[Browse all 12 free 2026 calculators, downloads & offline demos in one place](https://five-buck-shop.pages.dev/free-2026-tax-calculators/)**

## The calculators

| Calculator | What it does | Live page | Offline file |
|---|---|---|---|
| 2026 1099-NEC Contractor Tax & Set-Aside | Turns 1099-NEC income and business expenses into Schedule C profit, self-employment tax, federal income tax on that profit, and a monthly or quarterly set-aside. | [Open](https://five-buck-shop.pages.dev/2026-1099-nec-contractor-tax-calculator/) | [calculators/2026-1099-nec-contractor-tax-calculator.html](calculators/2026-1099-nec-contractor-tax-calculator.html) |
| 2026 1099-K Gross-to-Net Schedule C Reconciliation | Reconciles Etsy, eBay, Poshmark, Mercari, or Shopify 1099-K gross payments to net Schedule C profit and estimates self-employment tax. | [Open](https://five-buck-shop.pages.dev/2026-1099-k-etsy-ebay-tax-calculator/) | [calculators/2026-1099-k-etsy-ebay-tax-calculator.html](calculators/2026-1099-k-etsy-ebay-tax-calculator.html) |
| 2026 Self-Employment Tax (Schedule SE) | Estimates the 92.35% net earnings, 12.4% Social Security tax up to the $184,500 wage base, 2.9% Medicare tax, 0.9% Additional Medicare Tax, and the deductible half. | [Open](https://five-buck-shop.pages.dev/2026-self-employment-tax-calculator/) | [calculators/2026-self-employment-tax-calculator.html](calculators/2026-self-employment-tax-calculator.html) |
| 2026 Q4 Estimated Tax & Safe Harbor | Estimates 2026 self-employment and federal income tax, compares them with the IRS safe harbor, and shows the payment due January 15, 2027. | [Open](https://five-buck-shop.pages.dev/2026-q4-estimated-tax-calculator/) | [calculators/2026-q4-estimated-tax-calculator.html](calculators/2026-q4-estimated-tax-calculator.html) |
| 2026 Split-Rate IRS Mileage | Applies both 2026 standard mileage rates, 72.5 cents per mile through June 30 and 76 cents from July 1, and compares standard mileage with actual vehicle expenses. | [Open](https://five-buck-shop.pages.dev/2026-irs-mileage-calculator/) | [calculators/2026-irs-mileage-calculator.html](calculators/2026-irs-mileage-calculator.html) |
| 2027 Freelance Hourly Rate & Project Quote | Finds the minimum hourly rate that covers a take-home goal, overhead, and a tax reserve, then quotes a project with a deposit and balance. | [Open](https://five-buck-shop.pages.dev/freelance-hourly-rate-calculator/) | [calculators/freelance-hourly-rate-calculator.html](calculators/freelance-hourly-rate-calculator.html) |
| 2026 Home Office Deduction (Simplified vs. Actual, Form 8829) | Compares the IRS simplified method ($5 per square foot, up to 300 square feet) with the actual-expense method on Form 8829, prorated by months of business use, and shows which gives the larger deduction. | [Open](https://five-buck-shop.pages.dev/2026-home-office-deduction-calculator/) | [calculators/2026-home-office-deduction-calculator.html](calculators/2026-home-office-deduction-calculator.html) |
| 2026 Etsy & Handmade Seller Fee, Profit & Tax | Breaks down Etsy listing, transaction, US payment-processing, and optional Offsite Ads fees, then shows net profit before tax, true profit margin, a tax set-aside, take-home per order, and the break-even sale price. | [Open](https://five-buck-shop.pages.dev/2026-etsy-shopify-profit-margin-calculator/) | [calculators/2026-etsy-shopify-profit-margin-calculator.html](calculators/2026-etsy-shopify-profit-margin-calculator.html) |

The site also has a free [bank CSV to Schedule C categorizer](https://five-buck-shop.pages.dev/) that sorts bank exports by Schedule C line in your browser.

## How to use the offline files

1. Download this repository (green **Code** button, then **Download ZIP**) or download a single file from the `calculators/` folder.
2. Open the `.html` file in Chrome, Firefox, Safari, or Edge.
3. Replace the example figures with your own. Results update as you type.

## 2026 figures used

- Self-employment tax applies to 92.35% of a positive Schedule C net profit, and only when those net earnings are at least $400.
- Social Security portion: 12.4%, up to the 2026 Social Security wage base of $184,500, counting W-2 Social Security wages first.
- Medicare portion: 2.9% of all net earnings. Additional Medicare Tax: 0.9% above $200,000 (Single or Head of Household), $250,000 (Married Filing Jointly), or $125,000 (Married Filing Separately).
- Half of the regular self-employment tax is deductible when figuring income tax.
- 2026 standard deduction: $16,100 Single or Married Filing Separately, $32,200 Married Filing Jointly, $24,150 Head of Household.
- 2026 federal income tax brackets follow IRS Revenue Procedure 2025-32.
- Home office simplified method: $5 per square foot of office space, up to 300 square feet ($1,500 maximum), prorated by the months the space was used for business.
- 2026 standard mileage rates: 72.5 cents per mile for January 1 through June 30, and 76 cents per mile from July 1.

Sources: [Schedule SE instructions](https://www.irs.gov/instructions/i1040sse), [Schedule C](https://www.irs.gov/forms-pubs/about-schedule-c-form-1040), [IRS estimated taxes](https://www.irs.gov/businesses/small-businesses-self-employed/estimated-taxes), [standard mileage rates](https://www.irs.gov/tax-professionals/standard-mileage-rates).

## Worked examples

- **1099-NEC contractor, Single:** $60,000 of 1099-NEC income and $10,000 of expenses gives $50,000 net Schedule C profit, $7,064.78 self-employment tax, $3,396.11 estimated federal income tax, and $10,460.89 total estimated federal tax, or about $871.74 a month.
- **Schedule SE, Single:** $60,000 net profit with no W-2 wages gives $8,477.73 self-employment tax.
- **Freelance rate:** a $60,000 take-home goal, $6,000 overhead, 28% tax reserve, 25 billable hours a week, and 4 weeks off gives 1,200 billable hours, $91,666.67 required gross revenue, and a $76.39 minimum hourly rate. A 20-hour project is quoted at $1,527.78, with a $763.89 deposit at 50%.

- **Home office:** a 150 sq ft office in a 1,500 sq ft home used all 12 months, with $18,000 rent or mortgage interest, $3,600 utilities and internet, $1,800 insurance and repairs, and $250 of direct office expenses, gives $750.00 simplified and $2,590.00 actual (10.0% business use). A 400 sq ft office is capped at 300 sq ft for the simplified method, which gives $1,500.00.
- **Etsy seller:** a $32.00 item plus $5.00 shipping charged to the buyer, with $5.50 actual shipping, $8.00 materials, and $3.00 packaging, gives $37.00 buyer payment, $3.97 Etsy fees, $16.53 net profit before tax (44.7% margin), and a $13.73 break-even item price. With 15% Offsite Ads, fees are $9.52 and net profit is $10.98.

## Limitations

These calculators are planning estimates. They are not tax, legal, or financial advice, do not file taxes, and do not replace a CPA or Enrolled Agent. The tax calculators cover federal tax only and leave out state income tax and tax credits; some leave out the qualified business income (QBI) deduction. Check the IRS sources above or ask a tax professional before relying on a result.

## Optional paid tools

The calculators are free. If you want spreadsheets and offline tools for organizing the records behind these numbers, The Five Buck Shop sells:

- [2026 Schedule C Tax Catch-Up Workbook ($15, 30-day no-questions-asked refund)](https://betteryourlife.gumroad.com/l/2026-schedule-c-tax-catchup)
- [Quote-to-Paid Desk ($5 offline HTML tool, 7-day refund)](https://betteryourlife.gumroad.com/l/quote-to-paid-desk)
- [Offline PDF Desk ($5 offline HTML tool, 7-day refund)](https://betteryourlife.gumroad.com/l/offline-pdf-desk)

## License

[MIT](LICENSE) © 2026 Carson Heinzelman
