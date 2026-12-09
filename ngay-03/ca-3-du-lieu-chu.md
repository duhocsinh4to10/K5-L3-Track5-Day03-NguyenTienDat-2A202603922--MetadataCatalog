# Kiểm tra nhanh · Ca 3 · Target Canada (mùa thu 2012)

> Không chấm điểm. Nhóm điền trong 5 phút tổng kết sau Ca 3, đẩy lên fork cùng bài lab.
> Đọc trước `docs/ho-so-ca/target-canada-du-lieu-chu.md`.

**Nhóm:** Nhóm Đạt · duhocsinh4to10
**Vai trong ca này:** trưởng nhóm · thư ký · người trình bày · người phản biện

## 1. Lỗi nên bị chặn ở đâu?

| Lỗi | Lẽ ra phải chặn ở bước nào, bằng quy tắc gì |
| --- | --- |
| Inch thay vì cm | Chặn ở kiểm tra schema/đơn vị đo; chỉ nhận cm. |
| Sai thứ tự dài · rộng · cao | Chặn ở data contract bằng thứ tự trường chuẩn. |
| Sai đơn vị tiền | Chặn bằng mã tiền tệ và kiểm tra VND. |
| Dữ liệu giả để "cho qua" | Chặn bằng kiểm tra nguồn sự thật và audit, không ghi đè dữ liệu nguồn. |

## 2. Nguồn sự thật

> "Nguồn sự thật" cho một sản phẩm (hoặc một tài xế ở CaseCo) nghĩa là gì? Một hai câu.

- Nguồn sự thật là hệ thống được chỉ định có trách nhiệm nghiệp vụ cao nhất cho từng trường; giá trị được chọn theo quy tắc và có lịch sử quyết định.

## 3. Áp vào CaseCo: tài xế Nguyễn Văn An

> Tài xế xuất hiện ở ba hệ thống. Với mỗi trường, hệ thống nào thắng và vì sao?

| Trường | Hệ thống ưu tiên 1 | Lý do |
| --- | --- | --- |
| Họ tên | tai_xe_ho_so | Hồ sơ đã xác minh, xử lý mâu thuẫn thủ công |
| Biển số | tai_xe_ho_so | Hồ sơ quản lý xe là nguồn được xác minh |
| Số điện thoại | tai_xe_ung_dung | Ưu tiên số đã xác thực gần nhất |
| Tài khoản nhận tiền | tai_xe_thanh_toan | Chỉ dùng tài khoản đã đối soát |

## 4. Năm cam kết cho hợp đồng dữ liệu

> Mỗi cam kết phải kiểm tra được: có đơn vị, có ngưỡng bằng số, có số ngày báo trước.

1. Tỷ lệ đầy đủ `chuyen_id` ≥ 99,5% mỗi ngày; báo trước 14 ngày khi đổi schema.
2. Giá cước VND là số nguyên không âm 100% bản ghi; báo trước 14 ngày.
3. Mã kênh thuộc 3 giá trị hợp lệ 100%; báo trước 14 ngày.
4. Bản ghi hoàn thành có thanh toán khớp ≥ 99%; báo trước 14 ngày.
5. Báo cáo tuần phát hành trước 12:00 thứ Hai với độ trễ tối đa 1 ngày; báo trước 14 ngày.
