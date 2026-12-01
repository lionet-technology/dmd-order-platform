## Context recovery — 02/12/2026

Current continuation: giữ OPEN credit note identity, void evidence/cutoff, tax mapping, historical claim allocation và quyền chi tiết. Super Admin direction đã Approved (Feature 01), không đồng nghĩa các quyền ghi cụ thể đã triển khai. Financial Health mới xem Feature 16.

# GĐ1 · Quyết định tài chính trước pilot · 21/11/2026

Nền đối chiếu là local HEAD, origin/main và GitHub main tại `9e103f9e6f6258ad9acf5b5cadff7a087151361f`. Phạm vi VNĐ cho tài khoản mới. Các mục OPEN bên dưới cần Owner/Finance xác nhận.

| Quyết định | Hiện tại và rủi ro | Đề xuất và nội dung cần chốt |
|---|---|---|
| **P0 · Credit note** | Dòng Excel có khóa Supplier/chứng từ/dòng. Actual đã duyệt ghi delta payable. Claim, Bank và offset có sự kiện riêng. Kiểm tra tham chiếu chữ giống nhau trước đây chỉ chặn theo chiều Actual ghi trước. Mã khác nhau cho cùng dòng vẫn có thể dẫn đến vừa giảm payable qua Actual vừa giảm payable qua offset. GP hiện chỉ lấy Actual được duyệt. | Thêm khóa nguồn chung **Supplier + mã chứng từ + mã dòng** vào luồng hiện có. Một dòng chọn **điều chỉnh Actual/payable** hoặc **ghi nhận recovery**. Bank/offset dùng mã giao dịch riêng và tham chiếu nghĩa vụ đã ghi, cho phép thực hiện từng phần. Với Actual 100 và credit 15, GP chỉ hưởng 15 một lần. Owner/Finance chốt định danh trên từng mẫu, loại chứng từ đi theo nhánh nào, cách hoàn nguyên và ghi điều chỉnh kỳ hiện tại kèm kỳ gốc. [Feature 38](38-vnd-supplier-receivables.md), [40](40-vnd-post-shipping-import-reconciliation.md), [42](42-vnd-claim-refund-next.md) · OPEN. |
| **P0 · Supplier void theo tuyến** | Case có snapshot tuyến/Lot/Tracking và phí/bằng chứng cấu hình tại lúc mở. Nhật ký có trạng thái CONFIRMED/DENIED/EXPIRED và ghi chú. Ghi chú chưa xác thực mã phản hồi carrier, thời điểm carrier và cutoff theo tuyến. Actual và Claim dùng luồng chứng từ riêng. | Mỗi tuyến ký một bộ dữ liệu gồm mốc ETD/bàn giao và múi giờ, tình huống đủ điều kiện, tham chiếu yêu cầu và xác nhận carrier, người xác nhận, mức phí/tỷ lệ và căn cứ, xử lý denied/expired và phản hồi muộn. Ví dụ sau ETD giữ case ngoại lệ đến khi carrier xác nhận thực tế; Finance/BOD duyệt phí có chứng từ qua Reconciliation hoặc xử lý quyền thu hồi qua Claim. Owner cung cấp bộ quy tắc cho từng Supplier × Service/Sub-Service trước pilot. [Feature 30](30-supplier-cancellation-followup.md) · OPEN giá trị, chứng từ và cutoff. |
| **P0 · GP-Net sau Refund và Recovery** | Owner chốt ngày 25/11/2026. GP-Net = tổng thu sau Refund − tổng chi sau Recovery, bao gồm thuế và phụ phí ở cả hai vế. | Recovery ghi theo tháng duyệt và kỳ mua gốc. Bank/Offset tất toán phải thu. [Feature 42](42-vnd-claim-refund-next.md) ghi cách tính và ví dụ. [Feature 45](45-vnd-monthly-commission-closing.md) tiếp tục áp dụng GP-Base cho hoa hồng. |
| **P1 · Thuế Supplier** | Template hiện cộng các cột vào Actual/phụ phí thương mại; phí/thuế Client là luồng khác. Với freight 100 và thuế 10, map cả hai vào Actual có thể làm GP giảm 10 dù khoản thuế được khấu trừ. | Finance xác nhận loại thuế theo mẫu: chi phí thực hưởng vào Actual, thu hộ hoặc được khấu trừ theo dõi riêng và đối chiếu tổng phải trả. Chốt cột/mã khoản, giá gross/net, chứng từ sửa hoặc hoàn, journal và người duyệt trước khi triển khai mapping thuế. [Feature 40](40-vnd-post-shipping-import-reconciliation.md), [41](41-vnd-supplier-period-gp-control-tower.md) · OPEN. |
| **P1 · Quyền ghi tài chính** | Admin quản lý nghiệp vụ, tạo void và quyết định Client Claim. Finance thực trả Client; Finance/BOD duyệt Supplier Actual và ghi sổ Supplier. Pricing V1 kiểm tra root; Cancel & Duplicate theo quyền Admin hiện hành. | Ưu tiên giữ quyền hiện hành khi pilot. Nếu phải ủy quyền, Owner xác nhận từng thao tác (Edit/Cancel & Duplicate, pricing/publish/global, ghi/dò soát journal), tuyến/tài khoản, người duyệt và nhật ký cần lưu. [Feature 01](01-auth-rbac.md), [Approved Decisions](SERVICE-V1-APPROVED-DECISIONS.md), [Feature 43](43-gd1-completion-decision-backlog.md) · OPEN phạm vi ủy quyền. |

## Thay đổi kỹ thuật

Manual Actual và Supplier Import kiểm tra lại tham chiếu trùng trong giao dịch duyệt, theo Supplier và đối sánh không phân biệt hoa thường như journal hiện có. Hàng đợi hiển thị lý do, khóa Accept cho dòng xung đột và vẫn cho Skip có audit. Mã dùng chung giữa các Lot của cùng chứng từ Actual tiếp tục theo phạm vi Lot hiện hành. Căn cứ nhận diện một dòng đi qua nhiều journal vẫn thuộc quyết định P0.

## Supplier Reconciliation V2 · cập nhật triển khai

[Feature 30](30-supplier-cancellation-followup.md#đối-chiếu-phí-void-trong-exception-queue) ghi cách áp dụng phí cố định hoặc hoàn 90%/100% cho hồ sơ void theo Route và lượt. Chính sách 90% dùng Actual đã duyệt và chụp tại thời điểm mở hồ sơ. Căn cứ phí thiếu đi vào rà soát. [Feature 40](40-vnd-post-shipping-import-reconciliation.md#supplier-reconciliation-v2--đợt-2) ghi batch và sửa Excel. Supplier Recovery Worklist và phân bổ vào GP được mô tả bên dưới.

## Phân bổ Supplier Recovery · 25/11/2026

[Pending Supplier Recovery](42-vnd-claim-refund-next.md#pending-supplier-recovery--25112026) lưu phân bổ khi Finance/BOD duyệt khoản phải thu, giữ Order, Sales và tháng mua. Bank/Offset tất toán theo sự kiện riêng. Sửa quyết định ghi biến động tại tháng ghi sổ hiện tại. GP-Net ghi toàn bộ phần phân bổ, gồm thuế. Xác minh DEV/TEST được theo dõi trong bằng chứng phát hành.
