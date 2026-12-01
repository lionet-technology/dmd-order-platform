## Context recovery — 02/12/2026

APPROVED Client Finance UX: Balance/Credit/Debt; hai bảng Thanh toán và Chi phí song song, cuộn riêng; chi phí liên tục nhóm tuần mới nhất trước, Excel từng tuần ngay header, không cần chọn tuần trước, không thêm chỉ tiêu phải thanh toán tuần. Desktop 40/60 là gợi ý bố cục, mobile xếp dọc. Snapshot đã khóa không đổi; liên kết refund muộn xem Feature 44. Chưa nghiệm thu UI target.

## VND continuation — 17/11/2026
New-account VND now has exact Add-on revenue/cost revisions, manual Debt transfer and prospective interest, Payment interest→principal→Balance settlement, immutable consecutive Statements with journal cursors and late posting carry-forward. Financial posting can exceed credit with no automatic Debt. Claim Refund Balance is explicitly unavailable until its separate VND cutover.

[Current implementation, acceptance and remaining boundaries](35-service-v1-completion.md). This delta supersedes earlier delivery-status statements below only within the named new-account VND scope; broader V1 completion is not claimed.

## Operational VNĐ increment — 16/11/2026
[Feature 33](33-vnd-manual-purchase.md) now delivers a **bounded Chuyên tuyến Manual Quote slice** for explicitly activated, empty Client accounts: Purchase Request → price consent/scoped override → atomic Reserve/Awaiting Funds/FIFO → complete Tracking+Label charge → exact VNĐ ledger → Order correction/fees/tax → route-policy cancellation and Supplier follow-up. Existing USD data is never converted or relabelled. This does **not** complete automatic-service Purchase, Statements/Debt/reporting cutover, shipping Edit, Cancel & Duplicate or Client Add-on.
This section supersedes older blanket “no operational VNĐ/consent/FIFO/correction delivery” statements only within that scope. All wider gaps remain.

## Current reserve implementation — 16/11/2026
[Atomic reserve and retry](04-purchase-engine.md) now serializes direct low-level writes, accounts for the existing reserve only once and restores the original on failed replacement. No change to Balance, credit limits, Debt, Claim refunds, Statement or currency semantics.

## Exact fractional VNĐ foundation — 16/11/2026

[Feature 32](32-vnd-money-foundation.md) provides exact decimal arithmetic and cancellation refund arithmetic, with no cents rounding. Operational credit/ledger/payment/Statement integration remains missing; this does not change the currency or storage of the existing application.

## Current requirements — handoff 16/11/2026
[Canonical full handoff](DMD_Service_Architecture_V1_Implementation_Handoff_2026-11-16.md) and [audited HEAD gaps](31-service-v1-build-gap.md) supersede contrary dated requirements below. Earlier dated sections are historical where inconsistent, not concurrent current rules.
- APPROVED: cancellation policy per Service/Sub-Service/Supplier route; no global 90/100. Admin may support 100%, never bypass shipment denial. Claim refund is separate. Combined Duplicate uses policy with optional Admin support, not unconditional 100%.
- APPROVED: Edit Order shipping/service only before any Tracking OR Label; separate manual Edit Selling Price offer and Add Tracking/Label. Selling correction after charge appends delta/history without reopening Purchase.
- APPROVED: Add-on revenue correction replaces old absolute revenue lock. Financial posting/adjustment may exceed Credit Limit without creating Debt; Purchase still gates funds.
- APPROVED: VND fractional values retained; UPS divisor 5000, bands (min,max], priority SDS→VTT→JD. Global FX/UPS variables update new Net/Base/Retail without promoting pending account versions.
- IMPLEMENTED / STAGED / MISSING: use the linked HEAD gap, not old baseline tables. Operational USD is not VND simply by changing labels. Use the current source index and Feature 35/39 for resolved source, FX/fee, Service-change and inclusive ePacket Net decisions. Supplier-specific cancellation/void values and carrier evidence still require configuration; do not invent defaults.

