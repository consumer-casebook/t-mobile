# Bill PDF review — 2026-DEC-04

Reviewed all **18 original PDFs** in [bills/](bills/), suffixes 50–67, uploaded in repository commit `1f80fd2b008bb4c576d8460791d00e1e4e091962`. Their issue dates run monthly from June 11, 2025 through November 11, 2026. There are no missing monthly PDFs within that interval. No earlier PDF bills are present in this upload.

Extracted each bill's issue date, total due, recurring plan name and charge period, AutoPay discount, due date, and scheduled payment. Cross-checked each total against its activity-log notification and the following month's posted payment. Visually checked the decisive February 2026 itemization and July/August 2026 plan-change pages. Original PDFs are unchanged.

## Findings affecting the grievance

1. **The $9.60 is explained and excluded from the recurring claim.** The [February 11, 2026 bill, page 2](bills/231875880-0974081451_58.pdf) itemizes two outgoing calls to India on January 16 and January 25: one minute at $3.00 and two minutes at $6.00, totaling $9.00, plus $0.60 in T-Mobile fees and charges. It retains a $70.00 recurring plan amount and a $10.00 AutoPay discount. Its $79.60 total matches the March 2 payment. This identifies the billed basis; it does not independently verify that the calls were made or correctly rated. Unless the customer separately disputes those calls or fees, they are not part of this plan-price grievance.
2. **The plan change is documented in the bills.** [July 11, 2026, page 2](bills/231875880-0974081451_63.pdf) bills ONE Plan Unlimited 55 at $70.00 for July 12–August 11. [August 11, 2026, page 2](bills/231875880-0974081451_64.pdf) bills Experience Signature w/ 55+ Savings at $82.00 for August 12–September 11. Both figures include a $10.00 AutoPay discount. The activity log's August 12 price-guarantee entry coincides with the start of the first recurring period billed under the new plan; the bill comparison, rather than that activity entry alone, establishes the different plan name and price.
3. **T-Mobile asserts prior notice.** Page 1 of the August bill says there is a new plan with more benefits and that the monthly cost increased as notified on June 29, 2026. The actual notice and its delivery record are absent. The customer states that the change was not authorized. Preserve the carrier's notice assertion, request the actual notice and consent/change records, and distinguish notice from consent.
4. **AutoPay was applied throughout the uploaded bill series.** All 18 bills' detailed-charge pages list a $10.00 AutoPay discount. Page 1 also schedules bank AutoPay. The $70 and $82 are net plan prices after that discount, so missing AutoPay does not explain the increase within this documented interval. The earlier understanding of a $70 gross/$60 net price still requires original enrollment and earlier pricing records.
5. **The activity-log periods are not the recurring-plan periods.** Every captured PDF issue date is the 11th; the corresponding “New bill available” event is the 13th. Log descriptions use the preceding usage interval, while page 2 bills the recurring plan in advance for the next interval. The August example is July 12–August 11 usage versus August 12–September 11 recurring charges. These are different fields, not transcription errors. Keep the source log wording and label each separately.

The August cover also refers to an “Experience More” plan in its benefits column, while the detailed charges identify “Experience Signature w/ 55+ Savings.” This review uses the detailed-charge name and does not treat the inconsistent cover wording as proof of a second separate plan change. Request the actual plan identifier if clarification is needed.

## Linked inventory and payment reconciliation

Dates below are YYYY-MM-DD. “Plan” is the recurring monthly charge after the $10.00 AutoPay discount, including applicable bundled taxes and fees. “Total” includes any separately billed usage. Page 1 supplies issue date/total, and page 2 supplies recurring period/name/discount. Payment dates come from the account activity log, not merely scheduled AutoPay dates.

ONE 55 = ONE Plan Unlimited 55. Signature 55+ = Experience Signature w/ 55+ Savings.

