## Context recovery — 02/12/2026

APPROVED UX direction: Supplier quản lý đối tác, tài nguyên, Route cung ứng, template, Actual Cost, Finance, Emergency Hold; liên kết cùng Route ở Service Management (Feature 03). Không tự mở quyền Supplier portal hoặc thay đổi financial permissions.

## VNĐ receivable / notification continuation — 17/11/2026
[Feature 38](38-vnd-supplier-receivables.md) adds a separate VNĐ Supplier receivable/offset/correction/reversal slice and durable scoped Claim decision/refund notifications. Legacy USD rules below are not a VNĐ migration. Supplementary imports, Supplier period closing, Control Tower integration and full pilot remain pending.

## VNĐ finance continuation — 17/11/2026
[Feature 37](37-vnd-claims-supplier.md) adds separate exact VNĐ actual/payable/payment journals and blocks linked VNĐ Orders/Tracking in the old USD entry paths below. No old opening balance, invoice, payment or receivable is converted. VNĐ Supplier receivable/offset/reversal and period lock cutover remain implementation backlog.

## Pending cancellation follow-up — 16/11/2026
[Feature 30](30-supplier-cancellation-followup.md): original Supplier cancellation record and scoped queue now accompany ordinary cancellation. ADMIN/FINANCE/BOD manage operational follow-up only; existing Supplier money remains FINANCE/BOD. Follow-up status never implies cancellation confirmation, receipt, cost reversal or account posting. No backfill/inferred financial migration.

## Thay giá Supplier Cost đã hạch toán — 06/11/2026

Chấp nhận chứng từ thay thế chỉ cập nhật Actual Cost và đối soát Order/Lot. Supplier Account giữ nguyên bút toán cũ. Confirm Cost chặn ghi toàn bộ giá thay thế nếu một chứng từ tiền nhiệm đã được hạch toán. Dùng điều chỉnh số dư có chứng từ đối soát cho phần chênh. Phụ phí qua Supplier Cost Adjustment ghi vào Lot trước, không tự phân bổ hoặc ghi sổ Supplier.

## Channel and documentary reconciliation report — 04/11/2026
Supplier Account report/API now exposes `claim_offset_cents` and `claim_bank_received_cents` (net active settlements, reversed records excluded), beside remaining `receivable_cents`. A $30 approved Claim, $20 Offset and $10 actual Bank receipt reports 2000/1000/0 cents. Neither settlement changes cost/revenue/Order GP; only Offset changes Account Balance.

Per Supplier, `account_payable_cents=max(0,-balance_cents)`, `documentary_outstanding_cents` comes from nonvoid invoices less unreversed payment allocations, `documentary_minus_account_payable_cents` is their signed difference and `reconciliation_required` flags a mismatch. These are two views to reconcile, never two liabilities to add. Positive prepaid credit remains visible in signed Balance. This is a read-only documentary discrepancy report, not automatic matching, invoice mutation or a bank ledger; a zero difference alone does not prove document-level reconciliation. Existing posting/settlement engines and UI are retained. Oracle: `verify-supplier-accounting-oracle.cjs`.

# Supplier accounts — Owner continuation 24/10/2026

## Accounting oracle — 02/11/2026
`scripts/verify-supplier-accounting-oracle.cjs` exercises documentary invoice $100, confirmed cost $100, partial actual payment $40, approved receivable $30, payable offset $20, actual Bank refund $10 and late cost $15 using independent expected cents. Balance closes at -$55; Order GP is $150 − $115 = $35 after explicit late review. Invoice outstanding remains $100 because this separate documentary book is not automatically allocated by Account payments/offsets. Never sum the two liabilities or fabricate another bank payment to force them to agree. No automatic invoice/account reconciliation, Supplier Statement or period close was added. [Evidence and limits](AUDIT-REFUND-SUPPLIER-2026-11-02.md).


