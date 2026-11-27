# Báo cáo Day 14 — Nguyen Ngoc Dong — 2A202603291

> Bản thực hành có AI hỗ trợ. Mục 5b và nhận xét kết quả do AI soạn. Tập B là bản rà sơ bộ, còn chờ học viên xác nhận trên CVAT.

- Mã học viên dùng với `--student`: `2A202603291`
- `seed_tag` trong `frames_A.txt`: `82ac3100fd`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

**Bản nháp do AI soạn để tham khảo.**

Dự đoán tăng `score_thr` từ `0.1` lên `0.3` và giữ `min_points = 0` sẽ giảm tổng công sửa trên tập A. Ở frame `s03f41`, hai hộp `pp_id` 31 và 35 vẽ nhầm lên bụi cây, với điểm tin cậy lần lượt là 0,2791 và 0,2410. Ngưỡng `0.3` sẽ lọc hai hộp đó. Giữ `min_points = 0` giúp tránh áp thêm bộ lọc số điểm lên các vật thể thưa điểm như người đi bộ và xe hai bánh ở xa. Sweep sẽ kiểm tra liệu công xóa tiết kiệm được có bù phần công thêm nếu mô hình bỏ sót vật thật hay không.

## 2. Tập A và kết quả sweep

Có dùng AI để rà camera và LiDAR, loại hộp thừa, chỉnh một số hộp và thêm vật bị sót. Học viên đã rà lại tập A trong CVAT. Kết quả dùng bản `ref_A.json` đã xuất, gồm 41 hộp trên 3 frame.

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc (`score_thr=0.1`, `min_points=0`) | 71 | 6 | 1 | 27,8 |
| `best_config.json` (`score_thr=0.5`, `min_points=0`) | 10 | 13 | 0 | 16,0 |

Hai mức `min_points` là `0` và `5` cùng đạt 16,0 với `score_thr=0.5`. Giữ `0` để áp dụng đúng cấu hình đầu bảng mà script đã chọn.

| Frame bỏ ra khi chọn cấu hình | `score_thr` / `min_points` được chọn | Chi phí trên frame bỏ ra | Chi phí thấp nhất có thể trên frame đó |
|---|---|---:|---:|
| `s02f23` | `0.5` / `0` | 6,8 | 6,8 |
| `s03f41` | `0.5` / `0` | 2,3 | 2,3 |
| `s05f22` | `0.5` / `0` | 6,9 | 6,1 |

Cả ba lượt chọn cùng cấu hình. Trên `s05f22`, chi phí cao hơn cấu hình tốt nhất riêng của frame đó 0,8 điểm. Kết quả này chỉ mô tả ba frame tập A.

## 3. So sánh trước và sau

![So sánh cấu hình gốc và cấu hình đã chọn trên s03f41](../../d14_2A202603291/compare/s03f41.jpg)

Chi phí tập A giảm từ **27,8 xuống 16,0**, khoảng **42,4%**. Riêng `s03f41` giảm từ 9,0 xuống 2,3.

**Đối chiếu do AI soạn.** Dự đoán ở mục 1 đúng về chiều thay đổi. Ở `score_thr=0.3` và `min_points=0`, chi phí là 23,0. Số hộp cần xóa giảm từ 71 xuống 55, trong khi số cần thêm và sửa vẫn là 6 và 1. Cấu hình `0.5` giảm thêm hộp thừa, đồng thời khiến số hộp cần thêm tăng lên 13. Theo công thức của bài, phần giảm ở thao tác xóa lớn hơn phần tăng ở thao tác thêm.

## 4. Tập B

Áp dụng `best_config.json` cho 12 frame. PointPillars tạo 162 hộp. Bản rà bằng AI lưu trên CVAT có 145 hộp. Có 31 hộp được đánh dấu trong thuộc tính `note` để xác nhận lại vì bị che hoặc lớp chưa rõ.

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 34 | 17 | 4 | 29,2 |

Các số trên do `pp_prelabel.py` tính bằng cách so sánh `pred_B.json` với bản nháp `ref_B.json` lấy từ CVAT. Nhóm `Car` tốn công nhất theo phép đo, với 22 hộp cần xóa, 6 cần thêm và 4 cần sửa, tổng 14,6 điểm. Ba hộp `Bus` được bổ sung khi rà.

## 5. Giới hạn

- Sweep chỉ dùng 3 frame tập A. Kết quả leave-one-out trên số frame này chưa đủ để suy rộng sang toàn bộ dữ liệu VF.
- PointPillars học trên KITTI nên các lớp VF như `Bus` và `Truck` cần rà kỹ từ camera và LiDAR.
- Chi phí là số đo theo trọng số của bài. Bản nháp tập B còn các hộp chờ xác nhận nên số liệu có thể đổi sau khi học viên rà.
