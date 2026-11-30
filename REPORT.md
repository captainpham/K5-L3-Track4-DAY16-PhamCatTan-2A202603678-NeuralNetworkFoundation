# Báo cáo Day 16 · Buổi 1 Track 4

**Mã số:** 2A202603678   **Seed (in từ set_student):** 1613322262 (phiên 351b05ab)

## 0. Kết quả
Accuracy val của bản nộp **91,96%** (train 100%) · Số lần chạy trong `runs.csv`: **22** (gồm 3 dòng `final`, xem mục 4).
Cấu hình nộp: MLP 1 lớp ẩn 128 ReLU, SGD lr 0.01 + momentum 0.9, batch 128, 10 epoch, chuẩn hoá đầu vào, **dropout 0.3**.

## 1. Vì sao bản khởi điểm (thí nghiệm A) học kém?
- A đạt val 45,3% / train 51,8%, khoảng cách chỉ 6,4 điểm và loss **vẫn đang giảm** ở epoch 10, nên đây là **underfit**. Gradient ổn (tỉ số lớp đầu/lớp cuối 0,84).
- **Loss bước 0 = 3,77 ≈ ln 43 = 3,76**: lúc khởi tạo mạng đoán đều cho 43 lớp. Điều này **loại trừ** lỗi nhãn, lỗi hàm loss và khởi tạo quá lớn.
- **Overfit một batch (16 ảnh, 200 bước)**: cấu hình A chỉ đưa loss từ 3,80 về 2,00 (không học thuộc nổi 16 ảnh). Thêm `normalize` thì loss về **0,018**. Vậy code huấn luyện đúng, vấn đề nằm ở **thang đo đầu vào**.
- **`feature_stats`**: HOG có mean 0,02–0,32, std 0,05–0,21; màu có mean 0,27–0,39. Mọi cột đều dương, std nhỏ và lệch thang giữa các cột, nên với cùng một lr có hướng đi nhanh, có hướng đi rất chậm.
- **B so với A**: chỉ bật chuẩn hoá (mean/std tính **trên train**, để tránh rò rỉ thông tin từ val/test), val tăng từ 45,3 lên **88,7%**.

## 2. Bảng thí nghiệm (mỗi lần chỉ đổi một thứ)
| Mã | Lượt tham chiếu | Tham số thay đổi | Dự đoán val (%) | Kết quả val (%) | Hiện tượng | Vì sao |
|---|---|---|---|---|---|---|
| A | Khởi điểm | – | 45 | 45,3 | underfit | đầu vào lệch thang, SGD không momentum, chưa học xong |
| B | A | normalize = True | 70 | 88,7 | ổn | thang đo đồng đều nên lr 0.01 hợp với mọi cột |
| C | B | momentum 0.9 | 90 | 90,9 | ổn (train 100) | bước hiệu dụng ≈ lr/(1−0.9) = 10×, train chạm trần |
| D | C | lr 1e-3 | 88 | 88,5 | ổn | bước hiệu dụng ≈ 0,01 = B, nên kết quả gần như trùng B |
| D | C | lr 1e-4 | 88* | 51,2 | underfit | bước quá nhỏ, 10 epoch không đủ |
| D | C | lr 0.5 | 88* | 12,6 | **phân kỳ** | bước hiệu dụng ≈ 5, gradient nổ tới 3,6·10¹⁸ |
| E | C | optimizer adam | 90 | 85,3 | ổn, kém hơn C | lr 0.01 quá lớn với Adam (thường dùng ~1e-3) |
| F | C | batch 1024 | 90 | 88,9 | ổn | ít bước cập nhật hơn 8 lần trong 10 epoch |
| F-lr | F | lr 0.03 | 90 | 90,1 | ổn | tăng lr bù cho số bước ít |
| G | C | hidden (512, 256) | 90 | 91,1 | ổn (gap 8,9) | mạng to hơn, train vẫn 100 |
| H | G | epochs 30 | 90 | 91,3 | ổn | thêm epoch giúp rất ít, train đã 100 |
| M | C | 6×256, relu | 90,9* | 82,4 | **overfit** (gap 16,4) | mạng ~0,8 triệu tham số học thuộc train |
| M | C | 6×256, sigmoid | 90,9* | 5,4 | **gradient biến mất** | tỉ số lớp đầu/lớp cuối 6,3·10⁻⁵, chỉ đoán lớp đông nhất |
| M | C | 6×256, tanh | 90,9* | 86,6 | overfit (gap 13,4) | đạo hàm tối đa 1 nên học được, nhưng mạng quá to |
| I | C | dropout 0.3 | 90 | **92,0** | ổn (gap 8,0) | tắt ngẫu nhiên nơ-ron nên khó học thuộc, gap giảm |
| J | C | weight decay 5e-4 | 90 | 90,9 | ổn | quá nhẹ, không đổi so với C |
| K | C | scheduler cosine | 90 | 90,8 | ổn | không đổi so với C |
| L | C | input_noise 0.1 | 90 | 90,8 | ổn | không đổi so với C |
| X | I | dropout 0.5 | 92 | 91,7 | ổn (gap 8,3) | ngang I, chênh nằm trong nhiễu seed |