## Correction / reversal — 25/10/2026
Finance/BOD `claim_correct` requires an approved claim, final_approved_amount, expected_approved_cents (the loaded effective decision), evidence/reference/reason/request_key. It appends an immutable delta with previous/new amounts; original approval is unchanged. Effective approval must stay between net settled and original requested, and differ from current. A zero correction cancels the effective decision only after all settlements have been reversed. A corrected closed decision can reopen with evidence. Stale decisions fail; correction reference is unique per claim, case insensitive.
`settlement_reverse` requires claim_id and settlement_id plus evidence/reference/reason/request_key. Full reversal once per original settlement; no deletion or mutation. OFFSET reversal appends an equal negative Balance entry atomically. REFUND_RECEIVED reversal changes receivable only: it corrects a mistaken receipt record, not an execution of a bank transfer. The original reference stays consumed; corrected execution needs its own evidence/reference. Partial correction is full reversal followed by a new correct settlement.
Projection uses effective approval minus settlements without reversal; status is recalculated in the same transaction. UI retains approval, correction, settlement and reversal history with IDs/evidence/actors/times. No GP or Client money movement.
Verified synthetic retry, stale input, under/over limits, immutable originals, zero/reopen, injected audit/posting rollback: Supplier Account 138 assertions; typecheck/lint PASS. Rejected/unapproved claim reopening and migration of operational receipts remain REVIEW.

## Source coordination — 25/10/2026
Finance/BOD may use `link_recovery` with claim_id, recovery_id, evidence, reference, reason and request_key, before approval. It requires the same Supplier, exact Order scope, equal requested/expected amounts, one unambiguous overlapping Recovery, no prior Account approval/posting and no old receipt. Link history is immutable. It transfers financial ownership of the follow-up to Account Claim; it does not create approval, receivable, receipt or Balance entry.
Any overlapping unlinked operational Recovery blocks Account status/approval/settlement; linked or overlapping Account Claims block operational status/receipts and new duplicate Recoveries. Account settlement and operational receipt reject reuse of a Supplier/reference across the two stores. Old Recovery evidence and receipts remain unchanged. Existing historical receipts, mismatched scope/amount and multiple overlapping Recoveries remain REVIEW; no inferred migration or duplicate receivable.
Account Claims UI displays Recovery IDs, Case IDs, legacy receipt totals and linked Claim IDs, plus the link form. API report exposes recovery_conflicts and recovery_link. Operational status is historical after linkage; Account status is authoritative.
Verified with isolated synthetic Supplier Account and Operations suites, typecheck and lint. Full release UAT remains open.

**Status: Partial MVP locally verified. No production migration or carrier activity.**

## Approved decision
The latest Owner request supersedes older restrictions against Supplier prepayment/credit notes. Supplier is the primary navigation entity: overview → Supplier detail → Orders/Tracking, reconciliation, signed Balance, Add-ons and internal Claims. Client Balance follows overview → Client detail with scoped financial tools.

