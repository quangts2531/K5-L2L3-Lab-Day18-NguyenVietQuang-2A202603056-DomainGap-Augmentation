# Kế hoạch và tiến độ Lab Day 18 — Domain Gap & Augmentation

## Mục tiêu

Rà nhãn ảnh thật, đo hai baseline, chạy ít nhất bốn thí nghiệm trộn dữ liệu/augmentation, phân tích domain gap, hoàn thiện báo cáo và nộp fork theo hướng dẫn L2.

## Tiến độ hiện tại

| Bước | Trạng thái | Kết quả và bằng chứng | Việc còn lại |
|---|---|---|---|
| 1. Repo và môi trường | Đã clone; người học xác nhận đã đổi tên fork | `day18.ipynb` đã được cấu hình và toàn bộ lượt chạy local, GPU 0 GTX 1650. Repo đích theo mẫu L2 là `K5-L2-DAY18-NguyenVietQuang-2A202603056-DomainGapAugmentation`. | Cần cập nhật `origin` local, xác minh repo public; GitHub CLI chưa đăng nhập. |
| 2. Nhãn ảnh thật | Lệnh kiểm nhãn đạt | Có `results/test_labels.xml`, `results/train_labels.xml`; `python scripts/lab.py labels` chạy thành công. Test: 110 car, 32 person; giữ 134, chỉnh 3, thêm 5, xóa 6. Train: 142 car, 14 person; giữ 147, chỉnh 0, thêm 9, xóa 30. | Người học cần tự xem lại contact sheet và xác nhận nội dung/nhận xét theo quy tắc bài cá nhân trong `RULES.md`. |
| 3. Baseline và domain gap | Hoàn thành | `real_only`: AP50 thật 59.6, car 65.0, person 54.2, recall 57.0, precision 77.1, synth 83.7. `synth_only`: AP50 thật 51.9, car 52.5, person 51.2, recall 32.4, precision 97.9, synth 100.0. Gap = 48.1 điểm. Người học xác nhận cả hai baseline chạy local và duyệt mô tả khác biệt ảnh thật/CARLA trong báo cáo. | Không còn xác nhận runtime/quan sát này cần làm. |
| 4. Thí nghiệm | Hoàn thành 4/4 | Đã chạy `thu1`–`thu4` trên local GTX 1650, seed 0; kết quả và ảnh batch/misses có trong `results/`. | Không còn lượt train bắt buộc. |
| 5. Báo cáo | Có bản nháp đủ bốn mục | `REPORT.md` có số liệu, bảng compare, chọn `thu1`; `python scripts/lab.py check` đạt. Người học đã xác nhận mô tả khác biệt ảnh thật/CARLA và nơi chạy toàn bộ lượt là local. | Người học cần tự xác nhận các nhận xét trực quan còn lại và viết lại/duyệt câu chữ theo quy định “tự viết” trong `RULES.md`. |
| 6. Commit và nộp | Chưa hoàn thành | Chưa commit hoặc push thay đổi hiện tại. | Đổi tên repo theo mẫu L2, đăng nhập GitHub, dùng noreply, push, xác minh public và nộp URL lên LMS. |

## Các bước và checklist

### 1. Chuẩn bị repo và môi trường

- [x] Xác nhận Level L2, họ tên và MSSV: `NguyenVietQuang`, `2A202603056`.
- [x] Fork/clone repo cá nhân; `origin` hiện trỏ tới tài khoản `quangts2531`.
- [x] Điền URL fork hiện có vào ô cấu hình của `day18.ipynb`.
- [x] Chạy `python scripts/lab.py doctor` trong môi trường local: dữ liệu đủ, ultralytics 8.4.214, thiết bị train 0.
- [x] Người học xác nhận đã đổi tên repo thành `K5-L2-DAY18-NguyenVietQuang-2A202603056-DomainGapAugmentation` theo `SUBMISSION.md`.
- [ ] Đăng nhập GitHub và xác nhận repo ở chế độ public.
- [x] Người học xác nhận toàn bộ baseline và `thu1`–`thu4` chạy local trên máy; không cần chạy setup/doctor trong Colab.
- [ ] Mở các trang rà nhãn trong `offline/` từ bản clone nếu cần kiểm tra lại trên máy.

### 2. Rà nhãn ảnh thật

