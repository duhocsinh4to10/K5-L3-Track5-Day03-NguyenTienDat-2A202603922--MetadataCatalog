# Catalog dữ liệu CaseCo

> Ví dụ hư cấu ở CaseCo. Owner của file này: steward dữ liệu. Bắt đầu ở Lab 3 (Ngày 3), cập nhật suốt khóa.

Catalog trả lời: có dữ liệu gì, ở đâu, của ai, nghĩa là gì. Lineage nằm ở các file `lineage-*.md` cùng thư mục.

Quy tắc, kiểm tra tự động sẽ báo lỗi nếu sai:

- Owner là **một chức danh**, không phải một đơn vị. IT và Data Engineering là custodian, không làm owner.
- Cột “Dữ liệu cá nhân” ghi **Có** hoặc **Không**.
- Mỗi bộ dữ liệu xuất hiện trong một sơ đồ lineage phải có một dòng ở đây.
- Mô tả do AI viết mà chưa ai duyệt: mở đầu bằng `[AI, chưa duyệt]`. Dòng đó chưa được tính là đã có mô tả.

| Bộ dữ liệu | Mô tả | Owner | Steward | Custodian | Dữ liệu cá nhân | CDE | Nguồn tạo ra |
| --- | --- | --- | --- | --- | --- | --- | --- |
| su_kien_ung_dung | Nhật ký đặt và hủy chuyến từ ứng dụng. | Chủ sở hữu sản phẩm Ứng dụng khách hàng | Steward Sự kiện ứng dụng | IT | Có | su_kien_id, chuyen_id, loai, luc | Ứng dụng đặt xe |
| chuyen_di | Bản ghi chuyến, trạng thái, kênh và giá cước. | Chủ sở hữu sản phẩm Vận hành chuyến đi | Steward Vận hành chuyến đi | Data Engineering | Có | chuyen_id, trang_thai, gia_cuoc_vnd | Ứng dụng đặt xe |
| thanh_toan | Giao dịch thu tiền và hoàn tiền của chuyến. | Chủ sở hữu sản phẩm Thanh toán | Steward Đối soát thanh toán | IT | Có | thanh_toan_id, trang_thai, so_tien, don_vi | Hệ thống thanh toán |
| stg_chuyen_di | Dữ liệu chuyến đã chuẩn hóa cho mô hình doanh thu. | Chủ sở hữu sản phẩm Vận hành chuyến đi | Steward Vận hành chuyến đi | Data Engineering | Có | chuyen_id, kenh, gia_cuoc_vnd | du-lieu/sql/01_stg_chuyen_di.sql |
| stg_thanh_toan | Thanh toán đã chuẩn hóa và lọc trạng thái. | Chủ sở hữu sản phẩm Thanh toán | Steward Đối soát thanh toán | Data Engineering | Có | thanh_toan_id, so_tien, don_vi | du-lieu/sql/02_stg_thanh_toan.sql |
| doanh_thu_theo_kenh | Doanh thu và số chuyến tổng hợp theo ngày và kênh. | Chủ sở hữu sản phẩm Tài chính quản trị | Steward Tài chính dữ liệu | Data Engineering | Không | ngay, kenh, doanh_thu_vnd | du-lieu/sql/03_doanh_thu_theo_kenh.sql |
| dashboard_doanh_thu | Dashboard doanh thu tuần phục vụ điều hành. | Chủ sở hữu sản phẩm Tài chính quản trị | Steward Báo cáo quản trị | Data Engineering | Không | tuan_bat_dau, doanh_thu_vnd | du-lieu/sql/04_dashboard_doanh_thu.sql |
| phan_bo_ngan_sach | Tỷ trọng phân bổ ngân sách marketing theo kênh. | Chủ sở hữu sản phẩm Marketing | Steward Marketing | Data Engineering | Không | kenh, ty_le_ngan_sach_pct | du-lieu/sql/05_phan_bo_ngan_sach.sql |
| tai_xe_ung_dung | Hồ sơ tài xế do tài xế nhập trên ứng dụng. | Chủ sở hữu sản phẩm Tài xế | Steward Quản lý tài xế | IT | Có | tai_xe_id, ho_ten, sdt | Ứng dụng tài xế |
| tai_xe_ho_so | Hồ sơ tài xế đã xác minh bởi bộ phận quản lý. | Chủ sở hữu sản phẩm Tài xế | Steward Quản lý tài xế | Nhóm Quản lý tài xế | Có | tai_xe_id, ho_ten, bien_so | Nhóm Quản lý tài xế |
| tai_xe_thanh_toan | Thông tin nhận tiền của tài xế. | Chủ sở hữu sản phẩm Thanh toán tài xế | Steward Đối soát tài xế | IT | Có | tai_xe_id, tai_khoan_nhan_tien | Hệ thống thanh toán |

Cột CDE: ghi tên các cột là phần tử dữ liệu trọng yếu (sai thì ảnh hưởng lớn, hoặc vào báo cáo quan trọng), ví dụ `gia_cuoc_vnd`.
