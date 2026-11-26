# Báo cáo Day 14 — Nguyễn Văn Hùng — 2A202603097

- Mã học viên dùng để chọn frame: `097`
- `seed_tag` của hai tập: `393590736f`

## 1. Dự đoán trước sweep

Tôi dự đoán tăng `score_thr` từ 0,1 lên khoảng 0,3 sẽ giảm công sửa trên tập A nhiều hơn việc chỉ tăng `min_points`. Trên BEV của `s01f45`, nhiều hộp nằm dọc hai bên đường. Ảnh camera cho thấy có hộp chiếu lên hàng cây. Ở `s04f46`, ba hộp Car số 11, 12 và 13 có điểm tin cậy lần lượt là 0,240, 0,215 và 0,177. Cả ba đều đã bị loại khỏi bản tham chiếu. Trên ba frame, cấu hình gốc có 42 hộp cần xóa.

Tôi chọn mức tăng vừa phải vì lọc nhầm một vật thật tốn 1,0 điểm công để thêm lại, trong khi bỏ được một hộp thừa chỉ giảm 0,3. Dự đoán sẽ được kiểm bằng tổng chi phí và số hộp phải thêm sau khi đổi ngưỡng.

## 2. Tập A và lựa chọn cấu hình

Với cấu hình gốc (`score_thr=0.1`, `min_points=0`), lệnh `pp_prelabel.py --gt d14_097/ref_A.json` ghép được 50 trong 92 hộp dự đoán với 54 hộp tham chiếu trong bán kính 50 m.

| Frame | Hộp dự đoán | Hộp tham chiếu | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|---:|---:|
| s01f45 | 44 | 19 | 26 | 1 | 7 | 12,3 |
| s04f46 | 14 | 8 | 6 | 0 | 0 | 1,8 |
| s05f12 | 34 | 27 | 10 | 3 | 3 | 7,5 |
| **Tổng** | **92** | **54** | **42** | **4** | **10** | **21,6** |

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 42 | 4 | 10 | 21,6 |
| Cấu hình sau sweep | — | — | — | — |

Chờ kết quả sweep để ghi tham số được chọn và chi phí. Với mỗi lượt leave-one-out, sẽ đối chiếu chi phí trên frame giữ lại với mức thấp nhất trong lưới trên chính frame đó, rồi giải thích lựa chọn cấu hình cho tập B.

## 3. So sánh trước và sau trên tập A

Chờ ảnh BEV từ `pp_compare.py` và số xóa, thêm, sửa của cấu hình đã chọn để đối chiếu với dự đoán ở mục 1. Chi phí gốc dùng để tính phần trăm thay đổi là 21,6.

## 4. Tập B

Danh sách B gồm 12 frame thuộc 4 sequence. Chờ bản xuất `ref_B.json` sau khi rà soát và lưu đủ 12 frame trên CVAT để điền kết quả đo và xác định loại hộp tốn nhiều công sửa nhất.

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| — | — | — | — |

## 5. Giới hạn

- Tập A chỉ có ba frame. Riêng `s01f45` chiếm 12,3 trong tổng số 21,6 điểm công gốc, nên một cấu hình xử lý tốt cảnh này có thể chi phối kết quả chung. Kết quả từng lượt leave-one-out giúp đánh giá ảnh hưởng đó.
- PointPillars được huấn luyện trên KITTI với ba lớp Car, Cyclist và Pedestrian. Trên dữ liệu VF, việc phân biệt Truck và Bus dựa vào kích thước hộp. Cần dùng ảnh camera và các mặt chiếu LiDAR để kiểm tra lại các lớp này.
- Chi phí được tính theo công thức `0,3 × xóa + 1,0 × thêm + 0,5 × sửa`. Hai lần chỉnh hộp có thể mất thời lượng rất khác nhau dù nhận cùng trọng số. Báo cáo dùng đơn vị điểm công cho phép so sánh này.