- [x] Có XML rà nhãn cho 24 ảnh `test_real` và 30 ảnh `real_train` tại `results/test_labels.xml`, `results/train_labels.xml`.
- [x] Chạy `python scripts/lab.py labels`; lệnh xuất contact sheet, dataset YOLO và thống kê nhãn.
- [x] Ghi lại số box: test giữ/chỉnh/thêm/xóa = 134/3/5/6; train = 147/0/9/30.
- [x] Người học xem `results/test_labels.jpg`, `results/train_labels.jpg` và tự xác nhận nhãn cuối cùng đúng. Nếu sửa XML, chạy lại `labels` và toàn bộ lượt train phụ thuộc vào nhãn đó.
- [x] Người học tự xác nhận các ví dụ/nhận xét trong mục 1 của `REPORT.md`; không dùng dự đoán model thay cho rà nhãn bằng mắt.

### 3. Baseline và domain gap

- [x] Giữ nguyên hai cấu hình baseline `experiments/real_only.json` và `experiments/synth_only.json`.
- [x] Có kết quả, dự đoán, ảnh batch/misses và dự đoán synth cho hai baseline.
- [x] Chạy `python scripts/lab.py compare`; domain gap synth-only là `100.0 − 51.9 = 48.1` điểm AP50.
- [x] Đã kiểm tra ảnh misses; `r028` có 12 box chuẩn bị bỏ sót (10 car, 2 person), phần lớn xe nhỏ/xa.
- [x] Người học xác nhận mô tả khác biệt giữa ảnh thật và ảnh CARLA trong báo cáo.
- [x] Xác nhận cả hai baseline và các thử nghiệm bổ sung đều chạy local; đã cập nhật dòng thiết bị trong `REPORT.md`.

### 4. Thí nghiệm

- [x] Tạo bốn cấu hình mới, không sửa cấu hình baseline; dùng seed 0, 400 iterations, imgsz 480, freeze 10.
- [x] `thu1`: 30 ảnh thật + 200 synth, không augmentation; AP50 thật 66.6.
- [x] `thu2`: 30 thật + 100 synth, không augmentation; AP50 thật 64.6.
- [x] `thu3`: như `thu2` và `fliplr=0.5`; AP50 thật 65.9.
- [x] `thu4`: như `thu3` và `mosaic=0.25`; AP50 thật 65.8.
- [x] Xem ảnh batch/misses của các lượt; không dùng augmentation offline.
- [x] Chạy lại `compare`. `thu1` cao nhất về AP50 thật; `thu4` cao nhất về AP50 person (68.5).
- [x] Chọn `thu1` theo AP50 tổng trên 24 ảnh thật; tăng 7.0 điểm so với `real_only`.
- [ ] Người học xác nhận các nhận xét hình ảnh và giới hạn cỡ mẫu trong mục 3–4 của báo cáo.

### 5. Báo cáo và tự kiểm

- [x] Điền bản nháp `REPORT.md` đủ bốn mục, các bảng baseline/thí nghiệm và domain gap.
- [x] Chạy `python scripts/lab.py check`: **Đạt kiểm tra**.
- [ ] Người học tự đọc và duyệt toàn bộ báo cáo; nội dung hiện là bản nháp do AI soạn từ file kết quả và cần người học tự viết lại/đưa ra nhận xét theo `RULES.md`. Kiểm tra đặc biệt ví dụ `r028`, `r047`, nơi chạy baseline và kết luận chọn mô hình.
- [ ] Nếu có sửa báo cáo/cấu hình/nhãn, chạy lại `compare` hoặc `check` phù hợp và đảm bảo số liệu khớp.

### 6. Đồng bộ và nộp

- [x] Kiểm tra `git status --short`, cập nhật staging cho `results/test_labels.xml` (đã hết trạng thái `AM`) và chuẩn bị 155 tệp kết quả/báo cáo/notebook/plan trong index. `git diff --cached --check` sạch; xác nhận không có `work/`, `*.pt`, ZIP hoặc `.idea/` trong staging. `.idea/` vẫn là tệp local chưa stage.
- [ ] Đặt email commit là GitHub noreply.
- [ ] Cập nhật `origin` local và link fork trong notebook/báo cáo theo tên repo mới; commit kết quả, push lên fork đã đổi tên và để public.
- [ ] Mở URL trong cửa sổ ẩn danh để xác nhận truy cập được.
- [ ] Dán URL fork vào mục Day 18 trên LMS trước hạn ghi trong `SUBMISSION.md`.

## Trạng thái cần người học tiếp tục

Các bước xử lý dữ liệu, baseline, bốn lượt train, bảng so sánh, kiểm tra tự động và chuẩn bị staging local đã xong. Phần còn lại cần quyền tài khoản hoặc xác nhận cá nhân: đổi tên/kiểm tra public/push GitHub; người học tự duyệt và hoàn thiện lời nhận xét trong báo cáo theo `RULES.md`; sau đó nộp link LMS. Hiện `gh auth status` trả về “You are not logged into any GitHub hosts”, nên chưa thể thực hiện thao tác tài khoản.