| PDF issue date | Available event | Recurring plan period | Plan | Total | Payment posted | Plan name |
| --- | --- | --- | ---: | ---: | --- | --- |
| [2025-06-11](bills/231875880-0974081451_50.pdf) | 2025-06-13 | 2025-06-12–2025-07-11 | $70.00 | $70.00 | 2025-07-03 | ONE 55 |
| [2025-07-11](bills/231875880-0974081451_51.pdf) | 2025-07-13 | 2025-07-12–2025-08-11 | $70.00 | $70.00 | 2025-08-02 | ONE 55 |
| [2025-08-11](bills/231875880-0974081451_52.pdf) | 2025-08-13 | 2025-08-12–2025-09-11 | $70.00 | $70.00 | 2025-09-02 | ONE 55 |
| [2025-09-11](bills/231875880-0974081451_53.pdf) | 2025-09-13 | 2025-09-12–2025-10-11 | $70.00 | $70.00 | 2025-10-02 | ONE 55 |
| [2025-10-11](bills/231875880-0974081451_54.pdf) | 2025-10-13 | 2025-10-12–2025-11-11 | $70.00 | $70.00 | 2025-11-02 | ONE 55 |
| [2025-11-11](bills/231875880-0974081451_55.pdf) | 2025-11-13 | 2025-11-12–2025-12-11 | $70.00 | $70.00 | 2025-12-02 | ONE 55 |
| [2025-12-11](bills/231875880-0974081451_56.pdf) | 2025-12-13 | 2025-12-12–2026-01-11 | $70.00 | $70.00 | 2026-01-02 | ONE 55 |
| [2026-01-11](bills/231875880-0974081451_57.pdf) | 2026-01-13 | 2026-01-12–2026-02-11 | $70.00 | $70.00 | 2026-02-04 | ONE 55 |
| [2026-02-11](bills/231875880-0974081451_58.pdf) | 2026-02-13 | 2026-02-12–2026-03-11 | $70.00 | $79.60 | 2026-03-02 | ONE 55 |
| [2026-03-11](bills/231875880-0974081451_59.pdf) | 2026-03-13 | 2026-03-12–2026-04-11 | $70.00 | $70.00 | 2026-04-02 | ONE 55 |
| [2026-04-11](bills/231875880-0974081451_60.pdf) | 2026-04-13 | 2026-04-12–2026-05-11 | $70.00 | $70.00 | 2026-05-02 | ONE 55 |
| [2026-05-11](bills/231875880-0974081451_61.pdf) | 2026-05-13 | 2026-05-12–2026-06-11 | $70.00 | $70.00 | 2026-06-02 | ONE 55 |
| [2026-06-11](bills/231875880-0974081451_62.pdf) | 2026-06-13 | 2026-06-12–2026-07-11 | $70.00 | $70.00 | 2026-07-02 | ONE 55 |
| [2026-07-11](bills/231875880-0974081451_63.pdf) | 2026-07-13 | 2026-07-12–2026-08-11 | $70.00 | $70.00 | 2026-08-02 | ONE 55 |
| [2026-08-11](bills/231875880-0974081451_64.pdf) | 2026-08-13 | 2026-08-12–2026-09-11 | $82.00 | $82.00 | 2026-09-02 | Signature 55+ |
| [2026-09-11](bills/231875880-0974081451_65.pdf) | 2026-09-13 | 2026-09-12–2026-10-11 | $82.00 | $82.00 | 2026-10-02 | Signature 55+ |
| [2026-10-11](bills/231875880-0974081451_66.pdf) | 2026-10-13 | 2026-10-12–2026-11-11 | $82.00 | $82.00 | 2026-11-02 | Signature 55+ |
| [2026-11-11](bills/231875880-0974081451_67.pdf) | 2026-11-13 | 2026-11-12–2026-12-11 | $82.00 | $82.00 | 2026-12-02 | Signature 55+ |

All 18 bill totals match both their captured notification amounts and their corresponding posted payments. Those payments run July 2025–December 2026. The first PDF also confirms the previous $70 payment on June 2, 2025. Scheduled and posted dates sometimes differ: July 2025 was scheduled for July 2 and posted July 3; February 2026 was scheduled for February 2 and posted February 4. Those are separate recorded dates, not additional payments. The February bill acknowledges the February 4 payment, while the bank excerpt is dated February 2; the supplied bank excerpt still lacks an amount for definitive bank-to-carrier reconciliation.

## Claim and unresolved evidence

The recurring refund request stays **$298**: $210 across December 2024–August 2026 payment months, plus $88 across September–December 2026. The $9.60 is no longer labeled unexplained and is excluded. The $307.60 cash excess over a $60 baseline in those 25 months includes that usage amount and must not be presented as the recurring refund claim.

The PDFs establish $70 net ONE 55 pricing during June 2025–July 2026 bills and $82 net Signature 55+ pricing during August–November 2026 bills. They do not establish the original $60 lifetime contract or independently prove lack of customer authorization. The subsequently verified [2017 public marketing](PUBLIC-SOURCES.md) supports the stated $60 offer and customer-controlled pricing representation; account-specific enrollment evidence is still needed. Outstanding records are:

- Original enrollment confirmation and applicable lifetime-price terms; earlier records explaining the initial move from $60 to $70.
- The June 29, 2026 notice, delivery record, plan-change basis, and any customer authorization/consent records.
- Earlier bills to explain May, June, and November 2024 irregular amounts and cover periods before the first uploaded PDF.

See [DATA-REVIEW.md](DATA-REVIEW.md) for the full screenshot inventory, payment calculations, and earlier reconciliation limits.
