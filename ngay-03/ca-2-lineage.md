# Kiểm tra nhanh · Ca 2 · Citigroup (7/2024)

> Không chấm điểm. Nhóm điền trong 5 phút tổng kết sau Ca 2, đẩy lên fork cùng bài lab.
> Đọc trước `docs/ho-so-ca/citigroup-lineage.md`.

**Nhóm:** Nhóm Đạt · duhocsinh4to10
**Vai trong ca này:** trưởng nhóm · thư ký · người trình bày · người phản biện

## 1. Catalog khác lineage ở đâu?

> Mỗi thứ trả lời câu hỏi gì? Một câu cho mỗi thứ.

- Catalog: trả lời có những bộ dữ liệu nào, nghĩa gì, owner/steward/custodian và dữ liệu cá nhân.
- Lineage: trả lời dữ liệu đi qua những bước nào, biến đổi ra sao và thay đổi nào ảnh hưởng con số.

## 2. Chọn phạm vi

> Nhóm chọn hướng A (từ dưới lên), B (từ trên xuống, bắt đầu từ dữ liệu trọng yếu) hay
> C (kiểm soát bù trước)? Bắt đầu với bao nhiêu phần tử dữ liệu trọng yếu, và là những cái nào?

- Chọn hướng B, bắt đầu từ dữ liệu trọng yếu: `thanh_toan`, `chuyen_di`, `doanh_thu_theo_kenh`, `dashboard_doanh_thu`; bổ sung các bảng staging và ngân sách.

## 3. Ai sở hữu lineage?

> Chức danh chịu trách nhiệm khi lineage sai hoặc lỗi thời.

- Owner là chủ sở hữu sản phẩm Tài chính quản trị; steward duy trì hằng ngày, Data Engineering là custodian.

## 4. Áp vào CaseCo: lineage doanh thu theo kênh

> Năm bước từ nguồn tới con số trên dashboard. Đánh dấu bước làm thay đổi con số và
> ghi ai cần được báo khi bước đó đổi.

| # | Bước | Đổi con số? | Báo cho ai |
| --- | --- | --- | --- |
| 1 | `chuyen_di` → `stg_chuyen_di` | Có | Steward Vận hành |
| 2 | `thanh_toan` → `stg_thanh_toan` | Có | Steward Đối soát thanh toán |
| 3 | Hai staging → `doanh_thu_theo_kenh` | Có | Giám đốc Tài chính |
| 4 | Doanh thu theo kênh → dashboard | Có | Steward Báo cáo quản trị |
| 5 | Dashboard → phân bổ ngân sách | Có | Giám đốc Marketing |
