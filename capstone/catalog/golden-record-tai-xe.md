# Golden record · Tài xế

> Ví dụ hư cấu ở CaseCo. Ba hệ thống cùng giữ thông tin tài xế: `tai_xe_ung_dung`, `tai_xe_ho_so`, `tai_xe_thanh_toan`. File này ghi quy tắc chọn nguồn (survivorship) cho từng trường.

**Owner của dữ liệu tài xế:** Chủ sở hữu sản phẩm Tài xế
**Steward:** Steward Quản lý tài xế

| Trường | Nguồn ưu tiên 1 | Nguồn ưu tiên 2 | Khi hai nguồn mâu thuẫn |
| --- | --- | --- | --- |
| Họ tên | tai_xe_ho_so | tai_xe_ung_dung | Ưu tiên hồ sơ đã xác minh; nếu khác thì steward yêu cầu tài xế xác nhận và lưu lý do |
| Số điện thoại liên lạc | tai_xe_ung_dung | tai_xe_ho_so | Ưu tiên số đã xác thực gần nhất; nếu khác thì khóa cập nhật tự động và yêu cầu xác minh |
| Biển số xe | tai_xe_ho_so | tai_xe_ung_dung | Ưu tiên hồ sơ quản lý tài xế; nếu khác thì giữ giá trị cũ và mở phiếu kiểm tra |
| Tài khoản nhận tiền | tai_xe_thanh_toan | Không có (xác minh trực tiếp qua chứng từ ngân hàng) | Chỉ nhận tài khoản đã đối soát tại `tai_xe_thanh_toan`; nếu thiếu hoặc có nghi ngờ thì tạm dừng chi trả và báo Steward Đối soát |

## Bản ghi trùng

Ứng dụng tài xế có các mã kết thúc bằng `-B`: cùng một người đăng ký hai lần. Quy tắc gộp của nhóm:

- Gộp bản ghi có hậu tố `-B` vào bản ghi mang mã gốc (phần trước `-B`) khi khớp ít nhất hai trong ba thuộc tính: `ho_ten` (chuẩn hóa không dấu), `sdt` và `bien_so`; giữ lịch sử bản ghi nguồn và ánh xạ mã, không xóa dữ liệu gốc.
- Nếu không đủ hai thuộc tính khớp, không tự động gộp; steward tạo hàng đợi xử lý thủ công và ghi quyết định.
