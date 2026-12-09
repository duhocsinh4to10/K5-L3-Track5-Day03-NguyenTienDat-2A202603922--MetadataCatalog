# Thuật ngữ nghiệp vụ

> Ví dụ hư cấu ở CaseCo. Owner của file này: steward dữ liệu. Bắt đầu dùng từ Ngày 3.

Một định nghĩa dùng được phải nói rõ **sự kiện**, **khoảng thời gian** và **hệ thống nguồn**. Thuật ngữ dùng chung cho nhiều khối do hội đồng dữ liệu duyệt: ghi chức danh người ký, không ghi “hội đồng”.

Kiểm tra tự động báo lỗi khi một dòng đã có định nghĩa mà thiếu sự kiện, khoảng thời gian, hệ thống nguồn, steward hoặc người duyệt.

| Thuật ngữ | Định nghĩa | Sự kiện | Khoảng thời gian | Hệ thống nguồn | Không tính | Steward | Người duyệt | Phiên bản | Ngày hiệu lực |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Chuyến hoàn thành | Chuyến có `trang_thai = hoan_thanh` và có thời điểm kết thúc hợp lệ. | Một bản ghi chuyến được tài xế kết thúc. | 02/11–29/11/2026, tính theo `ket_thuc_luc`. | `chuyen_di`, pipeline staging. | Không tính chuyến hủy hoặc thiếu thời điểm kết thúc. | Steward Vận hành chuyến đi | Giám đốc Vận hành | v1.0 | 09/12/2026 |
| Doanh thu theo kênh | Tổng `so_tien` (đã quy đổi chuẩn VND theo `don_vi`) của các chuyến hoàn thành có thanh toán thành công, nhóm theo kênh. | Khoản tiền của chuyến được ghi nhận hợp lệ. | Theo tuần 02/11–29/11/2026, giờ Việt Nam. | `chuyen_di`, `thanh_toan`, `doanh_thu_theo_kenh`. | Không tính hoàn tiền, chuyến hủy, giao dịch chưa đối soát hoặc chưa quy đổi đơn vị tiền. | Steward Tài chính dữ liệu | Giám đốc Tài chính | v1.0 | 09/12/2026 |
| Chuyến hủy | Chuyến có `trang_thai = huy` trong hệ thống đặt xe. | Trạng thái chuyến chuyển sang hủy. | Từ lúc đặt đến khi kết thúc ngày 29/11/2026. | `chuyen_di`. | Không tính chuyến hoàn thành. | Steward Vận hành chuyến đi | Chủ sở hữu sản phẩm Vận hành | v1.0 | 09/12/2026 |
| Kênh ứng dụng | Chuyến do khách đặt trực tiếp trên ứng dụng CaseCo. | `kenh = ung_dung`. | Theo ngày/tuần trong kỳ báo cáo. | `chuyen_di`. | Không tính `doi_tac` và `doanh_nghiep`. | Steward Kênh phân phối | Giám đốc Kinh doanh | v1.0 | 09/12/2026 |
| Kênh đối tác | Chuyến đến từ đối tác có `doi_tac_id`. | `kenh = doi_tac` và mã đối tác hợp lệ. | Theo tuần báo cáo. | `chuyen_di`. | Không tính chuyến không có đối tác. | Steward Kênh phân phối | Giám đốc Kinh doanh | v1.0 | 09/12/2026 |
| Kênh doanh nghiệp | Chuyến từ khách hàng doanh nghiệp. | `kenh = doanh_nghiep`. | Theo tuần báo cáo. | `chuyen_di`. | Không tính hai kênh còn lại. | Steward Kênh phân phối | Giám đốc Kinh doanh | v1.0 | 09/12/2026 |
| Thanh toán thành công | Giao dịch có trạng thái thành công và không bị hoàn tiền trong 7 ngày. | Giao dịch được cổng thanh toán xác nhận. | Trong 7 ngày sau giao dịch, kỳ 02/11–29/11/2026. | `thanh_toan`. | Không tính giao dịch lỗi, chờ xử lý hoặc đã hoàn tiền. | Steward Đối soát thanh toán | Giám đốc Tài chính | v1.0 | 09/12/2026 |
| Doanh thu thuần | Doanh thu sau khi loại các khoản hoàn tiền hợp lệ. | Bản ghi thanh toán khớp với chuyến hoàn thành. | Theo tuần, chốt sau 7 ngày đối soát. | `stg_thanh_toan`, `doanh_thu_theo_kenh`. | Không tính doanh thu chưa đối soát. | Steward Tài chính dữ liệu | Giám đốc Tài chính | v1.0 | 09/12/2026 |
| Dashboard doanh thu | Báo cáo tuần tổng hợp số chuyến và doanh thu theo kênh. | Pipeline ghi kết quả thành công. | Tuần kết thúc Chủ nhật. | `dashboard_doanh_thu`. | Không phải sổ cái kế toán cuối kỳ. | Steward Báo cáo quản trị | Giám đốc Tài chính | v1.0 | 09/12/2026 |
| Phân bổ ngân sách | Tỷ trọng ngân sách marketing suy ra từ doanh thu từng kênh. | Dashboard được chốt và phân bổ theo tỷ trọng. | Tuần kế tiếp kỳ báo cáo. | `phan_bo_ngan_sach`. | Không thay thế phê duyệt ngân sách. | Steward Marketing | Giám đốc Marketing | v1.0 | 09/12/2026 |