## Implemented scope
- Finance/BOD open Supplier as their initial workspace. Cost import opens from Supplier detail; the detail reuses the reconciliation workspace with Supplier scope. The generic Cost/Reconciliation task items are removed from the primary menu. Existing invoice/payment history is scoped to the selected Supplier.
- Signed USD integer-cent account: positive means DMD prepaid credit; negative means DMD owes. Explicit opening, payment, adjustment, confirmed Actual Cost and explicit Claim Offset entries are immutable.
- Existing invoices remain documentary payables, not an additional cost posting. Existing invoice/payment records are preserved and **not** automatically imported into the new account. Operators must reconcile an explicit opening, including which historical movements it covers. New Balance payments and legacy Payables payments reject the same Supplier/reference in either entry path.
- An explicit Finance/BOD `confirm_cost` references a matched `supplier_costs` row. Reconciliation is recalculated within the write transaction; only PASS with actual cost may post. Estimated, unmatched or Review cost never posts. The same cost source is globally unique across actors/request keys. Lot adjustments need explicit Supplier allocation and are blocked from this shortcut.
- Add-on direction BUY: decrease Supplier Balance, record purchase cost. SELL: increase Supplier Balance, record revenue and entered net cost. Service catalogue required; manual amounts; optional Order must belong to Supplier. Order linkage is informational and creates no Client charge or second Order cost. Add-on data belongs to the new Supplier commercial report; existing Order/BOD GP is not modified.
- Adjustment is a signed Balance movement with no commercial revenue/cost. Opening and actual payments likewise do not become revenue.
- Active Tracking can be marked refund requested with reason/evidence, then 1–200 requests for the same Supplier can be grouped into one claim. Tracking cannot be claimed twice. Claims store requested amount, evidence, actor and immutable status events: OPEN → SUBMITTED/APPROVED/REJECTED; SUBMITTED → APPROVED/REJECTED.
- Final approval records an immutable `supplier_claim_approvals` row once per claim: explicit `final_approved_amount` USD (0 ≤ approved ≤ requested), reason, reference and evidence. It creates Supplier Refund Receivable, **never Balance, revenue or GP**. Zero approval closes immediately. Legacy unposted APPROVED claims require an explicit final decision; already posted `CLAIM:<id>` history is flagged REVIEW and blocked from re-approval/settlement, never silently migrated.
- `claim_settle` records positive partial `amount` with `settlement=REFUND_RECEIVED` or `OFFSET`, reason/reference/evidence. Actual receipt reduces receivable only; Offset reduces receivable and increases signed Supplier Balance in the same transaction. Neither changes Order/Client money or GP. Supplier/reference is globally unique across claims, kinds and actors (trimmed, case insensitive). A single evidence transaction must use one reference; do not invent distinct references for the same source.
- Outstanding = Final Approved − Refund Received − Offset; settlement cannot exceed outstanding. Partial settlement appends PARTIALLY_SETTLED, final settlement appends CLOSED. Normal status/settlement commands cannot manually close with outstanding or reopen/post after close. Explicit correction/reversal commands may reopen with evidence as specified above. Example requested $300, approved $200, offset $100, received $50 → outstanding $50. Final approved is a finalized decision, not a series of incremental approvals.
- Overview shows receivable separately from signed Balance; claim cards show requested/final/received/offset/outstanding, decision evidence, settlement evidence, actors/timestamps and status history. Old `claim_credit` writes are retired; previously persisted exact request-key receipts replay without reposting.
- Due date is optional, validated and used only for a simple overdue warning when net Balance is negative. It never blocks purchasing. The warning is a prompt to reconcile due dates, not invoice-level FIFO aging.
- Client hub reuses the existing account overview and detail. Debt, Payment, Refund and Statement tools open after selecting a Client; Payment queries and Refund display are scoped to that Client. Existing server authorization remains authoritative.

## Atomicity / RBAC / data
`src/lib/supplier-account.ts`, `src/app/api/supplier-accounts/route.ts`, `src/app/supplier-account-workspace.tsx`.
Finance/BOD only; Admin, Sales, Client, Warehouse and anonymous callers cannot read or mutate Supplier financial accounts. Actor comes from the authenticated session.
`moneyCommand` wraps business validation, append-only history, postings and actor-scoped receipts in one immediate transaction. A receipt cannot bypass authorization. Global unique source constraints protect against a second request/actor. Failed commands leave no success receipt. Supplier rename is blocked once account/request/claim history exists.
Additive CREATE TABLE migrations preserve old data. No destructive migration, automatic opening calculation, `fc_*` activation, real DB access or carrier integration is part of this work.

