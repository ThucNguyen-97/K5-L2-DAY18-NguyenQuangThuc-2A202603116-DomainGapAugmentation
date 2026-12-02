# Báo cáo Day 18

Mã số: 2A202603116  
Link fork GitHub: https://github.com/ThucNguyen-97/K5-L2-DAY18-NguyenQuangThuc-2A202603116-DomainGapAugmentation  
Nơi train và thiết bị: Google Colab, GPU CUDA device 0.

## 1. Dữ liệu và rà nhãn

Bộ test gồm 24 ảnh thật, sau khi rà có 85 box `car` và 25 box `person`; so với nhãn gán sẵn, giữ 105 box, chỉnh 1 box, thêm 4 box và xóa 37 box. Bộ train gồm 30 ảnh thật với 133 box `car` và 15 box `person`; giữ 143 box, chỉnh 0 box, thêm 5 box và xóa 34 box. Các lỗi thường gặp là box quá nhỏ, vật bị che hoặc gán `person` cho người đang đi xe. Khi xem các ảnh như `r028` và `r014`, tôi ưu tiên phần vật thể nhìn thấy; trường hợp khó nhất là xe nhỏ ở xa và bị che một phần nên phải cân nhắc không giữ box quá rộng.

## 2. Baseline và domain gap

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 48.2 | 72.0 | 24.4 | 87.6 |
| synth_only | 47.6 | 63.8 | 31.4 | 100.0 |

Domain gap (điểm AP50): 52.4

Ảnh synthetic đạt AP50 100.0 nhưng chỉ đạt 47.6 trên ảnh thật, tạo domain gap 52.4 điểm. Trong ảnh `r028`, mô hình bỏ sót một xe nhỏ ở phía xa bên trái đường. Xe có kích thước nhỏ và bị che một phần nên đặc trưng hình ảnh không rõ; bối cảnh, ánh sáng và mức độ che khuất của ảnh thật khác ảnh synthetic làm mô hình khó nhận diện hơn.

## 3. Quá trình thử nghiệm

Tôi giữ 30 ảnh thật làm phần nền và lọc ảnh synthetic từ 448 ảnh có sẵn bằng seed 0; các ảnh được chọn cố định theo seed để những lượt có thể so sánh công bằng. Ở `thu1`, tôi thêm 200 ảnh synthetic, đạt AP50 thật 58.5; kết quả cho thấy trộn synthetic giúp tăng điểm tổng so với `real_only`, nên tiếp tục kiểm tra số lượng ảnh. Ở `thu2`, tôi giảm còn 100 ảnh synthetic, đạt 57.7; điểm thấp hơn `thu1`, vì vậy 200 ảnh được giữ làm mức trộn chính.

Ở `thu3`, tôi giữ 200 ảnh synthetic và thêm lật ngang với `fliplr: 0.5`, đạt AP50 60.2. Điều này cho thấy augmentation đơn giản có ích, nhưng cần thử biến đổi nâng cao. Ở `thu4`, tôi giữ cùng dữ liệu và dùng Mosaic với xác suất 0.5, đạt AP50 64.4; ảnh sau biến đổi được kiểm tra qua `results/thu4_batch.jpg`, còn lỗi dự đoán xem trong `results/thu4_misses.jpg`. Vì `thu4` cho điểm cao nhất, tôi chọn cấu hình này.

## 4. Kết quả và kết luận

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 48.2 | 72.0 | 24.4 | 60.9 | 69.1 | 87.6 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 47.6 | 63.8 | 31.4 | 42.7 | 85.5 | 100.0 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 58.5 | 78.8 | 38.3 | 70.0 | 72.0 | 97.8 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 57.7 | 80.8 | 34.6 | 69.1 | 75.2 | 99.8 |
| thu3 | 30+200+0 | 400 | 480 | 10 | 60.2 | 76.6 | 43.8 | 65.5 | 77.4 | 100.0 |
| thu4 | 30+200+0 | 400 | 480 | 10 | 64.4 | 76.8 | 52.0 | 70.0 | 72.0 | 100.0 |

Cấu hình được chọn là `thu4`: 30 ảnh thật, 200 ảnh synthetic và Mosaic 0.5. So với `real_only`, AP50 trên ảnh thật tăng 16.2 điểm, từ 48.2 lên 64.4; AP50 `person` cũng tăng từ 24.4 lên 52.0. Giới hạn của kết luận là các cấu hình đều được chọn và đánh giá trên cùng 24 ảnh thật, nên kết quả có thể phụ thuộc vào tập nhỏ này và chưa đại diện hoàn toàn cho các bối cảnh ngoài dữ liệu kiểm tra.
