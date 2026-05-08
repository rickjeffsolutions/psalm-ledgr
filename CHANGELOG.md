# CHANGELOG

All notable changes to PsalmLedgr are documented here. I try to keep this up to date but no promises.

---

## [2.4.1] - 2026-04-22

- Fixed a regression introduced in 2.4.0 where the housing allowance election form was silently dropping the fair market rental value if it exceeded the ordained minister's total compensation — caught this because my own test church kept showing a $0 parsonage valuation (#1337)
- SECA calculation now correctly handles mid-year ordination dates instead of assuming the minister was clergy for the full fiscal year
- Minor fixes

---

## [2.4.0] - 2026-03-05

- Overhauled the QuickBooks sync layer to handle the new QBO API rate limits; batch imports for 1099-NEC guest speaker records should no longer time out on larger congregations (#892)
- Added a benevolence fund flagging heuristic — if the same recipient appears more than three times in a rolling 90-day window with no corresponding need documentation, PsalmLedgr now surfaces a compensation-scheme warning on the compliance dashboard. This was the whole reason I built this thing, honestly.
- Dual-status alien missionary payroll got some long-overdue attention: W-8BEN handling is more robust and treaty exemption fields no longer get wiped on save (#441)
- Performance improvements

---

## [2.3.2] - 2025-11-18

- Form 2106 clergy deduction worksheet now correctly distinguishes between unreimbursed professional expenses and accountable plan reimbursements — the old logic was merging them in a way that could overstate the deduction, which is not a fun audit conversation to have
- Planning Center integration: fixed the edge case where a staff member listed under multiple campuses was getting duplicate payroll records generated (#609)
- Minor fixes

---

## [2.2.0] - 2025-08-03

- Initial release of the auto-1099 engine for guest speakers and pulpit supply ministers — pulls from Planning Center service records, matches against vendor profiles in QuickBooks, and generates 1099-NEC drafts for anyone crossing the $600 threshold. Still requires manual review before filing but cuts the end-of-year scramble down considerably.
- Housing allowance election wizard rewritten from scratch; the old one had some genuinely embarrassing UX around the IRS "lesser of three" rule that I kept meaning to fix (#228)
- Added export to CSV for the parsonage fair-market valuation log because apparently not everyone wants a PDF