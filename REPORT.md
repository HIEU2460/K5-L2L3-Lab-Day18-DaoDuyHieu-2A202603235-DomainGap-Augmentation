# Báo cáo Day 18

Mã số: 2A202603235
Link fork GitHub: https://github.com/HIEU2460/K5-L2L3-Lab-Day18-DaoDuyHieu-2A202603235-DomainGap-Augmentation.git
Nơi train và thiết bị (CPU/GPU): Máy cá nhân, NVIDIA GeForce RTX 4050 Laptop GPU

## 1. Dữ liệu và rà nhãn

Ở tập test, tôi giữ 138 box, chỉnh 0, thêm 1 và xóa 5; ở tập train, tôi giữ 148 box, chỉnh 0, thêm 0 và xóa 29. Nhãn sơ bộ bỏ sót một `person` nhỏ ở xa trong `r011.jpg`, còn nhiều box `car` ở đáy các ảnh train thực chất là phần ca-pô của xe gắn camera nên tôi xóa chúng. `r011.jpg` là trường hợp khó vì người chỉ rộng khoảng 9 pixel, gần ngưỡng bỏ qua vật thể nhỏ; trong `r032.jpg`, tôi cũng xóa một box xe chồng lên hai box lân cận vì đó là nhãn trùng, thừa.

## 2. Baseline và domain gap

Domain gap (điểm AP50): 64.1

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 51.9 | 61.0 | 42.8 | 86.8 |
| synth_only | 33.4 | 36.9 | 29.9 | 97.5 |

Với `synth_only`, AP50 synthetic đạt 97.5 nhưng AP50 thật chỉ đạt 33.4, tạo domain gap 64.1 điểm. Trong `r028.jpg`, model bỏ sót `person` vì vật thể ở xa và mờ. Ảnh thật có độ mờ, che khuất, nền và ánh sáng đa dạng hơn, trong khi vật thể ở ảnh mô phỏng thường rõ và đồng nhất hơn; vì vậy mô hình học từ synthetic không chuyển tốt hoàn toàn sang miền ảnh thật.

## 3. Quá trình thử nghiệm

Ở `thu1_mix200`, tôi thêm 200 ảnh synthetic vào 30 ảnh thật với giả thuyết dữ liệu mô phỏng sẽ tăng độ đa dạng; AP50 thật đạt 61.0, cao hơn `real_only` 9.1 điểm. Để kiểm tra lượng synthetic thấp hơn có hạn chế sự lấn át miền thật hay không, `thu2_mix100` chỉ giảm số ảnh synthetic xuống 100; AP50 đạt 56.0, thấp hơn lượt trước 5.0 điểm nhưng vẫn cao hơn baseline 4.1 điểm.

Từ `thu2_mix100`, `thu3_flip` giữ nguyên 100 ảnh synthetic và chỉ thêm `fliplr=0.5` để đo riêng augmentation đơn giản. AP50 tăng từ 56.0 lên 58.8 và AP50 person tăng từ 44.8 lên 51.0, nên tôi giữ phép lật ngang. `thu4_mosaic` chỉ thêm `mosaic=0.5`; AP50 thật đạt 64.5, với car 65.7 và person 63.4, là kết quả cao nhất trong các lượt thử.

Các ảnh synthetic được lấy theo `count` với seed 0, không dùng điều kiện `night`, `rain`, `fog` hoặc danh sách loại thủ công. Khi kiểm tra `results/thu3_flip_batch.jpg` và `results/thu4_mosaic_batch.jpg`, tôi thấy box vẫn bám đúng vật thể. Mosaic làm bố cục đa dạng hơn nhưng xe và người vẫn nhận biết được, nên tôi giữ cấu hình này làm kết quả cuối.

## 4. Kết quả và kết luận

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 51.9 | 61.0 | 42.8 | 49.6 | 76.7 | 86.8 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 33.4 | 36.9 | 29.9 | 27.3 | 82.6 | 97.5 |
| thu4_mosaic | 30+100+0 | 400 | 480 | 10 | 64.5 | 65.7 | 63.4 | 54.7 | 76.8 | 100.0 |
| thu1_mix200 | 30+200+0 | 400 | 480 | 10 | 61.0 | 63.9 | 58.0 | 51.8 | 80.9 | 99.8 |
| thu3_flip | 30+100+0 | 400 | 480 | 10 | 58.8 | 66.5 | 51.0 | 56.1 | 79.6 | 99.8 |
| thu2_mix100 | 30+100+0 | 400 | 480 | 10 | 56.0 | 67.2 | 44.8 | 53.2 | 85.1 | 99.8 |

Tôi chọn `thu4_mosaic` vì AP50 thật đạt 64.5, cao hơn `real_only` 12.6 điểm; mức tăng lớn nhất đến từ person, từ 42.8 lên 63.4. Tuy nhiên, sáu cấu hình đều được so sánh và chọn trên cùng 24 ảnh thật, nên có nguy cơ thiên lệch lựa chọn đối với tập nhỏ này. Cần một tập chấm độc lập hoặc chạy nhiều seed để xác nhận khả năng tổng quát của cấu hình đã chọn.
