# DMD Report — Project Context
Updated 2026-12-02 (Vietnam time). Recovery documentation only; baseline code HEAD df40dc0bb6cf716b14348ece734fde33167c4e96. Owner confirmations 01–02/12 from current continuation and pasted UX Blueprint; earlier conversation excerpts and repository evidence are partial, not a complete transcript audit.

## Start here
Canonical repo /Users/quan/Developer/report, origin lionet-technology/dmd-order-platform. Read AGENTS.md, [Feature Index](docs/Feature/README.md), relevant Feature Docs and current Git status. Approved decisions are independent of implemented behavior and verified tests. Historical sections are not current requirements where superseded. Do not infer approval from code or invent missing rules. Preserve existing dirty files and artifacts. No code/commit/push/deploy without applicable Owner approval.

## Product and design
DMD Express operational/commercial platform: service catalog, orders, warehouse, tracking, supplier reconciliation, client finance, reporting. Simple common case first (one carton), flexible exceptions; bulk-first actionable UI, avoid redundant data entry, scoped visibility, auditable money and state. One Order one delivery address; service-specific carton/lot restrictions. No mandatory reweigh GĐ1; no manual representative tracking confirmation. Shared Route configuration across Service/Supplier views; internal supplier/account hidden from Client. See Features 02–05, 07, 19, 23.
Roadmap: [ROADMAP](docs/Feature/ROADMAP.md). GĐ1 Express; GĐ2 Cargo (seven transport components); system consolidation with existing Label platform last, outside current design scope.

## Current authoritative rule map
- [Service architecture](docs/Feature/23-service-architecture-v1.md), [approved decisions](docs/Feature/SERVICE-V1-APPROVED-DECISIONS.md), [source index](docs/Feature/SERVICE-V1-SOURCE-INDEX.md): VNĐ GĐ1, retain fractions; FX only ePacket price issuance; foreign supplier quotes converted before input, foreign payments VNĐ with USD/rate Note. No legacy USD relabel/migration assumption. Net→Base→Retail→Selling and immutable purchased snapshots; ePacket Standard/Eco inclusive mid/last mile. UPS formula and account rules in Feature 26.
- [Purchase](docs/Feature/04-purchase-engine.md), [Order edit](docs/Feature/28-order-edit-v1.md): consent, atomic reserve/FIFO/Awaiting Funds, one charge when tracking+label complete, correction via delta, policy cancellation. [Credit Term](docs/Feature/44-vnd-credit-term-weekly-statement.md): VNĐ overdue warning, Admin lock separate, Debt deadline separate.
- [Supplier reconciliation V2](docs/Feature/40-vnd-post-shipping-import-reconciliation.md), [Emergency](docs/Feature/18-emergency-route-hold.md), [Supplier void](docs/Feature/30-supplier-cancellation-followup.md): documentary actual/review, fulfillment attempts, independent carrier void and settlement.
- [Claim/GP-Net](docs/Feature/42-vnd-claim-refund-next.md): revenue after refunds less actual cost after approved recovery; bank/offset settles receivable, not duplicate GP. [Commission](docs/Feature/45-vnd-monthly-commission-closing.md): GP-Base, monthly immutable snapshots; late changes current period with original reference.

## Latest UX Blueprint (approved directions, not verified implementation)
- [RBAC](docs/Feature/01-auth-rbac.md): Super Admin full management across roles; current root ADMIN not equivalent, audit remains.
- [Client Finance](docs/Feature/08-finance-balance.md): independent payment/weekly-cost scroll lists, Excel by frozen period, late links visible without changing historical totals.
- [Manual Discount](docs/Feature/25-service-v1-pricing.md): dropdown default new selling price; extra percentage alternative; below/equal Base explanation and private audit.
- [Financial Health](docs/Feature/16-bod-finance-report.md): KPI1 GP-Net before fixed cost ≥120% fixed cost, monthly list and close; KPI2 highest-margin 20% Orders of new clients after two months compared to company margin for evaluation month. Fixed Cost distinct from [Internal Expenses](docs/Feature/22-internal-expenses.md). KPI2 cohort start and aggregation unresolved. Do not use rejected revenue-share-of-qualifying-clients definition.
- [Orders](docs/Feature/02-orders-drafts.md): Client bulk-first; detailed journey is NEXT. [Tracking](docs/Feature/05-tracking-label.md): recovered historical UX feedback, verification pending.

## Implementation baseline and acceptance
Technical evidence 26/11: [Owner UAT](docs/Feature/OWNER-UAT-QUICK-START.md), [pilot checklist](docs/Feature/UAT-GD1-PILOT-2026-11-26.md), [acceptance](docs/Feature/46-gd1-acceptance-checklist.md). TEST build 1f5bfec, 570 orders/500 supplier rows, five roles, synthetic evidence; no real-document pilot/production acceptance. Local TEST endpoint unavailable in previous recovery check; no restart. Remote tracking ref matched HEAD in previous check; live remote/deployed SHA not verified. Existing AGENTS.md local change and untracked Codex/test artifacts preserved. No fresh test run in documentation recovery.
OPEN gates: [Feature 47](docs/Feature/47-gd1-p0-decision-memo.md) credit note identity, real void evidence/cutoffs, tax mapping, historical claim allocation, detailed permissions, real-device/real-document pilot, deployment health and legacy migration. Cargo allocation deferred.

## Resume point
Current milestone UX Blueprint V1, not final Owner UAT. First finish KPI2 definitions (first Order vs Testing→active, margin aggregation and edge cases); then Client Bulk Purchase Journey, remaining IA/workflows, Owner review, implementation and UAT. Do not broaden scope or automatically restart development.
Recovery limitation: full old transcript unavailable in current context; 47 numbered docs inventoried, targeted documents/code/Git checked, not exhaustive line-by-line audit of every feature or UI. Unverified history stays unverified. If further evidence appears reconcile without silently overwriting decisions.