## Reconciliation continuation — 25/10/2026
Old/new Emergency Suppliers remain visible in scoped reconciliation, including route-only switches. Multi-Supplier/Lot and late adjustment exceptions require documented Admin Review; cost-source snapshots invalidate old approvals even when totals match. [Rules and explicit account-allocation limit](09-supplier-reconciliation.md#emergency--late-source-audit--25102026).

## Pending / limits
- Invoice-to-cost matching and opening reconciliation wizard; no automatic historical cutover. Do not add invoice outstanding to signed Balance.
- Supplier-specific add-on catalogue/rate mapping, third-party Supplier-to-Supplier counterparty allocation and full company net-profit/bank integration. BOD now shows current Supplier exposure and period Add-ons separately from approved Order GP. Current explicit BUY/SELL represents DMD's side with each selected Supplier.
- Component/replacement-cost/late-adjustment allocation across Suppliers, including historical Emergency reroutes. Confirmed postings are immutable snapshots; later source corrections require explicit signed account adjustment with evidence, not automatic retroactive rewriting.
- Final decision correction and settlement reversal now use append-only compensations (25/10 below). Correction of a rejected/unapproved claim, Recovery history migration and an evidence upload store remain pending. Evidence/reference is text. Legacy posted Claims require reviewed manual reconciliation; no inferred receivable/opening. Operational Recovery and Account Claim now support an explicit immutable source link; see the 25/10 continuation below. Historical posted receipts still require manual reviewed migration. Company bank reconciliation/report consolidation remains pending.
- Formal payment-term defaults and invoice allocation aging. Simple per-entry due-date warnings only.
- Supplier lists show at most the latest 1,000 Tracking and Cost records; older records remain preserved. Full server pagination/search is pending. Account/claim history currently loads all rows.
- Orders/Tracking identification follows current Order Supplier. Replaced/cancelled Tracking cannot be newly marked via the refund action; historical Supplier mapping needs explicit allocation before extending that workflow.
- Complete operational-role/device UAT and production rollout remain pending.

## Verification
Regression: `scripts/verify-supplier-account.cjs` (synthetic temp DB), included in `scripts/verify-all.cjs`; legacy `verify-supplier-payables.cjs`.
[Previous MVP checks, evidence and limits](VERIFICATION-SUPPLIER-ACCOUNTS-2026-10-24.md): 35 domain suites, Supplier Account 70 assertions, typecheck/lint/build and desktop/mobile browser checks PASS.

Current continuation: [25/10 verification, data-safety incident and remaining exceptions](VERIFICATION-SUPPLIER-CONTINUATION-2026-10-25.md). Prior [Supplier Refund Receivable verification](VERIFICATION-SUPPLIER-RECEIVABLES-2026-10-24.md).

## Supplier Add-on VNĐ thủ công

Admin, Finance và BOD có thể tạo khoản BUY hoặc SELL với tên Supplier nhập tự do, nội dung, số VNĐ và tham chiếu chứng từ. BUY ghi nghĩa vụ trả. SELL ngoài Client Balance ghi nghĩa vụ thu. Mỗi khoản thu hoặc trả thực tế có số tiền, ngày thực hiện và tham chiếu riêng, được ghi từng phần đến đủ nghĩa vụ. Màn hình tổng hợp theo tháng giao dịch tiền và Supplier. Sales và Client không truy cập sổ Supplier.

SELL gắn tài khoản Client VNĐ ghi toàn bộ phí một lần vào Client Balance bằng bút toán ADDON_REVENUE. Khoản phí là nghĩa vụ đã phát sinh và có thể vượt hạn mức. Các lần Client trả qua luồng nạp tiền hiện tại theo quyết định Owner ngày 20/11/2026. Sổ Supplier Add-on không nhận settlement riêng cho khoản này. Giao dịch Client ghi nhận trên sổ Client. Bảng dòng tiền Add-on thể hiện riêng các khoản thực thu hoặc trả được nhập vào Add-on.

Các bút toán mới lưu cùng giao dịch với chứng từ và khóa gửi lại. Cùng Supplier, hướng và tham chiếu chứng từ chỉ tạo một nghĩa vụ. Cùng Supplier và tham chiếu thanh toán chỉ ghi một lần. Lịch sử chỉ ghi thêm. Add-on BUY/SELL ngoài Client Balance được tổng hợp tại sổ Add-on. Luồng này không phát sinh bút toán trong Supplier Actual/payable hoặc bảng Client Add-on cũ.

API nội bộ ở `/api/service-v1/supplier-addons`, với màn hình trong công cụ VNĐ và kiểm thử ở [verify-vnd-supplier-addons.cjs](../../scripts/verify-vnd-supplier-addons.cjs).
