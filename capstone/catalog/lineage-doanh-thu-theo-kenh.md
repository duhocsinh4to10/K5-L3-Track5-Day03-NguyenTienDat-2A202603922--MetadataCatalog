# Lineage · Doanh thu theo kênh

> Ví dụ hư cấu ở CaseCo. Owner của lineage này là owner của bảng doanh thu theo kênh (ghi trong `README.md`). Vẽ tay ở Lab 3, rồi so với `lineage-tu-dong.md` do `scripts/lineage.py --ghi` sinh ra.

Mọi tên trong sơ đồ phải có một dòng trong catalog (`README.md`).

```mermaid
flowchart LR
    chuyen_di --> stg_chuyen_di
    thanh_toan --> stg_thanh_toan
    stg_chuyen_di --> doanh_thu_theo_kenh
    stg_thanh_toan --> doanh_thu_theo_kenh
    doanh_thu_theo_kenh --> dashboard_doanh_thu
    dashboard_doanh_thu --> phan_bo_ngan_sach
```

| Bước | Bộ dữ liệu | Phép biến đổi | Có thể làm đổi con số? | Đổi thì ai phải được báo |
| --- | --- | --- | --- | --- |
| 1 | `chuyen_di` → `stg_chuyen_di` | Chuẩn hóa chuyến, trạng thái và giá cước | Có | Chủ sở hữu sản phẩm Vận hành; Steward Vận hành |
| 2 | `thanh_toan` → `stg_thanh_toan` | Lọc giao dịch và chuẩn hóa trạng thái thanh toán | Có | Chủ sở hữu sản phẩm Thanh toán; Steward Đối soát |
| 3 | Hai staging → `doanh_thu_theo_kenh` | Join chuyến hoàn thành với thanh toán, loại hoàn tiền, nhóm theo kênh | Có | Giám đốc Tài chính và Steward Tài chính dữ liệu |
| 4 | `doanh_thu_theo_kenh` → `dashboard_doanh_thu` | Tổng hợp theo tuần và tính thay đổi so tuần trước | Có | Giám đốc Tài chính; Steward Báo cáo quản trị |
| 5 | `dashboard_doanh_thu` → `phan_bo_ngan_sach` | Tính tỷ trọng ngân sách marketing theo doanh thu | Có | Giám đốc Marketing; Steward Marketing |

## Phân tích tác động

Nếu `thanh_toan` đổi, các bộ dữ liệu bị ảnh hưởng: `stg_thanh_toan`, `doanh_thu_theo_kenh`, `dashboard_doanh_thu`, `phan_bo_ngan_sach`.

Người phải được báo trước: Chủ sở hữu sản phẩm Thanh toán, Giám đốc Tài chính, Giám đốc Marketing và các steward liên quan.

## Kết quả của mảng kỹ thuật

- Kênh `doanh_nghiep` giảm 18,4% ở tuần `2026-11-16` là **dao động thật**: số chuyến giảm từ 205 xuống 172, giá cước bình quân/chuyến ổn định (~144k–148k đồng).
- Kênh `doi_tac` giảm 18,9% ở tuần `2026-11-23` là **lỗi dữ liệu**: số chuyến tăng từ 280 lên 294, nhưng 67 dòng của đối tác `HK02` trong `thanh_toan.csv` ghi `don_vi = nghin_dong` (tổng `so_tien = 9.025`). Bước `03_doanh_thu_theo_kenh.sql` cộng thẳng `SUM(t.so_tien)` không kiểm tra `don_vi`, khiến doanh thu bị tụt giả xuống `34.519.025` đồng và làm sai lệch tỷ trọng phân bổ ngân sách ở `phan_bo_ngan_sach`.

## So với lineage tự động

> Sau khi chạy `python3 scripts/lineage.py --ghi`, ghi ít nhất một điểm khác giữa sơ đồ vẽ tay ở trên
> và `lineage-tu-dong.md`, và vì sao công cụ không thấy (hoặc vì sao nhóm vẽ sai).

- Lineage tự động chỉ đọc các cạnh bảng từ SQL (`01`–`05`) nên không thể hiện các bước nghiệp vụ nằm ngoài SQL như khâu nhập liệu/chuyển đổi đơn vị từ hệ thống đối tác `HK02`, bước đối soát hoàn tiền trong phép join, và bước phê duyệt phân bổ ngân sách Marketing sau `phan_bo_ngan_sach`.
