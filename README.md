# Ops Automation Lab — AI tools for iGaming operations

Evidence-first AI tools for iGaming B2B operators, game providers, aggregators and platform teams. Built around finance reconciliation, integration QA, incident recovery and operational evidence. The tools are also useful in other industries.

## iGaming use cases

| Operational problem | Evidence to review | Relevant tool |
| --- | --- | --- |
| A provider settlement is marked as processed | Authorized settlement reference and destination readback | Single Action Receipt Check |
| A provider integration or back-office action reports success | Expected state, actual state and duplicate effects | AI Agent Outcome & Receipt Auditor |
| A service restart is treated as incident closure | Service evidence, delivery confirmation and observation window | AI Operations Evidence & Reliability Toolkit |
| An aggregate provider invoice differs from contracted revenue share | Reviewed monthly contract, aggregate usage and invoice | Revenue Assurance Suite |

These are application examples, not claims of live casino integrations or verified customer results. No gambling functionality, access to player accounts, or payment execution is provided.

## iGaming Intelligence Lab

[Open the free workbench](https://minasyannarek13-rbb.github.io/ops-automation-skills/intelligence/) — a unified browser-based project for historical single-contract settlement review, studio operating contribution, evidence checks and casino math education. Local JSON reports, no account or data upload. The new finance modules use exact integer arithmetic; all figures require independent source review.

[Try the free browser receipt checker](https://minasyannarek13-rbb.github.io/ops-automation-skills/)

[Casino Math Lab](https://minasyannarek13-rbb.github.io/ops-automation-skills/casino-math/) — free educational RTP and blackjack payout arithmetic, not a strategy or betting tool.

[Disclosure Evidence Desk](https://minasyannarek13-rbb.github.io/ops-automation-skills/evidence/) — check scope, provenance and conflicting supplied RTP disclosures. Three official Great Britain regulator references; no independently populated game database or licence certification.

## Single Action Receipt Check

A successful tool call or HTTP 202 is not proof that a business action completed. Supply redacted receipts and a known expected action. The optional local Python checker flags missing evidence, conflicting receipt IDs and duplicate destination records. It never sends messages, changes remote data, or retries an action.

Install in a compatible agent using the Skills CLI:

```sh
npx skills add minasyannarek13-RBB/ops-automation-skills --skill single-action-receipt-check
```

Or clone the repository and run the dependency-free Python 3 helper:

```sh
cd skills/single-action-receipt-check
python3 scripts/check.py < examples/accepted-only.json
```

Expected verdict: UNKNOWN. The fictional receipt only proves acceptance; reconcile the destination before retrying.

Run the included synthetic checks from the repository root:

```sh
python3 -B -m unittest discover -s tests
```

The checker trusts supplied evidence labels, not their real-world provenance. Only one expected action is supported. Independent agent-host and customer validation have not been performed. Do not provide secrets, credentials or unredacted customer records.

## Worked invoice reconciliation example

Consider a fictional monthly vendor invoice, using one currency and pre-tax amounts:

| Contract component | Approved terms | Expected | Invoiced |
| --- | --- | ---: | ---: |
| Monthly subscription | $100 fixed | $100 | $100 |
| Overage | 1,200 units used, 1,000 included; $0.10 per extra unit | $20 | $30 |
| Approved credit | $5 | -$5 | -$5 |
| **Total** | | **$115** | **$125** |

The supported variance is **+$10**. Review the overage against the signed terms and usage evidence before approving or disputing the invoice. Do not count the same line-level and invoice-level variance twice. Missing evidence is a review exception, not proof of fraud or guaranteed recoverable money.

You can perform this review manually or in a spreadsheet. For a reusable, read-only AI-assisted review procedure, see our [Billing Variance Auditor on Agensi](https://www.agensi.io/skills/billing-variance-auditor). It is a paid skill; it does not connect to accounting systems, make payments, or replace contract review. This example is synthetic, not a customer case or a claim of tested marketplace-agent performance.

## Contract vs invoice checklist

For recurring B2B services charged at a linear monthly rate:

1. Collect the signed rate schedule and the invoice-line CSV. Keep the original invoice and contract references.
2. Match each client, service, billing month and currency. Resolve missing or overlapping contract periods.
3. Verify quantities, rate, applicable discounts and minimum charges. Check duplicate and incomplete rows before calculating.
4. Calculate the expected charge and compare it with the invoiced amount. Review exceptions separately by currency.
5. Export or record the discrepancies for human review; don't approve a payment or claim a recovery from an unexplained variance.

**Try a single-line example:** $18 × 12 units = $216 expected. An invoice of $200 differs by −$16 (invoiced minus expected), indicating possible underbilling. No customer data or customer savings are represented.

- [Free Invoice Rate Checker (Gumroad)](https://igamingexecutive.gumroad.com/l/free-invoice-rate-check-starter?utm_source=github&utm_medium=referral&utm_campaign=invoice_checklist) — downloadable offline calculator for one manually entered billing group; optional contribution at checkout.
- [Full BillGap Audit ($49 one-time)](https://igamingexecutive.gumroad.com/l/billgap-audit?utm_source=github&utm_medium=referral&utm_campaign=invoice_checklist) — separate paid offline utility for contract and invoice CSV reconciliation with exportable findings. No PDF import, tiered pricing, FX conversion or payment integration.

These are optional products sold by the creator of this repository. Review the product scope before downloading or buying.

## MSP monthly billing check

Managed IT service providers (MSPs) can review recurring license charges and customer billing without replacing their billing system. For a first manual review, use approved contract rates and independently verified billable quantities for one client, service, currency and month.

Fictional example, USD before tax:

| Review | Expected | Invoiced | Variance (invoiced minus expected) |
| --- | ---: | ---: | ---: |
| Customer invoice: 25 billable seats at $20 | $500 | $440 | -$60 |
| Supplier invoice: 25 approved seats at $12 | $300 | $324 | +$24 |

These are two separate exceptions: possible underbilling of the customer and possible overbilling by the supplier. Check contract dates, usage evidence, credits, and whether any differences are legitimate. Do not count an exception as recovered money or automatically charge a customer. The example assumes linear monthly rates, no proration, taxes, discounts or FX.

Try the existing [free single-group Invoice Rate Checker](https://igamingexecutive.gumroad.com/l/free-invoice-rate-check-starter?utm_source=github&utm_medium=referral&utm_campaign=msp_billing_check), or review the scope of [BillGap Audit](https://igamingexecutive.gumroad.com/l/billgap-audit?utm_source=github&utm_medium=referral&utm_campaign=msp_billing_check) for offline contract and invoice CSV comparison. These are tools sold by the repository creator. They do not automatically collect Microsoft, distributor or PSA data, match live seat counts, or update invoices. Expected quantities must be verified separately; the above example is not an executed product test or a customer result.

## Free 3-Outcome Day Check

[Try the free day capacity check](https://minasyannarek13-rbb.github.io/ops-automation-skills/day-check/). Check whether three priorities fit your working minutes after commitments and a buffer. No account, data upload or paid purchase is required. This is a simple capacity check, not a calendar scheduler. The optional full Personal Command Center is sold separately.

## Your Personal Command Center

[Product guide and edition comparison](https://minasyannarek13-rbb.github.io/ops-automation-skills/personal-command-center/). Learn how to build a personal AI-guided productivity system, see the actual mobile browser layout, compare the separately sold editions, and understand their limitations.

## Related tools by the creator

- [Free receipt check on Agensi](https://www.agensi.io/skills/single-action-receipt-check)
- [AI Agent Outcome & Receipt Auditor](https://www.agensi.io/skills/ai-agent-outcome-receipt-auditor) — paid multi-outcome review.
- [AI Operations Evidence & Reliability Toolkit](https://www.agensi.io/bundles/ai-operations-evidence-reliability-toolkit) — paid four-skill bundle.
- [Billing Variance Auditor](https://www.agensi.io/skills/billing-variance-auditor) — paid contract-rate and invoice variance review.
- [Revenue Assurance Suite](https://www.agensi.io/skills/revenue-assurance-suite) — separate paid offline financial toolkit.

Disclosure: these are our own products. The paid tools are optional and are not included in this repository. The free tool does not require a purchase, an Agensi account, or an external API.

## License

The free repository component may be used and adapted under the MIT license. This license does not cover any separately distributed paid products or third-party materials.
