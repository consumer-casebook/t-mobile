# Data collection review — 2026-DEC-04

Reviewed the customer's seven screenshots against the README, then reconciled the 18 uploaded bill PDFs. This review compares supplied records; it does not independently access the signed-in T-Mobile account or establish that the site's history is complete.

## Bill PDF availability — verified 2026-DEC-04

All 18 PDFs in [bills/](bills/) were located and reviewed: monthly issue dates June 11, 2025–November 11, 2026, with no gaps inside that series. Every PDF corresponds to one of the 18 unique bill-availability events in the captures. See [BILL-REVIEW.md](BILL-REVIEW.md) for the linked inventory and itemization. The PDFs confirm a plan change and continued AutoPay discounts, and identify the $9.60 as international calling plus fees. These findings replace the earlier pending-PDF status. Earlier PDF bills are still absent from the uploaded set.

## Capture inventory

Screenshot numbering below follows attachment order and image contents. Images 1–3 show 2026; images 4–5 show the previous-year results; image 6 shows 2024; image 7 shows the filter menu and account overview. The original screenshots were supplied in the conversation and have not been uploaded to this public repository.

| Screenshot | Original filename | Visible contents |
| --- | --- | --- |
| 1 | image(20261204-161941).webp | Current year: December 2–July 2, 2026; 12 rows; footer shows page 1 of 3 |
| 2 | image(20261204-161953).webp | Current year: June 13–February 4, 2026; 12 rows |
| 3 | image(20261204-162005).webp | Current year: January 13 and January 2, 2026; 2 rows |
| 4 | image(20261204-162020).webp | Previous year: January 13, 2026 through July 13, 2025; 12 rows |
| 5 | image(20261204-162029).webp | Previous year: July 3–January 2, 2025; 10 rows |
| 6 | image(20261204-162042).webp | 2024: December 2–February 2; 12 rows; footer shows page 1 of 1 |
| 7 | image(20261204-162237).webp | Account/all lines, all categories; available date filters; current AutoPay confirmation and future bank AutoPay schedule |

The menu offers Last 30 days, Last 90 days, Current year, Previous year, 2024, and 2023. No custom date-range option is visible. Combining the year filters is reasonable for the visible interface.

## Row reconciliation

| Event year | Payment rows | Bill notifications | Other activity | Unique rows |
| --- | ---: | ---: | ---: | ---: |
| 2026 | 12 | 11 | 3 | 26 |
| 2025 | 12 | 7 | 2 | 21 |
| 2024 | 11 | 0 | 1 | 12 |
| Total | 35 | 18 | 6 | 59 |

There are 60 rows across the six history captures before removing overlap. The January 13, 2026 bill appears in both the current-year and previous-year captures. It is one event, not a second bill or payment. The README's separate March 24, 2023 receipt entry is outside these captures and is not included in the table above.

All visible dates, times, payment amounts, payment reference numbers, bill descriptions, line identifiers, and activity categories were compared with the README. No payment amount, date, or reference-number discrepancies were found. One bill row had incomplete columns, as described below.

## Corrections applied

- Replaced the opening grievances with the reviewed version, corrected the date ranges, initially separated the $9.60 amount (subsequent PDF review identifies it as usage and fees), and corrected the voicemail characterization.
- Completed the July 13, 2025 bill row: the screenshot shows the same line as the other bill notices, category Billing, and amount $70.00. The original README contained $70 in its description but left all three corresponding columns empty.
- Removed the repeated January 13, 2026 bill from the previous-year section and documented the source overlap. The current-year copy remains.
- Separated dates from times and activity titles from descriptions where copied text had run together. Source dates and times were preserved.
- Labeled the year groups and identified the extra 2023 receipt as outside the screenshot comparison.
- Removed three exact repeated bank-description lines, one each under February 2026, January 2026, and December 2025. These were duplicate text in the README, not evidence of duplicate bank withdrawals.

## What the captures establish

