# Báo cáo Day 18

Mã số: 2A202604067
Link fork GitHub: https://github.com/ntnguyen03/K5-L2L3-Lab-Day18-2A202604067-NguyenTruongNam-DomainGap-Augmentation
Nơi train và thiết bị (CPU/GPU): Máy Windows, GPU NVIDIA GeForce RTX 3050 Laptop.

## 1. Dữ liệu và rà nhãn

Đã rà 24 ảnh đánh giá và 30 ảnh huấn luyện. Nhóm đánh giá giữ 123 box, chỉnh 0, thêm 0 và xóa 20, còn 100 box car và 23 box person. Nhóm huấn luyện giữ 132 box, chỉnh 0, thêm 3 và xóa 45, còn 129 box car và 6 box person. Các số liệu lấy từ lệnh xuất nhãn của lab.

Ở r025.jpg và r031.jpg, nhãn person trên người đang đi xe đạp bị loại theo quy tắc của bài. Box car phủ nắp capo ở r019.jpg và r030.jpg cũng được xóa. Ca khó là r058.jpg, nơi ba người qua đường đứng gần nhau và che khuất một phần. Các box được tách theo phần nhìn thấy của từng người.

## 2. Baseline và domain gap

Domain gap (điểm AP50): 58.7

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| `real_only` | 48.8 | 62.0 | 35.6 | 91.9 |
| `synth_only` | 38.5 | 42.1 | 34.9 | 97.2 |

Chênh lệch được tính từ hai tập đánh giá của cùng mô hình `synth_only`. Ở `r028.jpg`, xe sáng màu sát mép phải bị bỏ sót ở ngưỡng 0,25 dù có một box khớp với độ tin cậy 0,2101. Người đi bộ gần giữa ảnh cũng chỉ đạt 0,0392. Khung hình thật có xe sát nhau, vật thể bị cắt ở rìa và vùng đường nằm trong bóng cây. Trong batch CARLA của baseline, nhiều vật thể đứng tách nhau trên đường thoáng, kể cả trong cảnh mưa và sương. Đây là một khác biệt về bố cục có thể góp phần vào mức giảm AP50. [Ảnh các ca bỏ sót](results/synth_only_misses.jpg) · [Batch CARLA](results/synth_only_batch.jpg)

## 3. Quá trình thử nghiệm

Dùng 30 ảnh thật đã rà cho mọi lượt trộn. Sắp xếp ảnh CARLA theo hàm băm với seed 0 rồi lấy 100 hoặc 200 ảnh đầu. Bộ 100 ảnh là tập con của bộ 200 ảnh. Các điều kiện mưa, đêm và sương mù đều được giữ trong danh sách lấy mẫu. Mỗi lượt bắt đầu từ YOLO26n, với 400 bước mục tiêu, kích thước 480, batch 8 và đóng băng 10 tầng đầu. Số bước thực tế được làm tròn lên để chạy trọn epoch.

1. `mix200` thử giả thuyết rằng 200 ảnh CARLA bổ sung đủ biến thể cho 30 ảnh thật. AP50 thật đạt **50.2** (+1.4 điểm so với `real_only`). Lượt sau giảm lượng CARLA để đo ảnh hưởng của tỷ lệ trộn.
2. `mix100` thử xem giữ tỷ trọng ảnh thật cao hơn có giúp trên ảnh đường phố thật hay không. AP50 thật đạt **57.2** (+7.0 điểm so với `mix200`). Hai lượt augmentation dùng chung danh sách của `mix100` để so trực tiếp.
3. `mix100_flip` thử lật ngang với xác suất 0,5 để thay đổi hướng xuất hiện của xe và người đi bộ. AP50 thật đạt **58.4** (+1.2 điểm so với `mix100`). Lượt sau tắt lật ngang để đo riêng mosaic.
4. `mix100_mosaic` thử mosaic với xác suất 0,7 để đưa nhiều bố cục và kích thước vật thể vào một ảnh. AP50 thật đạt **59.6** (+2.4 điểm so với `mix100`). So cả bốn lượt và hai baseline trên cùng tập ảnh thật để chọn cấu hình.

Trong `r046.jpg`, cụm xe ở mép trái chuyển sang mép phải sau lật ngang và các box car dịch theo cụm xe. Ở ô mosaic mang tên `train-s-01-0030.jpg`, người áo đỏ vẫn nằm trong box person và dãy xe nhỏ ở mảnh đường thật bên cạnh có các box car riêng. Đường ghép làm cảnh tối và cảnh sáng đổi đột ngột, đồng thời cắt ngang bố cục mặt đường. [Batch gốc](results/mix100_batch.jpg) · [Batch lật ngang](results/mix100_flip_batch.jpg) · [Batch mosaic](results/mix100_mosaic_batch.jpg)

## 4. Kết quả và kết luận

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 48.8 | 62.0 | 35.6 | 51.2 | 72.4 | 91.9 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 38.5 | 42.1 | 34.9 | 30.9 | 80.9 | 97.2 |
| mix100_mosaic | 30+100+0 | 400 | 480 | 10 | 59.6 | 67.2 | 52.0 | 56.1 | 71.1 | 99.6 |
| mix100_flip | 30+100+0 | 400 | 480 | 10 | 58.4 | 66.5 | 50.2 | 56.9 | 72.9 | 96.2 |
| mix100 | 30+100+0 | 400 | 480 | 10 | 57.2 | 65.7 | 48.8 | 53.7 | 75.0 | 99.8 |
| mix200 | 30+200+0 | 400 | 480 | 10 | 50.2 | 65.3 | 35.2 | 53.7 | 78.6 | 99.5 |

Chọn **`mix100_mosaic`** theo AP50 trên ảnh thật. Lượt này đạt **59.6** AP50, chênh **+10.8 điểm** so với `real_only`. AP50 car đạt **67.2** (+5.2 điểm) và AP50 person đạt **52.0** (+16.4 điểm) so với baseline thật.

Sáu cấu hình được so và chọn trên cùng 24 ảnh thật, nên điểm của cấu hình đứng đầu có thể phản ánh đặc điểm riêng của bộ ảnh này. Tập đánh giá có 23 box person và 100 box car. Một vài dự đoán person có thể ảnh hưởng đáng kể đến thứ hạng. Kết quả mới dùng seed 0 và cần được kiểm lại trên một bộ ảnh thật độc lập trước khi áp dụng cấu hình sang bối cảnh khác.