## Shared funds invariant — 04/11/2026
Explicit Refund Balance recovery now respects active Purchase reserves as well as signed net Balance, excluding Credit Limit as funding. Debt Payment remains interest→principal→Balance and retries never allocate twice. [Recovery contract](14-refund-management.md#reserved-funds-protection--04112026); independent three-writer oracle: `scripts/verify-shared-funds-race.cjs`.

## Owner continuation — 27/10/2026 · Refund / Internal Expenses

[Refund](14-refund-management.md) giữ pool Client có dấu, chặn toàn bộ khoản Bank/Balance vượt nghĩa vụ còn được duyệt; Balance Adjustment vẫn riêng. Giảm quyết định sau khi chi có thể tạo số âm; không sửa Statement đã finalize. [Chi tiêu nội bộ VND](22-internal-expenses.md) không ghi Client Balance/Statement.

## Owner continuation — 25/10/2026
Current Sales snapshots, BOD monthly trends and Statement batch close: [approved behavior and integration](20-sales-monthly-close.md). This delta supersedes conflicting historical notes below. No background scheduler is configured.

## Supplier account continuation — 24/10/2026
[Current Supplier/Client MVP](19-supplier-accounts.md) documents the latest Owner decision, explicit confirmation of Actual Cost, non-posting Estimated/approved Supplier Claims and account-centered Client UX. Earlier Supplier deferrals are superseded only within that documented scope. Existing Order GP and Client money rules are preserved.

# Balance, Credit & Statement

## Visible name — 24/10/2026
The Finance navigation, Statement workspace heading and BOD period comparison now display **Statement**. Internal module/API names and immutable Statement logic are unchanged. This is a wording-only change.

## Owner correction — 23/10/2026
Statement Credit Term applies only to negative net Balance. Debt is excluded after transfer and ages only by its own deadline; the current overdue-Debt purchase block remains. Partial Payment priority is unchanged: interest → principal → Balance. No fake Payment, duplicate receivable or second purchasing-power release. Opening age evidence is optional; amount/date/actor remain exact and auditable. See [verification](VERIFICATION-BALANCE-DEBT-SPLIT-2026-10-23.md). This rule supersedes combined Balance+Debt aging in earlier notes.

## Refund recovery — 28/10/2026
Signed Claim revisions never silently debit Balance. Admin explicitly recovers through Balance; Finance can separately record an actual Bank recovery without a wallet posting. Statement V2 captures signed Refund and separate gross Bank outflow/recovery/net; existing issued snapshots stay immutable. [Current rule](14-refund-management.md).

## Owner continuation — 22/10/2026 (current delta)

See [implementation, debt-age assumptions, test evidence and explicit remaining gates](OWNER-EXECUTION-2026-10-22.md). Five horizontal financial task tabs; read-only financial GETs; deterministic frozen-period debt aging; Tracking/Label before manual price; price/finalization gate; auditable partial-label override; server Ledger pagination. This delta supersedes contrary historical behavior below. No deployment or full production acceptance.


## Balance Ledger task flow — 20/10/2026 (current)

Balance Ledger now starts with its title and permitted entry actions, followed by a selected Client's signed Balance, available purchasing headroom (including Credit), Credit Limit, Reserved, outstanding Debt principal/interest and signed Refund Balance. Admin/Sales choose only accessible Clients; their portfolio collapses after selection. Client sees self. Unknown/legacy Refund Balance is explicitly unavailable, never displayed as zero. A refresh action retries the snapshot.

The selected Client has one searchable Ledger with type/status filters, 25-row pages, signed movements, references, allocation amounts and explicit reversed-Payment status. Debt and permitted account controls are adjacent actions. Payment reconciliation, Refund operations, financial command history and immutable Statement reporting are collapsed task sections. Finance retains its separate reconciliation/adjustment workspace; it receives no operational Ledger write permission. Removed the duplicated global Ledger table and its redundant background request. Refresh after entry/import updates the selected account.

Financial action receipts now project signed `before_summary.purchasing_balance_cents` from `net_balance_cents`, matching GET and the resulting account view. Previously a negative opening Balance appeared as zero in before/after notices. Ledger calculations and posting rules are unchanged. Account changes invalidate pending reads; deselection clears loading; account selection is disabled during financial writes.

Verification and limits: [Ledger UX and concurrency evidence](VERIFICATION-LEDGER-UX-2026-10-20.md). Full Owner workflow acceptance and production pilot remain open.


## P1 continuation — 20/10/2026 (latest)

Bulk Tracking retry now preserves an omitted sub-service instead of clearing the locked route. New 19-assertion recovery regression covers second-group transaction rollback, exact retry and explicit failed-Draft reselection; no automatic Balance Adjustment. Statement synchronization reuses its prepared lookup. Final test/lint/typecheck/build pass; 27 domain suites. New HTTP runner verifies 10k-entry concurrency (600 requests, zero errors), signed financial writes, 12 concurrent finalizations and application restart from a verified backup restored into a new synthetic DB. Five-role desktop/mobile browser smoke is recorded separately from full workflow acceptance. Priced UPS/Yun multi-carton reserve-to-Statement integration, full workflow UAT, deployment-target rehearsal and real pilot remain open. See [verification and limits](VERIFICATION-P1-CONTINUATION-2026-10-20.md) and [pilot checklist](PILOT-CHECKLIST-2026-10-20.md).

## Audit remediation — 20/10/2026

Statement movement drilldown now uses labelled stacked rows at widths ≤640px, retaining signed Balance/Debt/Refund deltas, posting/reporting dates, source, Payment principal/interest and detail. Desktop retains the comparison table. Empty periods explicitly say there are no movements. Browser mobile verified on rebuilt candidate for Admin and Finance; complete role/device acceptance remains open. HTTP harnesses now use a multi-carton UPS fixture and the explicit Issues queue; Finance checks the approved Claim→Refund obligation rule and rejects retired Statement allocation, replacing obsolete auto-wallet expectations.

Operational `available_to_buy_cents` now reports `max(0, net Balance + Credit Limit - Reserve)` as approved. Signed Balance remains unchanged; insufficient signed headroom, Hold and overdue Debt still block independently. Debt repayment does not release room twice. Statement V2 is already operational (immutable snapshots, late postings, Claim dispute and BOD parity); older pending delivery notes below are historical. Current validation and outstanding acceptance: [audit remediation evidence](VERIFICATION-AUDIT-REMEDIATION-2026-10-20.md). No unverified database reset or activation of `fc_*`.


## Consecutive period UI continuation — 20/10/2026

The Statement history API returns `next_period_start` from the checkpoint or last issued end in the same serialized read as history. Selecting a Client automatically loads history and selects that unissued period; a next-period button restores its dates. A future period is labelled as unavailable for Finalize. Captured Credit Limit/Reserve appear separately as references, never added to balances. Client-switch/unmount invalidates pending Statement and Claim responses. Existing role, immutable snapshot, late-posting and Debt-first rules remain unchanged. See [current as-is audit and rerun evidence](STATUS-AS-IS-2026-10-20.md). Legacy migration and complete production acceptance remain open. Older progress sections below are historical.


## Statement V2 operational integration — 20/10/2026 (current implementation)

This section supersedes earlier delivery-status notes below; approved business rules are unchanged. Statement V2 is connected to the active operational Ledger, Debt/allocations, daily interest and Refund events, with API and UI. `fc_*` remains inactive. See [implementation, evidence and remaining gates](VERIFICATION-STATEMENT-V2-2026-10-20.md).

`GET /api/statements-v2` lists immutable issued snapshots, or previews `client_id/start/end`; `?clients=1` scopes the Client selector. `POST` Finalizes for ADMIN/FINANCE only. Sales sees assigned Clients, Client sees self, BOD reads, Warehouse is denied. UI uses Draft/Finalized plus a derived Disputed flag; the legacy Paid/Unpaid Statement table is removed from the operational financial screen (historical backend rows remain).

Periods must form a non-overlapping consecutive chain from the recorded checkpoint; future periods cannot Finalize. First-period opening is the captured operational Balance/Debt/Refund exposure, not inferred zero. Credit Limit/Reserve are references captured at finalization time, not reconstructed historical movements. Finalization is serialized with writers and uniquely keyed by Client/start; identical retries return the original snapshot, a changed end is rejected. Financial snapshots and projection events have immutable DB triggers. Reading finance can still materialize prospective Debt interest through the existing application accrual routine.

Payment receipt now settles Debt in its own atomic transaction before returning. Allocation uses posting order, freezes every remaining wallet surplus and preserves original issued allocation details after Finance corrections. Manual `allocate`/`apply_credit` is retired entirely, including principal-first bypass. Tests cover the regression where a restored Debt incorrectly consumed an older Payment surplus.

Existing `source_statement_id NOT NULL`, legacy Claim decisions, multiple Debt accounts and historical Statement allocations are not silently repaired. See the verification note for exact guards and remaining migration gates.


## Cutover từng phần 20/10/2026 — đã triển khai trong app, chưa release production
- Admin **chuyển Balance âm sang một Debt Account/Client trực tiếp tại tab Điều khiển Client**, nhập tổng tiền, deadline, lãi suất tùy chọn và lý do; **không chọn Statement hoặc Order**. Chuyển đổi chỉ tăng Balance ròng khả dụng và Debt tương ứng trong nghiệp vụ, không ghi Payment hay charge giả. Không tự động tạo Debt.
- Với DB mới, `credit_debts.source_statement_id` nullable. Nếu Debt đã tồn tại, Admin tăng trên cùng account kể cả khi đã tất toán; chỉ cho tối đa số Balance ròng âm, không vượt qua phần Reserve. Lãi/deadline và audit giữ nguyên quy tắc Owner; bảng `credit_balance_debt_transfers` bất biến ghi before/after; `money_command_receipts` chống retry trùng.
- Nếu trước đó Payment còn dư vào Balance, dư này được khóa khỏi phân bổ Debt hồi tố trong `credit_settlement_wallet_freezes` trước khi chuyển, để chuyển đúng số tiền một lần. Payment mới tiếp tục tự trả Debt (lãi rồi gốc), dư còn lại vào Balance. **Không tự động/manual phân bổ Payment vào Statement mới**; form Admin hiện chỉ cho chọn Debt. Statement quá hạn không còn tự khóa mua; Debt quá hạn mới khóa.
- `purchasing_balance_cents` dùng phần dương Balance ròng. `receivable_cents` tổng nghĩa vụ đang mở (`max(0,-Balance ròng)` cộng Debt chưa trả), **không cộng các dòng Statement lần nữa**. Các dòng/tình trạng PAID/UNPAID của bảng Statement cũ chỉ phục vụ tương thích, chưa phải snapshot tài chính cuối kỳ chuẩn mới.
- **Giới hạn:** UI Statement kỳ vẫn sử dụng materialization legacy, chưa có snapshot Finalized bất biến đủ Balance/Debt/Refund Balance đầu/cuối kỳ và chưa đồng bộ BOD tổng hợp; isolated `fc_*` chưa được kích hoạt. DB cũ có cột Debt `source_statement_id NOT NULL` cần migration hoặc reset demo được xác minh trước khi tạo Debt độc lập mới. **Không tự migrate bất kỳ DB chưa xác minh**. Kiểm chứng chi tiết xem `VERIFICATION-DEBT-STATEMENT-CUTOVER-2026-10-20.md`.

## Payment Adjustment application continuation — 20/10/2026

Finance can now append linked actual-receipt adjustments through the Payment Reconciliation UI/API. Original Payment and adjustment ledger/history are immutable; reductions consume the Payment's Balance portion, then reverse principal and interest; increases settle current Debt interest/principal before surplus. Client/Sales notifications, optimistic versions and atomic actor-scoped receipts are implemented. Existing Payment allocations into Statements are **blocked pending reviewed migration**; the global legacy FIFO and Statement-dependent Debt conversion remain. This is a verified partial delivery, not completion of the Owner financial cutover. See [Payment feature](15-payment-reconciliation.md) and [current evidence](VERIFICATION-PAYMENT-ADJUSTMENTS-2026-10-20.md).


## Payment reconciliation continuation — 20/10/2026

Finance bulk confirmation/discrepancy is connected to real Payment ledger rows through a dedicated API and UI. It appends immutable reconciliation history, atomic Client/Sales notifications and optimistic version checks without moving money or allocations. Payment Adjustment and the approved Payment/Debt/Statement cutover remain incomplete. See [Payment reconciliation](15-payment-reconciliation.md) and [verification/migration/UAT](VERIFICATION-PAYMENTS-2026-10-20.md).


## Owner financial update — 20/10/2026

Claims/Refund application adapter is implemented: decisions change signed Refund Balance, Finance actual Balance payout credits ledger once, Bank payout never credits ledger, Admin manual recovery debits ledger. Public Balance projects signed net ledger. Recovery is excluded from legacy service-fee receivables. Payment/Debt/Statement still need cutover. See [Refund Management](14-refund-management.md) and [continuation evidence](VERIFICATION-REFUNDS-2026-10-20.md).

## Delta quyền 18/10/2026
BOD/FINANCE không có quyền sửa Client wallet qua API Ledger/Financials; chỉ scope Supplier đã chốt. Operational Admin không được ghi SERVICE_COST vào Client ledger. Payload tài chính vận hành lọc Supplier Net/GP và dòng SERVICE_COST; migration dữ liệu legacy cần rehearsal riêng.

## Chốt nghiệp vụ 14/10/2026 — backend đã cập nhật
- Một Debt đang mở/client. `debt` tăng gốc Debt hiện tại và lưu nguồn statement trong `credit_debt_sources`; trả hết mới mở Debt mới. Nhiều Debt legacy đang mở: từ chối top-up và yêu cầu đối chiếu, không tự ghi đè lịch sử.
- Chuyển operational receivable sang Debt giải phóng sức mua mặc định, không tạo ledger Payment; `exclude_room` không còn là lựa chọn chính sách. Thanh toán Debt không tăng sức mua lần hai, kể cả phần trả lãi.
- Deadline trong hạn; top-up/`extend_debt` chỉ gia hạn có lý do và audit. Debt quá hạn tự block Purchase.
- Lãi %/ngày trên gốc còn lại, làm tròn cent mỗi ngày; event gốc/lãi hiệu lực từ ngày thay đổi, lãi từng ngày đã kết thúc lưu riêng bất biến. `debt_rate` đổi mức lãi từ hôm nay, không hồi tố. Mức mặc định 0 nếu Admin không cấu hình; Debt legacy bắt đầu ghi lịch sử từ khi gặp lần đầu, không backfill lãi tùy ý.
- Payment tự trả Debt (lãi trước gốc), rồi statement FIFO deadline/kỳ/id. Admin `allocate`/`apply_credit` override có reason + audit và chống retry trùng.
- Schema bổ sung `debt_interest_events`, `debt_daily_interest`, allocation `interest_cents`; interest không sinh operational charge hoặc giả Payment. Debt receivable gồm gốc và lãi, sức mua bù phần Debt đúng một lần.
- Reserve/charge triggers theo [Purchase](./04-purchase-engine.md).


**Trạng thái:** Có triển khai trong repository, không đồng nghĩa đã được nghiệm thu production. **Rà soát:** 2026-10-13 (đọc code và tài liệu; chưa chạy E2E). **Quy tắc:** code + automated tests là bằng chứng hành vi hiện tại; yêu cầu chưa triển khai ghi riêng, không mô tả như đã chạy.

## Hành vi
- Balance Ledger phản ánh giao dịch tiền; statement tuần (thứ Hai–Chủ nhật) là chứng từ công nợ; allocation nối khoản thanh toán/hạn mức với khoản phải thu.
- Credit limit mặc định 0; hạn thanh toán mặc định 14 ngày sau kết thúc kỳ; quá hạn hoặc khóa mua ảnh hưởng khả năng tạo purchase.
- Purchase versioned reserve trước khi charge; tiền được hạch toán khi đủ tracking/label, refund/điều chỉnh cần audit và chống ghi trùng.
- Payment tự phân bổ Debt trước rồi statement FIFO; Admin được override và tái cơ cấu khoản nợ có audit. SERVICE_COST nội bộ không tác động purchasing balance của Client.
- Request key cho payment/allocation đảm bảo replay đúng payload trả kết quả cũ, đổi payload cùng key phải reject; receipt cùng transaction.
## Nguồn & kiểm tra
- `src/lib/credit.ts`, `src/lib/finance.ts`, `src/lib/money-command.ts`, `src/lib/transaction-taxonomy.ts`, `scripts/verify-credit.cjs`, `scripts/verify-balance-idempotency.cjs`, `scripts/verify-domain-finance.cjs`.
## Cần quyết định
- Backfill dữ liệu legacy và multi-currency/FX trước production.

## API và kiểm thử bổ sung
- `POST /api/financials`: action `debt` (statement_id, amount, deadline, reason, daily_rate_pct tùy chọn), `extend_debt`, `debt_rate` (debt_id, daily_rate_pct, reason). Hiệu lực hôm nay; không nhận ngày hồi tố.
- `scripts/verify-debt-reconciliation.cjs`: top-up nhiều source, retry, interest segments, payment interest-first, audit override, room không double restoration, overdue block.
- UI đã có đổi lãi, top-up và gia hạn có lý do; còn cần browser UAT; chưa có scheduler độc lập, accrual được materialize khi thao tác/đọc tài chính. Chưa hỗ trợ FX.

- Override trong Debt: allocation `debt_order: PRINCIPAL_FIRST` cho Admin; mặc định `INTEREST_FIRST`. Reason/audit vẫn bắt buộc.

## Cancellation — 15/10/2026
- Refund tự động theo policy, không Admin approval; tổng đã charge gồm phụ phí, trừ refund trước. Trước charge chỉ release reserve. Hỗ trợ ngoài policy qua form Balance Adjustment Credit (Admin, Finance controls); POST /api/financials action balance_credit với amount, reason, request_key bắt buộc. Ghi ADJUSTMENT_CREDIT/audit cùng transaction, retry không ghi trùng, không đổi Actual Supplier Cost hoặc kết quả huỷ. Phân bổ support vào GP doanh nghiệp/Order cần quy tắc báo cáo riêng. Xem [Cancellation](./06-cancellation.md).

## Rà soát bổ sung 15/10/2026 — refund theo Order
- Claim mới nhiều Order bắt buộc Admin nhập phân bổ từng Order, tổng bằng refund Claim; không tự chọn tỷ lệ nghiệp vụ. Claim một Order tự gán toàn bộ. Compensation vẫn ghi riêng theo Claim.
- Bảng additive `claim_refund_allocations` lưu cents cho mọi Order trong Claim (kể cả 0), trong cùng immediate transaction với ledger, decision và audit. Kiểm tra đúng tập Order, không trùng, không âm và không vượt charge còn hoàn được từng Order, gồm phụ phí Order/Lot. Retry không thêm payout.
- Cancellation và Claim dùng chung `order-refunds.ts` để trừ refund theo Order. Claim lịch sử chưa phân bổ vẫn trừ toàn Claim bảo thủ; không backfill đoán tỷ lệ. Cần Owner đối chiếu trước migration lịch sử.
- UI Admin nhập tổng và số tiền từng Order. Regression: verify-operations (allocation, overlap, legacy, cancellation ledger). Browser UAT chưa thực hiện.

## Delta 16/10
- APPROVED: phụ phí cân đo hợp lệ tự debit không cần confirm/duyệt lần hai; phải kiểm tra idempotency/đo lại và nối statement/refund/report trước xác nhận hoàn thành. `inbound.ts` còn approval tại thời điểm đầu ngày; xem delta lượt tiếp tục bên dưới cho ePacket auto charge. Phụ phí Supplier Reconciliation vẫn theo D15.
- Supplier account/Balance/Statements/Payments là phạm vi DEFERRED với permission spec riêng, không tái sử dụng Client Balance như thể đã triển khai. GP-Net chỉ BOD/authorized finance; quyền ADMIN hiện chưa đủ phân tách. Xem [Operational Flow](OPERATIONAL-FLOW.md).

## Delta lượt tiếp tục 16/10/2026
Phụ phí cân đo tự động đã có cho ePacket có giá khóa: WEIGHT_ADJUSTMENT debit, public note/audit cùng transaction; statement/refundable total dùng shippingChargeCents, reconciliation revenue thêm khoản đã debit (không cộng hai lần khi Order đã hủy). Legacy/manual route còn pending. Sổ [phải trả Supplier](13-supplier-payables.md) là GĐ1 D24, độc lập Client Balance/Cost/Recovery; portal login sau GĐ1.

## 18/10 — tổng quan kiểm soát Client và review giao dịch
Admin/Sales có tổng quan trong phạm vi quyền, gồm Wallet, Credit Limit, AR, overdue, reserves, room mua, lý do khóa và warning allocations lịch sử; tìm/lọc rủi ro rồi drill-down. Mobile dùng thẻ Client. GET overview dùng accountFinancials hiện có (có thể materialize FIFO/interest như màn chi tiết), không đổi công thức tiền. Form chi tiết có review và kết quả trước/sau trong cùng transaction; sheet Balance có review từng dòng và snapshot trước/sau batch, không dự đoán phân bổ. Import Excel chưa có preflight mới. Xem [UAT mới và giới hạn](UAT-BULK-LEDGER-2026-10-18.md).

## Thay đổi tiếp theo — Payment không phân bổ Statement (20/10/2026)
- Luồng `allocateFIFO` chỉ tự phân bổ Payment vào Debt (lãi/gốc). Phần còn lại tác động Balance; Statement chỉ là dữ liệu đối soát, không nhận Payment allocation mới.
- Statement quá hạn không tự chặn mua; chỉ Debt quá hạn và lệnh khóa độc lập chặn mua. `purchasing_balance_cents` là phần dương của Balance ròng sau tái phân loại Debt.
- Phân bổ Statement lịch sử không bị xóa; UI chuyển Balance→Debt và tự động phân bổ Debt đã dùng rule mới. 24/24 domain suites PASS trên DB kiểm thử cô lập; cần HTTP, Owner UAT và migration trước production.

## Owner chốt 19/10/2026 — Balance ròng / Debt
- `balance_cents` giữ nguyên số dư ledger lịch sử. `net_balance_cents` = ledger balance + phần Debt được loại khỏi sức mua theo công thức hiện hành (outstanding Debt trừ tổng lãi đã ghi nhận). Giữ semantics trả lãi đã kiểm chứng: tiền trả Debt/lãi không tăng room lần hai. Không ghi bút toán credit/Payment khi chuyển Debt.
- Credit Limit áp dụng Balance ròng; Reserve giảm room. Số âm vượt limit vẫn lưu đầy đủ, không cap ledger và không tự tạo Debt. API `available_to_buy_cents` tiếp tục là headroom có thể âm; lệnh mua phải qua `purchase_blocked` và kiểm tra số tiền, không dùng riêng headroom làm quyền mua.
- Admin `debt` chỉ chuyển tối đa phần Balance ròng âm và phần Statement chưa trả, trong cùng immediate transaction. Reserve không phải nguồn Debt. Retry cùng request key trả receipt, payload khác bị từ chối. UI gửi key; domain vẫn chấp nhận lệnh legacy không key, các caller mới phải dùng key.
- Debt trong hạn không chiếm Credit Limit; deadline là ngày cuối còn được mua, chỉ `deadline < ngày hiện tại tại Asia/Ho_Chi_Minh` mới quá hạn. Gia hạn không gỡ các khóa độc lập. Admin đổi lãi lưu old/new rate, ngày hiệu lực, actor/reason; gia hạn lưu old/new deadline.
- Full reject Payment vẫn chỉ Admin, không thay/xóa Payment gốc, tạo PAYMENT_REVERSAL và khôi phục allocation gốc theo hành vi hiện tại. Audit bổ sung snapshot allocations trước khi xóa quan hệ live, số tiền và reversal ID. Đây **không** là luồng Finance xác nhận thực nhận một phần.
- Regression: `scripts/verify-owner-credit.cjs` (32 assertions, DB mới tự tạo trong temp), `scripts/e2e-owner-credit.cjs` (localhost rõ ràng, dùng fixture trên; quyền và requests đồng thời). Xem [báo cáo 19/10](VERIFICATION-OWNER-CREDIT-2026-10-19.md).
- **Blocker:** `debt` hiện yêu cầu nguồn Statement; phần Balance âm thuần do PAYMENT_REVERSAL (bị loại khỏi credit_items để tránh nhân đôi AR đã khôi phục) chưa có nguồn chuyển phù hợp. Không tạo phí/Statement giả để lách. Cần thiết kế nguồn Balance Adjustment và conservation invariant trước khi hỗ trợ chuyển toàn bộ loại số âm.
