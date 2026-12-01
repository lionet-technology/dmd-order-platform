## Context recovery — 02/12/2026

APPROVED UX architecture: Service là nhóm dịch vụ, SubService là phân nhánh, Supplier là đối tác cung ứng. Route kết hợp ba cấu hình, quản trị availability/hold, giá, phí, phụ phí, giới hạn. Service và Supplier là hai góc nhìn cùng cấu hình Route, không có hai nguồn chỉnh sửa độc lập. Không suy diễn phải chuyển toàn bộ global/shared pricing vào bảng Route; đối chiếu Feature 23–29.

## Rate USD–VND — 16/11/2026
[Current versioned Rate and ePacket USD-source conversion](29-service-v1-fx.md): Admin save/confirm, new VND quote snapshots, immutable history. Operational VND Purchase/ledger cutover remains incomplete.

## UPS V1 core — 14/11/2026
[Calculation and staged global confirmation](26-ups-v1-core.md). No operational UPS optimizer/price cutover yet.

## V1 staged pricing — 14/11/2026
[Immutable Net/Proposal, sequential markup and Review/Publish backend](25-service-v1-pricing.md). Operational USD pricing described below remains CURRENT until verified VNĐ cutover. No change to purchased prices.

## Client confirmation enforcement — 04/11/2026
This supersedes the 28/10 legacy/domain exemption below. Every new priced Purchase with actor CLIENT requires the displayed opaque quote key in `purchaseService`, within the same immediate transaction as Reserve. Missing/stale keys reject normally as DATA purchase items; reload Draft/Preview and explicitly reconfirm. `/api/client-orders` uses `expected_quotes`; legacy `/api/purchase-jobs` uses `expected_quote_key` and returns the same batch item shape for Client purchase. Admin/Sales behavior is unchanged. Accepted purchases replay the locked snapshot before checking a new key, including after prices change.

Current policy is service/adapter based, not a configurable AUTO/MANUAL DB column: UPS and Chuyên tuyến use the approved unpriced service-request/manual Admin-price exception (no displayed monetary quote, Reserve or Charge at request). ePacket Standard/Eco DMD uses the versioned AUTO adapter. Unsupported ePacket/Yun combinations or missing active auto tables fail closed; no manual fallback or new Yun/UPS adapter was introduced. Regression: `verify-purchase-consent.cjs`, `verify-epacket.cjs`, `verify-client-carton-api.cjs`.

# Service Route & Pricing

## Stale Client confirmation — 28/10/2026
Saved Client Draft pricing includes an opaque quote key (route/version/config/discount/amount/measurement). Client purchase submits the displayed keys. Under the same immediate transaction as Reserve, a changed quote rejects that Order and asks for Draft reload/reconfirmation; existing accepted-purchase retry still returns the original snapshot. Route active/Hold checks remain authoritative at purchase. Domain/legacy callers without an expected key retain existing re-quote semantics; this is a consent check for the Client UI, not an authorization token. No Net is exposed in the key.


## Emergency Hold — 23/10/2026
Admin reversible Hold freezes affected orders and route configuration; Undo restores prior statuses and prior warehouse Hold. No price/money change or route lifecycle migration. [Scope and deferred replacement](18-emergency-route-hold.md).

## Tạm thời UPS / Chuyên tuyến — Owner 20/10/2026
UPS/chuyên tuyến cho Client lên Order trước khi có bảng giá tự động. Khi Admin chuẩn bị cấp Tracking/Label bắt buộc nhập **giá bán tổng toàn Order USD** (không phải Supplier Net Cost, không nhân theo số Carton). Reserve đúng một lần theo giá đó và kiểm tra Balance/Credit; khi Label xuất hiện mới Charge một lần theo `completeReserve`; giữ Snapshot/Statement V2. Giá không được sửa sau khi có Tracking/Reserve/Snapshot; thay giá sau phải theo flow Adjustment/case, không sửa im lặng. ePacket/Yun giữ báo giá tự động và 1 Carton. Khi thiếu Supplier Template vẫn được Admin nhập Tracking thủ công, nhưng export file mua Supplier không có fallback. Xem `VERIFICATION-MANUAL-UPS-CARTON-2026-10-20.md`.

**Hiện hành: 18/10/2026.** Owner chọn nhập Base Rate được duyệt; không tự chuyển Net thành bảng giá bán. Xem [verification](VERIFICATION-COMMIT-2026-10-18.md).

## ePacket Standard/Eco DMD
- Version mới có weight,net,base_rate. Base Rate nhập độc lập; Net phục vụ cost.
- Retail = Base Rate × (1 + markup%); Sales Price = Retail × (1 − discount%). Đổi Net không đổi Base/Retail/Sales Price.
- Nếu API từ chối quyền hoặc không tải được cấu hình giá, tab Giá & phụ phí hiển thị lỗi tại chỗ và ẩn các điều khiển. API đọc và sửa Pricing (kể cả công tắc Client tự đặt mua) yêu cầu Root Owner.
- Upload CSV/XLSX cần Root Owner, xác nhận bảng đã duyệt; Activate chỉ chấp nhận Base Rate dương. Không chấp nhận Base markup cũ.
- Purchase mới bị chặn nếu active version cũ thiếu Base Rate. Không tự backfill giá từ Net.
- Snapshot mua bất biến. Công thức Net→Base/Retail cũ chỉ giữ cho snapshot lịch sử/reweigh, không dùng để chấp nhận Purchase mới.
- Billable kg = max(weight,volume/5000), tier đầu tiên đủ cân, tối đa 10 kg; không round trước khi chọn tier.
- Phụ phí chiều dài/vùng xa và reweigh dùng version đã khóa.
- API config/CSV vận hành không trả Net. Download để trống Net; file nhập cần estimate hợp lệ từ nguồn được phép, không đoán giá hoặc coi ô bị che là 0.
- Seed không tự sinh Base từ Net trên DB vận hành. Giá giả lập chỉ dùng NODE_ENV=test với DB riêng.

## Route khác và giới hạn
- Khóa route: Service + Sub-Service + Supplier.
- Adapter Base Rate tự động cho UPS/Yun/custom chưa được triển khai trong thay đổi này. Luồng manual legacy còn tồn tại: không coi mọi route GĐ1 đã có gate Base Rate.
- Chưa nhận bảng giá Owner thực tế; không activate giá demo hoặc coi test fixture là UAT giá thật.
- Supplier Cost không được tự thay snapshot giá bán. Phụ phí khách riêng cần lý do/audit; coverage/FX xem feature 09.
- Cancellation theo route xem feature 06.

## Nguồn và test
src/lib/epacket-pricing.ts, route-pricing.ts; API route-pricing; route-pricing-panel.tsx.
verify-epacket.cjs kiểm tra tier/surcharge/snapshot; verify-release-gates.cjs kiểm tra Net đổi không thay giá, chặn bảng thiếu Base, Owner reload markup và không nhận Net.