\* Dự đoán bị sao chép từ ô trước, không phải dự đoán thật (xem mục 4).

**Kết luận chính:**
1. Chuẩn hoá là thay đổi lớn nhất (+43 điểm).
2. Momentum 0.9 tác động gần giống nhân lr lên 10 lần (D-1e-3 ≈ B).
3. Đường val theo lr có dạng ∩: quá nhỏ thì underfit, quá lớn thì phân kỳ.
4. Từ C trở đi train đã 100%, nên chỉ những kỹ thuật **thu hẹp khoảng cách** (dropout) mới nâng được val. Mạng sâu hơn còn làm val kém đi (overfit).

### 2b. Ba hình đã chọn để trình chiếu
1. **Underfit: `compare(A, B, C)`.** A dừng ở 45% khi đường cong vẫn đang đi lên. Nguyên nhân là đầu vào lệch thang và không có momentum. Sửa bằng chuẩn hoá (88,7%) rồi thêm momentum (90,9%).
2. **Overfit: M-relu (6×256).** Train 98,8% nhưng val chỉ 82,4% (gap 16,4) vì mạng quá to so với dữ liệu. Sửa bằng mạng nhỏ hơn và dropout (I: gap 8,0).
3. **Phân kỳ: `gradients` của D lr = 0.5.** Gradient tăng theo cấp số nhân tới 10¹⁸ và loss thành NaN. Sửa bằng cách giảm lr 10–50 lần. Hình phụ: M-sigmoid với gradient xếp bậc thang, lớp đầu chỉ còn ~10⁻⁴.

## 3. Cấu hình cuối
- **1 lớp ẩn 128, ReLU:** mạng sâu và to hơn (G, M) không tăng val mà còn overfit hơn. ReLU tránh được gradient biến mất.
- **SGD, lr 0.01, momentum 0.9:** tốt nhất trong lần quét lr. Adam với cùng lr kém hơn (85,3).
- **batch 128, 10 epoch:** batch 1024 kém hơn nếu không chỉnh lại lr; 30 epoch chỉ thêm khoảng 0,2 điểm.
- **normalize:** bắt buộc (mục 1).
- **dropout 0.3:** kỹ thuật duy nhất thu hẹp khoảng cách train–val (9,1 xuống 8,0).

**3 lần tốt nhất:** I 91,96 · X 91,71 · H 91,27. **3 lần tệ nhất:** M-sigmoid 5,43 · D lr 0.5 12,61 · A 45,32.

**Lớp yếu** (F1 theo lớp, macro-F1 88,7%): *Roundabout mandatory* (recall 0,07) bị nhầm sang *End of no passing (>3,5 t)*; *Go straight or left* bị nhầm sang *Ahead only* 24/30 ảnh, vì hai biển cùng tròn xanh và chỉ khác nhánh mũi tên nhỏ mà HOG 4×4 không phân biệt được. Các lớp này ít dữ liệu (120–210 ảnh train so với trung vị 360), và val chỉ có một biển vật lý (30 ảnh) cho mỗi lớp. Biển STOP đạt recall 1,00.

## 4. Điều tôi KHÔNG chắc
- **Nhiễu theo seed:** cùng cấu hình I, 3 seed cho **91,11 → 92,30** (chênh 1,19 điểm). Vì vậy các khác biệt dưới khoảng 1 điểm (I so với X, C so với J/K/L, G so với H) **chưa thể khẳng định** là do cấu hình. Ngay cả mức +1 điểm của dropout cũng chỉ vừa bằng độ nhiễu.
- **Giới hạn của val:** mỗi lớp hiếm chỉ có một biển vật lý trong val, nên accuracy theo lớp rất dao động. Điểm thật được tính trên test.
- **Quá trình ghi nhật ký:** phần lớn các lượt tôi **quên ghi lý do** trong `L.predict`. Ở D (1e-4, 0.5) và M (sigmoid, tanh) tôi **sao chép GUESS** từ ô trước, nên các dự đoán đó không phản ánh suy nghĩ thật; nếu dùng lập luận bước hiệu dụng, tôi đã đoán khoảng 50% cho lr 1e-4 và gần mức đoán bừa cho lr 0.5. Hai dòng `final` đầu tiên chạy nhầm cấu hình C vì quên đổi `rC` thành `rI`; dòng `final` cuối cùng (val 91,96) mới là bản nộp.
- **Bất ngờ lớn nhất:** B. Tôi đoán 70 nhưng được 88,7, vì đã đánh giá thấp mức độ thang đo đầu vào làm SGD chậm lại.
- **Điều chưa thử:** label smoothing, AdamW với lr đã dò riêng, kết hợp dropout với weight decay mạnh hơn.

## 5. Nếu có thêm 30 phút, tôi sẽ thử gì và dự đoán kết quả
1. **I + weight decay 1e-3** (mạnh hơn J): dự đoán val khoảng 92%, khoảng cách giảm thêm 0,5–1 điểm.
2. **Adam lr 1e-3 (mốc E)**: dự đoán khoảng 91%, ngang SGD+momentum khi lr đã được dò đúng.
3. **Chạy xổ số 3 seed cho C và I**, rồi so sánh khoảng dao động để biết dropout có thật sự tốt hơn hay chỉ do nhiễu.
