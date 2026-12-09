# Kiểm tra nhanh · Ca 1 · Public Health England (7/2020)

> Không chấm điểm. Nhóm điền trong 5 phút tổng kết sau Ca 1, đẩy lên fork cùng bài lab.
> Đọc trước `docs/ho-so-ca/phe-dinh-nghia-tu-vong.md`.

**Nhóm:** Nhóm Đạt · duhocsinh4to10
**Vai trong ca này:** trưởng nhóm · thư ký · người trình bày · người phản biện

## 1. Ba phương án, mỗi phương án một câu

| Phương án | Định nghĩa "ca tử vong do COVID" (sự kiện + cửa sổ thời gian + nguồn) |
| --- | --- |
| A · giữ nguyên | Ca tử vong được ghi theo định nghĩa giám sát PHE tại thời điểm báo cáo, nguồn hồ sơ PHE, không áp cửa sổ bổ sung. |
| B · 28 ngày | Người chết trong 28 ngày sau xét nghiệm dương tính, theo hồ sơ xét nghiệm và khai tử PHE. |
| C · 60 ngày | Người chết trong 60 ngày sau xét nghiệm dương tính, theo hồ sơ xét nghiệm và khai tử PHE. |

## 2. Dữ liệu sai hay định nghĩa sai?

> Một hai câu: hệ thống của PHE có ghi sai ca tử vong nào không, hay vấn đề nằm ở chỗ khác?

- Đây là khác biệt định nghĩa và cửa sổ thời gian, không nhất thiết là dữ liệu nhập sai.

## 3. Ai ký định nghĩa?

> Tên chức danh (không phải phòng ban) của người duyệt, và vì sao không phải đội dữ liệu.

- Người duyệt: Chief Medical Officer/giám đốc y tế công cộng; đây là trách nhiệm nghiệp vụ, không phải đội dữ liệu.

## 4. Áp vào CaseCo: "chuyến hoàn thành"

> Viết một định nghĩa đủ ba thành phần cho CaseCo. Ba con số ở Phụ lục 3 (5.083, 4.894, 5.247)
> khác nhau vì sao? Định nghĩa của nhóm cho ra con số nào?

- Định nghĩa: chuyến có `trang_thai = hoan_thanh`, tính theo `ket_thuc_luc` trong 02/11–29/11/2026 từ `chuyen_di`.
- Con số và lý do: 5.083; khác 4.894 và 5.247 vì hai định nghĩa kia lần lượt dùng thanh toán và sự kiện đặt không hủy.
