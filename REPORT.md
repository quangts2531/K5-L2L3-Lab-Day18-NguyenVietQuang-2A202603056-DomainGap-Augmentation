# Báo cáo Day 18

Giữ đúng bốn mục dưới đây. Mỗi mục cần ít nhất 80 ký tự văn xuôi. Bảng, tiêu đề và dòng gợi ý không được tính. Thay các dấu `…` ở chỗ cần điền.

Mã số: 2A202603056
Link fork GitHub: https://github.com/quangts2531/K5-L2L3-Lab-Day18-NguyenVietQuang-2A202603056-DomainGap-Augmentation
Nơi train và thiết bị (CPU/GPU): toàn bộ baseline và thu1–thu4 chạy bằng CLI trên local GPU 0 (GTX 1650). Notebook đã chỉnh cấu hình nhưng không dùng để chạy trên Colab.

## 1. Dữ liệu và rà nhãn

> Ghi số box giữ, chỉnh, thêm và xóa từ lệnh `labels`. Nêu lỗi gán nhãn và một trường hợp khó quyết định. Dẫn ít nhất hai tên ảnh.

Sau rà, tập test giữ 134 box, chỉnh 3, thêm 5, xóa 6; còn 110 car và 32 person. Tập train giữ 147 box, chỉnh 0, thêm 9, xóa 30; còn 142 car và 14 person. Ở `r028`, số box giảm từ 17 xuống 13 và hai box person bị bỏ; ở `r047`, hai box sát mép dưới trùm nắp capo xe camera nên được xóa. Trường hợp `r047` cần phân biệt xe trên đường với phần xe của camera.

## 2. Baseline và domain gap

> Lấy số liệu từ hàng `synth_only` trong `compare`. Điền AP50 synth trừ AP50 thật vào dòng dưới, làm tròn đến một chữ số thập phân. Dẫn tên ảnh có vật bị bỏ sót và nêu một khác biệt giữa ảnh thật với ảnh mô phỏng.

Domain gap (điểm AP50): 48.1

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 59.6 | 65.0 | 54.2 | 83.7 |
| synth_only | 51.9 | 52.5 | 51.2 | 100.0 |

`synth_only` đạt AP50 100.0 trên ảnh mô phỏng và 51.9 trên ảnh thật, tạo domain gap +48.1 điểm. Trong `r028`, mô hình bỏ sót 12 box chuẩn (10 car, 2 person), phần lớn là xe nhỏ ở xa. So với cảnh CARLA sáng và thoáng như `g001`, ảnh thật `r028` có cây, xe đỗ che khuất và nền đường tối hơn; đây có thể là một phần nguyên nhân của gap.

## 3. Quá trình thử nghiệm

> Với mỗi lượt, ghi giả thuyết, thay đổi, kết quả và quyết định cho lượt sau. Nêu cách lọc và số ảnh mô phỏng đã dùng. Dẫn ảnh để nhận xét vật thể và box sau biến đổi.

Không lọc synthetic và giữ seed 0; mỗi lượt dùng 30 ảnh thật. Giả thuyết ở `thu1` là thêm dữ liệu mô phỏng giúp mô hình học đa dạng cảnh giao thông: dùng 200 ảnh synthetic, không augmentation, đạt AP50 thật 66.6 (+7.0 so với `real_only`), nên lượt sau giảm synthetic còn 100 để so tác động số lượng. `thu2` đạt AP50 thật 64.6 (car 67.6, person 61.6), synth 98.1; giảm 2.0 điểm AP so với `thu1`, dù recall và precision cao hơn. `thu3` kiểm tra giả thuyết lật ngang giúp tăng đa dạng hướng xe bằng `fliplr=0.5`: AP50 thật lên 65.9 (+1.3 so với `thu2`), nhưng recall/precision giảm; ảnh batch cho thấy box đi theo vật thể sau lật. `thu4` kiểm tra mosaic 0.25 có giúp học vật thể ở nhiều tỉ lệ/ngữ cảnh không: AP50 thật 65.8, car 63.1, person 68.5, synth 100.0; batch cho thấy box vẫn phủ các vật thể trong ảnh ghép. Ảnh misses của các lượt vẫn còn box bỏ sót, nhất là vật thể nhỏ/xa hoặc bị che. Mosaic tăng AP person nhưng không vượt AP tổng của `thu1`, nên chọn `thu1` theo AP50 thật tổng thể.

## 4. Kết quả và kết luận

> Dán bảng từ `python scripts/lab.py compare`. Ghi cấu hình đã chọn, chênh lệch AP50 so với `real_only` và một giới hạn của việc chọn cấu hình trên cùng 24 ảnh thật.

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 59.6 | 65.0 | 54.2 | 57.0 | 77.1 | 83.7 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 51.9 | 52.5 | 51.2 | 32.4 | 97.9 | 100.0 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 66.6 | 68.2 | 64.9 | 60.6 | 81.9 | 100.0 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 64.6 | 67.6 | 61.6 | 62.7 | 84.0 | 98.1 |
| thu3 | 30+100+0 | 400 | 480 | 10 | 65.9 | 67.5 | 64.3 | 58.5 | 79.0 | 98.1 |
| thu4 | 30+100+0 | 400 | 480 | 10 | 65.8 | 63.1 | 68.5 | 59.9 | 76.6 | 100.0 |

Chọn `thu1` vì AP50 thật 66.6, cao nhất trong các lượt và hơn `real_only` 7.0 điểm. `thu4` có AP person cao nhất (68.5) nhưng AP car thấp hơn, nên AP tổng dừng ở 65.8. Giới hạn là cùng 24 ảnh thật được dùng để so nhiều cấu hình; tập nhỏ làm kết quả nhạy với mẫu và chưa thay thế đánh giá trên tập chấm riêng.
