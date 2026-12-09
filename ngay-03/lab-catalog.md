# Lab 3 · Catalog và lineage cho CaseCo

> Ví dụ hư cấu ở CaseCo. Ghi chép của nhóm trong giờ lab, xuất từ trang lab-ngay-3.html.

**Nhóm:** Nhóm Đạt · duhocsinh4to10
**Ngày:** 09/12/2026

## Phân công

| Mảng | Người làm |
| --- | --- |
| Nghiệp vụ: thuật ngữ, catalog, golden record | duhocsinh4to10 |
| Kỹ thuật: chạy pipeline, lineage tự động, tìm lỗi | duhocsinh4to10 |

## Câu hỏi kỹ thuật

1. Kênh nào có một tuần giảm khoảng 18%? Có mấy kênh như vậy?
   - Có 2 kênh giảm khoảng 18%: doanh nghiệp giảm 18,4% ở tuần 16/11; đối tác giảm 18,9% ở tuần 23/11.
2. Nếu `thanh_toan` đổi, những bảng nào phía sau bị ảnh hưởng?
   - `stg_thanh_toan`, `doanh_thu_theo_kenh`, `dashboard_doanh_thu`, `phan_bo_ngan_sach`.
3. Mức giảm nào là lỗi dữ liệu, mức nào là dao động thật? Bằng chứng:
   - **Kênh `doi_tac` (tuần `2026-11-23`, −18,9%) là lỗi dữ liệu:** Số chuyến thực tế tăng từ 280 lên 294 chuyến, nhưng trong `du-lieu/raw/thanh_toan.csv` có 67 dòng của đối tác `HK02` ghi `don_vi = nghin_dong` (tổng `so_tien = 9.025` nghìn đồng thay vì `9.025.000` đồng). Bước 3 (`du-lieu/sql/03_doanh_thu_theo_kenh.sql`) cộng thẳng `SUM(t.so_tien)` mà không kiểm tra/quy đổi `don_vi`, làm doanh thu tụt giả ~9,02 triệu đồng (xuống `34.519.025` đồng, có số lẻ `025` bất thường).
   - **Kênh `doanh_nghiep` (tuần `2026-11-16`, −18,4%) là dao động thật:** Số chuyến giảm thật từ 205 xuống 172 chuyến (sau khi tuần `2026-11-09` tăng đột biến từ 160 lên 205), đơn giá trung bình/chuyến vẫn ổn định (~144.000–148.000 đồng) và không có sai lệch đơn vị tiền tệ.
4. Ba định nghĩa “chuyến hoàn thành” cho ba con số nào?
   - 5.083 là tài xế bấm kết thúc trong `chuyen_di`; 4.894 là thanh toán thành công trừ hoàn tiền 7 ngày; 5.247 là đặt không bị hủy trong 2 phút đầu từ `su_kien_ung_dung`.

## Phiếu chấm của quan sát viên

| Tiêu chí | Điểm | Ghi chú |
| --- | --- | --- |
| Thuật ngữ đủ ba thành phần | 20 | Cả hai thuật ngữ có sự kiện, khoảng thời gian, nguồn |
| Người duyệt đúng tầng | 20 | Người duyệt là chức danh nghiệp vụ |
| Catalog có owner nghiệp vụ | 20 | 11/11 dòng có owner là chức danh nghiệp vụ |
| Lineage và lỗi | 20 | Đủ cạnh SQL, bước nghiệp vụ và bằng chứng giảm theo kênh |
| Hợp đồng kiểm tra được | 20 | Có đơn vị tiền, ngưỡng số và báo trước 14 ngày |
| Tổng | 100/100 | |
