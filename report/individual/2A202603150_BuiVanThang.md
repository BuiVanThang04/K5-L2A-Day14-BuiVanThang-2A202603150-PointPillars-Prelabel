# Báo cáo Day 14 — Bùi Văn Thắng — 2A202603150

> Sao chép file này thành `report/individual/<MSSV>_<HoTen>.md` (không dấu), ví dụ `2A20260000_NguyenVanAn.md`.

- Mã học viên dùng với `--student`: `2A202603150`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi dự đoán sẽ giảm công sửa nhiều nhất là `score_thr`, khi tăng từ `0.1` lên `0.5`.
- Tập A có 77 hộp thừa ở cấu hình gốc. Tôi dự đoán khi tăng ngưỡng lên `0.5`, tôi sẽ phải thêm lại 3 hộp xe thật (+3,0 điểm), nhưng bớt xóa 12 hộp thừa (−3,6 điểm) và bớt chỉnh 3 hộp (−1,5 điểm). Tổng chi phí dự kiến giảm 2,1 điểm, từ 26,6 xuống 24,5.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc (`score_thr=0.1`, `min_points=0`) | 77 | 2 | 3 | 26,6 |
| `best_config.json` (`score_thr=0.5`, `min_points=0`) | 16 | 10 | 2 | 15,8 |

Sweep thử 15 cấu hình trên 3 frame. Tôi chọn tăng `score_thr` từ `0.1` lên `0.5` và giữ `min_points=0`. Ở ngưỡng `0.5`, cả ba mức `min_points` (0, 5, 10) cho cùng số hộp cần xóa, thêm, sửa và cùng chi phí. So với cấu hình gốc, cấu hình đã chọn bớt 61 hộp cần xóa và 1 hộp cần sửa, đồng thời phải thêm 8 hộp. Chi phí theo công thức của lab giảm 10,8 điểm.

**Leave-one-out.** Mỗi lượt chọn cấu hình trên hai frame và tính chi phí trên frame còn lại.

| Frame giữ lại để chấm | `score_thr` | `min_points` | Chi phí trên frame giữ lại | Thấp nhất có thể trên frame đó |
|---|---:|---:|---:|---:|
| `s02f34` | 0,5 | 0 | 5,9 | 5,2 |
| `s03f25` | 0,5 | 0 | 4,8 | 4,8 |
| `s05f37` | 0,5 | 0 | 5,1 | 5,1 |

Cả ba lượt đều chọn cùng một cấu hình. Cấu hình này đạt chi phí thấp nhất trong lưới trên `s03f25` và `s05f37`, còn trên `s02f34` cao hơn mức thấp nhất 0,7 điểm. Tôi giữ cấu hình này cho tập B vì lựa chọn nhất quán trong cả ba lượt và có tổng chi phí thấp nhất trên tập A. Tập A chỉ có 3 frame, nên cần xem kết quả trên tập B để đánh giá khả năng áp dụng.

## 3. Trước/sau (bước 8)

![So sánh BEV của frame s05f37 giữa cấu hình gốc và cấu hình đã chọn](../../d14_2A202603150/compare/s05f37.jpg)

Trên `s05f37`, cấu hình gốc ở bên trái và cấu hình đã chọn ở bên phải. Số hộp cần xóa giảm từ 34 xuống 7, số vật cần thêm tăng từ 2 lên 3 và số hộp cần sửa đều bằng 0. Chi phí trên frame này giảm từ 12,2 xuống 5,1 điểm.

Dự đoán ở mục 1 đúng về chiều thay đổi. Tăng `score_thr` từ `0.1` lên `0.5` với `min_points=0` làm tổng chi phí trên tập A giảm từ 26,6 xuống 15,8 điểm, tương đương khoảng 40,6%. Tôi dự kiến giảm 2,1 điểm, còn kết quả thực tế giảm 10,8 điểm, chênh 8,7 điểm.

Tôi dự đoán bớt 12 hộp cần xóa, thêm 3 vật bị sót và bớt 3 hộp cần sửa. Thực tế, số hộp cần xóa giảm từ 77 xuống 16, tức bớt 61 hộp và giảm 18,3 điểm. Số vật cần thêm tăng từ 2 lên 10, tức tăng 8 điểm. Số hộp cần sửa giảm từ 3 xuống 2, tức giảm 0,5 điểm. Số hộp thừa bị loại nhiều hơn dự đoán là lý do chính khiến chi phí giảm mạnh hơn, dù số vật bị sót cũng tăng nhiều hơn dự đoán.

## 4. Tập B

Tôi chạy `scripts/pp_prelabel.py` với `best_config.json` trên 12 frame tập B và đối chiếu với `ref_B.json`. Cấu hình tạo 162 hộp, trong đó 123 hộp ghép được với 137 hộp tham chiếu.

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 39 | 14 | 2 | 26,7 |

`Car` tốn công sửa nhiều nhất. Có 19 hộp `Car` thừa, 8 xe bị sót và 1 hộp ghép với nhãn tham chiếu `Car` cần sửa, tổng cộng 14,2 trên 26,7 điểm. Frame `s01f08` có chi phí cao nhất (6,0 điểm), trong đó 4 điểm đến từ 4 vật cần thêm.


## 5. Giới hạn

- Cấu hình được chọn từ 3 frame tập A. Kết quả leave-one-out trên ba frame đó có thể thay đổi khi cảnh và mật độ vật thể thay đổi.
- Trọng số PointPillars được huấn luyện trên KITTI với ba lớp `Car`, `Cyclist` và `Pedestrian`. Lab suy ra `Truck` và `Bus` bằng quy tắc kích thước, nên xe lớn vẫn có thể bị bỏ sót hoặc nhận thành `Car`.
- Chi phí là điểm theo trọng số xóa, thêm và sửa. Tôi chỉ đo cấu hình đã chọn trên tập B, nên mức giảm 40,6% ở mục 3 chỉ áp dụng cho tập A.
