# Titan Money — Cleaning Invoices & Payments

**Status:** planned · Suite release 4 · Post-MVP P2 · Cleaning only. No installable release or payment service is claimed.

A standalone WordPress tool for cleaning operators to create manual invoices and track money owed without adopting an accounting platform. The free utility remains local; the commercial workflow is completed job to collected payment in Titan Zero.

Directory-facing title: Titan Money — Cleaning Invoices & Payments. Proposed tags: invoicing, invoice, payment, cleaning business, billing.


## Titan Zero WordPress plugin suite

**Five independent plugins, one business operating system.** See the [canonical suite specification](https://github.com/Masterleeaus/Titan-Zero/blob/main/docs/WORDPRESS_PLUGIN_SUITE.md) and [suite roadmap #1121](https://github.com/Masterleeaus/Titan-Zero/issues/1121).

| Proposed release | Product / repository | Local purpose | Optional hosted workflow |
| --- | --- | --- | --- |
| 1 | [Scheduling & Enquiries Manager](https://github.com/Masterleeaus/Scheduling-Enquiries-Manager) | Booking, enquiries, customers, reminders | Enquiry/booking to payment |
| 2 | [Titan Quotes](https://github.com/Masterleeaus/Titan-Quotes) | Cleaning cost calculator, estimate requests | Estimate to three-tier quote |
| 3 | [Titan Checklists](https://github.com/Masterleeaus/Titan-Checklists) | Cleaning checklists, inspections, evidence | Completion to QA/invoice draft |
| 4 | [Titan Money](https://github.com/Masterleeaus/Titan-Money) | Manual invoices and payment tracking | Completion to collected payment |
| 5 | [Titan Safety](https://github.com/Masterleeaus/Titan-Safety) | Reviewed methods, surfaces and SDS reference | Cited knowledge; method planning subject to approval |

All five work independently and permanently locally; no mandatory sibling or Titan account. Optional hosted workflows use one verified site/company binding, bundled versioned connector, native subscription, AI budget, trial ledger and canonical record writers. Scheduling provides direct paid access to native quotes, invoices and payments without installing siblings. Existing Assistant and Team pricing and approval rules remain unchanged. No local trialware, duplicate ledger, AI/RAG/workforce, or sixth required connector. The first plugin and core MVP remain independent release priorities; Safety remains conditional on owner and qualified content approval. See [trial #1120](https://github.com/Masterleeaus/Titan-Zero/issues/1120), [workflow products #1113](https://github.com/Masterleeaus/Titan-Zero/issues/1113) and [connector #597](https://github.com/Masterleeaus/Scheduling-Enquiries-Manager/issues/597).

## Product specification and delivery map

- M01 foundation: inventory compatible donor code/rights; namespaced local plugin, settings, versioned migrations, permissions and uninstall; independently functional without siblings.
- M02 invoices: editable business/customer details, manual line items, quantities/rates, exact decimal/currency arithmetic, owner-supplied tax configuration, invoice numbering, draft/issued/void states, dates/due dates, versioned corrections/credit adjustments, printable/PDF-friendly invoice and explicitly sent email. Never infer tax registration or compliance.
- M03 payments: owner-configured cash, bank transfer, PayID and external payment instructions; partial/full manual payment entries, references, dates, outstanding balances and reversals with audit. Distinguish reported from independently verified settlement. No card storage, gateway processing, payout automation or screenshot-as-paid.
- M04 cash flow: outstanding/overdue register, aging, local optional deterministic reminder drafts or explicitly configured local email with suppression, CSV exports, filters and history; no general ledger, accounting suite or autonomous debt collection.
- M05 native workflow: opt-in completed-job → invoice draft trial via existing #1120/#722/#684, reuse completion trial identity across Checklists/Money. Paid native job-to-invoice, payment links, verified settlement, reconciliation and follow-up via #1115/#1116/#707; no trial issue/send/pay, no dual writer. Explicit connected cutover with mapping, reconciliation and export; no automatic local fallback on uncertain remote effect.
- M06 release: WP privacy/security, exact arithmetic, permissions, email consent, duplicate/reversal tests, standalone network-denied, coexistence, upgrade/uninstall and reproducible directory ZIP. Independent review and owner authorization before submission.

Native references: [invoice lifecycle](https://github.com/Masterleeaus/Titan-Zero/blob/main/server/modules/business/invoice-lifecycle.mjs), [payment engine](https://github.com/Masterleeaus/Titan-Zero/tree/main/server/engines/payment), [native financial lifecycle #684](https://github.com/Masterleeaus/Titan-Zero/issues/684), [fee-free payments #1115](https://github.com/Masterleeaus/Titan-Zero/issues/1115), [Scheduling #589](https://github.com/Masterleeaus/Scheduling-Enquiries-Manager/issues/589). Preserve one canonical financial authority for connected mode; standalone manual invoices are independent local records, never represented as native settled transactions.

## Five-plugin acquisition contract — 19 December 2026

The suite is Scheduling & Enquiries Manager → Titan Quotes → Titan Checklists → Titan Money → Titan Safety (proposed sequential release order). Each plugin is independently useful and permanently free locally. Scheduling remains the primary release; any customer can upgrade there to the full native Titan Zero plan without installing siblings. No fifth subscription, local trialware, mandatory account, tracking, remote licence or public API dependency.

Use the existing Scheduling [pairing contract](https://github.com/Masterleeaus/Scheduling-Enquiries-Manager/blob/main/docs/CENTRAL-COMPANY-PAIRING.md) and [signed entitlements](https://github.com/Masterleeaus/Scheduling-Enquiries-Manager/blob/main/docs/AI-SERVICES-ENTITLEMENT-AND-DOWNGRADE.md) as the SDK baseline. Proposed shared `titanzero_site_connection` metadata, separate protected credentials, versioned namespaced bundled SDK, migration from verified legacy pairing without forced re-pair, explicit plugin-specific consent and scopes, one canonical company/site identity, one subscription and company-wide trial/budget ledger. No duplicate cron, sync or record writers; uninstall one plugin without disconnecting siblings. Local standalone functions continue after expiry, outage or disconnect; never silently duplicate an uncertain remote write. Native Titan Zero owns connected business records, AI and financial effects. Existing Assistant A$79 BYOK/A$99 managed and Team A$199 BYOK/A$249 managed; both funding modes require an owner-configured monthly company AI budget and per-request domain/field limits; managed additionally requires an approved internal cost ceiling. No fixed included provider-cost allowance is approved. Communications are customer-funded. No new workflow pricing authorized.

Trial design: opt-in genuine hosted service, proposed 10 successful usable drafts per approved workflow after funding and review, atomic reservation, bounded retries, actual provider-cost accounting, no quota reset across sites/plugins for same business, human review/export only; no trial send, issue, booking, payment or autonomy. ROI receipts report actual delivered drafts, separately measured/estimated time savings, potential vs accepted vs collected amounts, no invented ROI. Local feature availability never changes. See [suite #1121](https://github.com/Masterleeaus/Titan-Zero/issues/1121), [trials #1120](https://github.com/Masterleeaus/Titan-Zero/issues/1120), [workflow products #1113](https://github.com/Masterleeaus/Titan-Zero/issues/1113), [billing #707](https://github.com/Masterleeaus/Titan-Zero/issues/707) and [admission #1089](https://github.com/Masterleeaus/Titan-Zero/issues/1089).

Track source provenance, test evidence and PRs per issue. Use the Universal Workspace project coordination process (do not publish private URLs). Verify local network-denied, coexistence, uninstall, signed authorization, tenant isolation, privacy, accessibility and WordPress Plugin Check. Sequential submission only after earlier release, owner approval and actual review; no approval implied.