- Every month of 2025 and 2026 has a payment row. February–December 2024 each have a payment row. The supplied 2024 page has no January payment; do not invent one.
- The December 2024–August 2026 interval has 21 payments: 20 at $70.00 and one at $79.60. The latter is the March 2, 2026 payment.
- September–December 2026 has four payments at $82.00.
- The first visible $82.00 bill notification is August 13, 2026, describing July 12–August 11 usage. The PDF issue date is August 11 and its recurring plan charges are for August 12–September 11, billed in advance. The first $82.00 payment is September 2. Notification dates, PDF issue dates, usage periods, recurring-plan periods, and payment dates must remain distinct.
- The price-guarantee activity is dated August 12, 2026. That entry alone does not prove a plan change; the subsequently uploaded July and August PDFs do document different plan names and net prices for the recurring periods before and after August 12. See BILL-REVIEW.md.
- The $79.60 payment is supported by the February 13, 2026 $79.60 bill notification for January 12–February 11 service. The subsequently uploaded February 11 PDF itemizes the extra $9.60 as $9.00 in international calls plus $0.60 in fees. It is excluded from the recurring refund request.
- The October 22, 2024 adjustment text reports $40 and a resulting $35.81 balance. The November 2, 2024 payment matches that balance.
- The overview explicitly confirms receipt of the December 2, 2026 AutoPay payment and a January 2, 2027 automatic payment scheduled from a bank account. The 18 PDFs additionally establish $10.00 AutoPay discounts on every uploaded bill from June 2025 through November 2026. Earlier enrollment/discount history remains unverified.

## Calculation

The disputed baseline is the customer's stated $60 monthly agreement. Verified 2017 T-Mobile marketing supports the two-line $60 AutoPay offer and customer-controlled pricing representation; see [PUBLIC-SOURCES.md](PUBLIC-SOURCES.md). The account-specific enrollment date and terms remain to be supplied.

| Component | Calculation | Amount |
| --- | --- | ---: |
| Recurring increase, December 2024–August 2026 payment months | 21 × ($70 − $60) | $210.00 |
| Recurring increase, September–December 2026 payment months | 4 × ($82 − $60) | $88.00 |
| Recurring refund requested | $210 + $88 | **$298.00** |
| Identified March 2, 2026 usage/fees; excluded from recurring claim | $9.00 calls + $0.60 fees | $9.60 |
| Total payments above baseline for these 25 months | $1,807.60 − (25 × $60) | **$307.60** |

The separate July–October 2024 $40 recurring difference is treated as covered by the October 22 credit and is not added to the $298 request.

## Remaining gaps and reconciliation items

- **Incomplete bill-notification history:** the supplied captures contain seven 2025 notices (June–December), no January–May 2025 notices, and no 2024 bill notices. These omissions are also present in the screenshots; they were not caused by the README transcription. The captures show 11 notices for 2026 (January–November); no December 2026 notice appears in the December 4 captures. Missing notices do not prove that no bills were issued.
- **January 2024:** absent from the supplied one-page 2024 result. The reason is unknown; check an itemized bill or bank statement if coverage of that month is needed.
- **Earlier irregular amounts:** May 2, 2024 was $66.32 and June 2, 2024 was $63.16, respectively $6.32 and $3.16 above the stated baseline. Obtain itemized bills before calling these plan overcharges.
- **November 2024:** $35.81 paid after the $40 credit implies a pre-credit balance of $75.81 if no other intervening balance movements occurred. A balance is not necessarily that cycle's service charge. Do not automatically classify the implied $15.81 difference from $60 as an overcharge.
- **Bank posting dates:** the representative bank text is dated February 2, 2026, while T-Mobile records the February payment on February 4. These may be bank debit and carrier posting dates for the same payment, but the bank excerpt lacks amounts, so a definitive match is not possible. Both dates are preserved.
- **Original commitment and changes:** obtain the enrollment confirmation, original plan/price-protection terms, earlier pricing/AutoPay records, the June 29, 2026 notice asserted in the August PDF, and any consent or plan-change records. The PDFs confirm the new billed plan and applied discounts, but do not supply the original lifetime-price agreement or customer authorization.

For reconciliation only, the 35 captured payments total $2,432.89 versus $2,100.00 at $60 each, a net cash difference of $332.89, including the now-identified $9.60 usage/fee amount. The $40 credit is already reflected in the reduced November 2024 payment and must not be subtracted again. The additional $25.29 beyond the $307.60 calculation above comprises the unresolved May/June 2024 differences ($9.48) and the conditional November 2024 difference ($15.81). This cash comparison is not an additional established refund demand.
