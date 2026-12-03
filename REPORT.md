# Báo cáo Day 19 · Active learning

Giữ các đề mục và điền nội dung vào từng chỗ trống. Nếu chưa có dữ liệu, điền `N/A` và lý do. Giữ thông tin cá nhân ngoài báo cáo.

## 1. Dữ liệu

- **Weight khởi tạo** yolo26n.pt
- **Số ảnh test và số box theo từng lớp** (`car`, `truck`, `pedestrian`) 30 ảnh (74, 4, 7)
- **Cách tôi chọn 20 ảnh vòng 0 và lý do** SỬ dụng lệnh lấy mẫu ngẫu nhiên
- **Quy ước tôi tự thêm khi gán nhãn** (kèm ID ảnh nếu có) không có

## 2. Kết quả từng phase

Dán bảng từ `results/summary.md` sau khi chạy `python3 tools/al.py summary`.

**AP50** đo chất lượng phát hiện của từng lớp ở ngưỡng [IoU](docs/GUIDELINE.md#2-cách-vẽ-box) 0,50. **mAP50** là trung bình AP50 của các lớp có nhãn trong bộ test. Dấu `–` nghĩa là chỉ số chưa xác định, chẳng hạn AP50 của một lớp không có nhãn test.

| Model | Ảnh train | mAP50 | Precision | Recall | F1 | AP50 car | AP50 truck | AP50 pedestrian |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| baseline | 0 | 0.637 | 0.714 | 0.824 | 0.765 | 0.825 | 0.264 | 0.821 |
| round0 | 20 | 0.781 | 0.837 | 0.847 | 0.842 | 0.919 | 0.728 | 0.696 |
| round1 | 35 | 0.833 | 0.817 | 0.894 | 0.854 | 0.925 | 0.854 | 0.719 |
| round2 | 50 | 0.785 | 0.773 | 0.882 | 0.824 | 0.927 | 0.700 | 0.727 |
| round3 | 65 | 0.769 | 0.786 | 0.906 | 0.842 | 0.943 | 0.625 | 0.739 |

## 3. Từng vòng active learning

Dùng số ảnh trong `selections/roundN.txt` làm mẫu số. Lấy số box từ `labels/roundN.edits.json`. Nếu còn ảnh chưa duyệt, ghi lý do.

## 3. Từng vòng active learning

| Vòng | Số ảnh đã duyệt / số ảnh được chọn | Số box giữ / chỉnh / đổi lớp / thêm / xóa | ID ảnh bất định tiêu biểu và vì sao model phân vân |
|---|---:|---|---|
| round1 | 15 / 15 | 48 / 7 / 0 / 9 / 8 | `d19_191.jpg` (uncertainty `0.9134`, 6 box): Phía trước có chiếc rơ-moóc khung lồng sắt đen hình dáng lạ (khó phân định giữa car, truck và nền), bỏ xót các xe ở xa |
| round2 | 15 / 15 | 23 / 10 / 1 / 2 / 7 | `d19_188.jpg` (uncertainty `0.8160`, 4 box): xe bán tải (pickup) trắng đi ngay phía trước dễ khiến model phân vân giữa car và truck, nhiều xe bị tán cây và biển báo che khuất một phần |
| round3 | 15 / 15 | 20 / 5 / 0 / 3 / 0 | `d19_014.jpg` (trong danh sách chọn cho `round3`): Có chiếc xe đen chạy chìm hẳn vào vùng bóng râm tối dưới tán cây bên phải và một xe đen khác bị xe SUV bạc che khuất một nửa ở làn trái, khiến model phân vân ở vùng tối và vật bị che  |

Nếu đã hoàn thành vòng 3, thêm một dòng vào bảng.

## 4. Phân tích

## 4. Phân tích

- **So sánh model sau train với baseline COCO**:
  - `baseline` đạt `mAP50 = 0.637` (`car = 0.825`, `truck = 0.264`, `pedestrian = 0.821`).
  - Mô hình đạt đỉnh ở `round1` (`mAP50 = 0.833`, +0.196 so với baseline). Ở vòng cuối `round3` (65 ảnh), `mAP50` đạt `0.769` (+0.132), trong đó `Recall` tăng lên `0.906` (tổng cộng `fn = 8`: `car` 5, `truck` 1, `pedestrian` 2; `fp = 21`), `AP50 car` đạt đỉnh `0.943` (+0.118), `AP50 truck` đạt `0.625` (+0.361), còn `AP50 pedestrian` đạt `0.739` (-0.082).
- Lớp nào cải thiện nhiều nhất, lớp nào kém nhất và vì sao?
  - Cải thiện nhiều nhất là `truck` (+0.361 ở `round3`, đỉnh +0.590 ở `round1`): Nhờ chuẩn hóa lại ranh giới phân loại so với COCO gốc (chỉ gán `truck` cho xe tải thùng/cỡ lớn, tách khỏi xe bán tải/SUV). Về sau số mẫu `truck` bổ sung ít nên AP50 dao động nhẹ.
  - Kém nhất là `pedestrian` (-0.082): Do dữ liệu huấn luyện mất cân bằng nghiêm trọng (rất ít mẫu `pedestrian` so với `car`), khiến việc fine-tune làm giảm nhẹ khả năng nhận diện người đi bộ vốn có sẵn từ COCO.
- **Lỗi theo ID ảnh** (từ `results/round3/test_predictions.csv` và `results/round3/preview.jpg`):
  - Nhận nhầm (FP): `d19_024.jpg` — trên cùng một chiếc xe phía trước (`x1≈115, y1≈121`), mô hình dự đoán chồng chéo cả box đỏ `truck` (`conf=0.7034`) lẫn `car` (`conf=0.5055`) do cấu trúc đầu và thùng xe tách biệt khiến NMS không gộp được.
  - Bỏ sót (FN): `d19_035.jpg` — có 1 box xanh `car` trong nhãn test nhưng hoàn toàn không xuất hiện box đỏ dự đoán nào trong `test_predictions.csv`, do xe ở khoảng cách xa hoặc bị che khuất/ngược sáng khiến độ tin cậy rơi dưới ngưỡng `0.25`.
- Ảnh model chọn khác gì so với ảnh tôi tự chọn ở vòng 0?
  - Vòng 0 chọn ngẫu nhiên theo thời gian (`seed=42`) nên nhiều khung hình thông thoáng, ánh sáng đều. Ngược lại, Active Learning ở `round1`–`round3` nhắm đúng các ca khó mà model phân vân nhất: xe hình dáng lạ (`d19_191.jpg`), xe bán tải dễ nhầm xe tải (`d19_188.jpg`), hoặc vùng bóng râm gắt/che khuất (`d19_014.jpg`).


Tìm dự đoán theo ID trong `results/roundN/test_predictions.csv`. Trong `preview.jpg`, box xanh là nhãn test và box đỏ là dự đoán. CSV và preview chỉ hiện dự đoán có độ tin cậy từ 0,25. AP50 còn tính dự đoán dưới ngưỡng này.

Nếu `fn = 0` (bỏ sót) hoặc `fp = 0` (nhận nhầm) trong `metrics.json`, ghi `N/A` cho loại lỗi tương ứng, ví dụ `N/A (FP = 0)`.

## 5. Giới hạn

- Bộ test 30 ảnh từ ba đoạn ghi giới hạn cách tôi diễn giải kết quả như thế nào?
  - Quy mô tập test nhỏ (chỉ 30 ảnh lấy từ 3 đoạn video cố định) và số lượng mẫu giữa các lớp rất chênh lệch (`car` 74 box, trong khi `truck` chỉ có 4 box và `pedestrian` chỉ có 7 box). Vì mẫu số của `truck` và `pedestrian` quá ít, chỉ cần mô hình nhận nhầm hoặc bỏ sót 1–2 vật thể là chỉ số AP50 của lớp đó biến động mạnh (±15–20%), nên các con số đánh giá chưa phản ánh đầy đủ khả năng tổng quát hóa trên các cung đường, thời tiết hoặc điều kiện ánh sáng ban đêm khác.
- Tôi dừng ở vòng nào, vì sao và sẽ làm gì nếu có thêm hai giờ?
  - Tôi dừng lại ở `round3` (tổng 65 ảnh huấn luyện, hoàn thành thêm 1 vòng tự chọn sau 2 vòng bắt buộc) vì hiệu năng của lớp chính `car` đã tiệm cận bão hòa (`AP50 car = 0.943`, `Recall = 0.906`) và dữ liệu mới bổ sung chủ yếu chỉ lặp lại thêm mẫu `car`.
  - Nếu có thêm hai giờ, tôi sẽ lọc và bổ sung có chủ đích các khung hình chứa `truck` và `pedestrian` (Class-balanced Active Learning) để khắc phục tình trạng mất cân bằng lớp, rà lại các trường hợp xe bán tải/rơ-moóc dễ nhầm giữa `car` và `truck`, và mở rộng tập test sang nhiều điều kiện thời tiết/ban đêm hơn.