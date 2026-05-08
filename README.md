# PsalmLedgr
> The IRS does not care that God told you the love offering was non-taxable.

PsalmLedgr is the only financial compliance platform built specifically for the tax complexity of ordained ministry. It handles housing allowance elections, SECA calculations, parsonage valuations, and dual-status missionary payroll without requiring your bookkeeper to hold a seminary degree. I built this after sitting across from an IRS auditor with a shoebox of love offering envelopes and a prayer. Never again.

## Features
- Housing allowance election tracking with automatic fair-market-value comparisons and IRS threshold enforcement
- Flags over 47 distinct compensation-as-benevolence misclassification patterns that trigger audit risk
- Native two-way sync with QuickBooks Online and Planning Center Giving for real-time ledger reconciliation
- Auto-generates 1099-NEC forms for guest speakers, pulpit supplies, and honorarium recipients. Bulk-ready.
- SECA self-employment tax worksheet built directly into the minister payroll pipeline — no manual override required

## Supported Integrations
QuickBooks Online, Planning Center, Gusto, Stripe, ACS Technologies, Shelby Systems, FellowshipOne, ChurchTrac, MinistryPlatform, TaxJar, Plaid, DocuSign

## Architecture
PsalmLedgr runs on a Node.js microservices backend with each compliance domain — housing, payroll, benevolence, 1099 generation — isolated into its own service behind an internal API gateway. Tax rule logic is stored and versioned in MongoDB, which gives me the flexibility to update IRS thresholds mid-year without a schema migration. Sessions and authentication tokens are persisted in Redis for long-term user state management across the compliance workflow. The frontend is a lean React SPA that talks exclusively to the gateway — nothing reaches a compliance service directly.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.