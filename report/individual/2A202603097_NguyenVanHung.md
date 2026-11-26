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
| `score_thr=0.3`, `min_points=10` | 34 | 4 | 10 | 19,2 |

Trong 15 cấu hình, cặp `score_thr=0.3`, `min_points=10` có chi phí thấp nhất và được chọn cho tập B. Khi chỉ tăng ngưỡng điểm lên 0,3, chi phí đã giảm còn 19,5. Khi chỉ tăng số điểm LiDAR tối thiểu lên 10, chi phí là 20,4. Việc phối hợp hai ngưỡng loại thêm được một hộp thừa so với chỉ tăng ngưỡng điểm.

| Frame giữ lại | Cấu hình chọn trên hai frame còn lại (`score_thr`, `min_points`) | Chi phí trên frame giữ lại | Thấp nhất trên frame đó |
|---|---|---:|---:|
| s01f45 | 0,3 và 10 | 10,8 | 9,6 |
| s04f46 | 0,3 và 10 | 0,9 | 0,3 |
| s05f12 | 0,5 và 0 | 11,4 | 7,5 |

Hai lượt đầu chọn lại cấu hình dùng cho B. Khi giữ lại `s05f12`, hai frame còn lại ưu tiên ngưỡng 0,5, nhưng ngưỡng đó làm chi phí trên `s05f12` tăng 3,9 điểm so với mức thấp nhất của frame. Tôi giữ ngưỡng 0,3 vì nó cân bằng cả ba cảnh. Trên toàn tập A, tăng ngưỡng lên 0,5 làm số hộp phải thêm tăng từ 4 lên 14.

## 3. So sánh trước và sau trên tập A

![So sánh s04f46 trong bán kính 50 m, cấu hình gốc bên trái và cấu hình đã chọn bên phải](../../d14_097/compare/s04f46.jpg)

Ở `s04f46`, số hộp thừa màu đỏ giảm từ 6 xuống 3. Số hộp cần thêm và sửa đều bằng 0 ở cả hai cấu hình, nên riêng frame này giảm từ 1,8 xuống 0,9 điểm công. Trên cả ba frame, chi phí giảm từ 21,6 xuống 19,2, tương đương **11,1%**. Cả 2,4 điểm giảm được đều đến từ 8 hộp bớt phải xóa.

Dự đoán ở mục 1 đúng trên tập A. So với cấu hình gốc, riêng việc tăng `score_thr` lên 0,3 giảm 2,1 điểm công, còn riêng việc tăng `min_points` lên 10 giảm 1,2 điểm. Hiệu quả khác nhau theo cảnh. Chi phí giảm 1,5 điểm ở `s01f45`, giảm 0,9 ở `s04f46` và giữ mức 7,5 ở `s05f12`.

## 4. Tập B

Cấu hình đã chọn tạo 294 hộp trên 12 frame thuộc 4 sequence, gồm 224 Car, 63 Cyclist và 7 Pedestrian. Theo yêu cầu của học viên, trợ lý AI đã đối chiếu các hộp với ảnh camera và LiDAR, chỉnh nhãn rồi lưu vào Job 46 trên CVAT local. Bản xuất sau khi lưu có 135 hộp trên đủ 12 frame, gồm 116 Car, 13 Cyclist, 4 Truck, 1 Bus và 1 Pedestrian. Tôi đã trực tiếp kiểm lại toàn bộ 135 hộp trên cả 12 frame của tập B trong CVAT local.

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 174 | 15 | 3 | 68,7 |

Trong bán kính 50 m, phép đo ghép được 120 cặp hộp. Hộp Car thừa chiếm nhiều công nhất. Riêng 110 hộp Car phải xóa tương ứng 33,0 điểm công. Tính cả ba lớp dự đoán, thao tác xóa chiếm 52,2 điểm, thêm chiếm 15,0 điểm và sửa các cặp đã ghép chiếm 1,5 điểm. Khi hộp cũ và hộp đã chỉnh không đạt ngưỡng ghép, phép đo tính một lần xóa và một lần thêm.

Ở `s02f02`, ảnh bên hông cho thấy thân xe buýt đỏ đi sát xe thu dữ liệu. LiDAR cho thấy một thân xe dài khoảng 12 m. Bản tham chiếu có một hộp Bus thay cho các hộp Car rời rạc. Ở `s02f35`, người đi xe hai bánh phía trước bên phải bị bỏ sót và được thêm vào lớp Cyclist. Ở `s05f37`, bản tham chiếu có chiếc van xanh cách khoảng 35 m. Mặt sau của xe buýt phía trước đã cách hơn 55 m nên nằm ngoài phạm vi chấm.

## 5. Giới hạn

- Tập A chỉ có ba frame. Riêng `s01f45` chiếm 12,3 trong tổng số 21,6 điểm công gốc, nên một cấu hình xử lý tốt cảnh này có thể chi phối kết quả chung. Kết quả từng lượt leave-one-out giúp đánh giá ảnh hưởng đó.
- PointPillars được huấn luyện trên KITTI với ba lớp Car, Cyclist và Pedestrian. Trên dữ liệu VF, việc phân biệt Truck và Bus dựa vào kích thước hộp. Cần dùng ảnh camera và các mặt chiếu LiDAR để kiểm tra lại các lớp này.
- Một trường hợp còn nghi vấn về lớp (`UNCERTAIN_CLASS`) là hộp Truck ở `s05f12`, tâm x = 20,57 m và y = −14,80 m. Hộp rộng 1,36 m. Trên cam06, hàng cây che một phần vật thể màu xanh, nên khó xác nhận đây là xe chở hàng. Nhãn tham chiếu đang dùng khi tính công sửa ghi Truck.
- Chi phí được tính theo công thức `0,3 × xóa + 1,0 × thêm + 0,5 × sửa`. Hai lần chỉnh hộp có thể mất thời lượng rất khác nhau dù nhận cùng trọng số. Báo cáo dùng đơn vị điểm công cho phép so sánh này.
