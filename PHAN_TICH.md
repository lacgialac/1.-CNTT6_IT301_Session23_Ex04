# Phân tích lỗi: công cụ đọc tỉ lệ khi n gấp đôi

## 1. Tính tay ratios của bảng quét tuần tự

| Dòng | Mã hiện tại (phép chia, kết quả) | Theo đặc tả (phép chia, kết quả) |
|---|---|---|
| 2.000 | 0.041 / 0.020 = 2.05 | 0.041 / 0.020 = 2.05 |
| 4.000 | 0.080 / 0.020 = 4.00 | 0.080 / 0.041 ≈ 1.95 |
| 8.000 | 0.163 / 0.020 = 8.15 | 0.163 / 0.080 ≈ 2.04 |

Dòng 4.000 và 8.000 chia sai. Dòng 2.000 đúng vì dòng ngay trước của nó cũng là dòng đầu.

## 2. Vì sao tỉ lệ tăng dần 2, 4, 8

Mã hiện tại luôn chia cho `rows[0][1]`, tức thời gian ở n = 1.000. Ba tỉ lệ thật ra so 2.000 với 1.000, 4.000 với 1.000, 8.000 với 1.000. Kích thước lớn gấp 2, 4, 8 lần, nên với hàm O(n) thời gian cũng gấp khoảng 2, 4, 8 lần.

## 3. Lỗi thứ tự hai ngưỡng trong guess

Với `guess(1.0)`, câu `if ratio < 3` được xét trước. Vì 1.0 < 3 là đúng nên hàm trả về ngay `"O(n) hoặc O(n log n)"`.

Mọi số nhỏ hơn 1.5 cũng nhỏ hơn 3, nên đã bị nhánh đầu bắt hết. Nhánh `ratio < 1.5` không bao giờ chạy tới. Cách sửa là xét `< 1.5` trước, rồi mới xét `< 3`.

## 4. Bảng một dòng

`range(1, 1)` rỗng nên `ratios` trả `[]`. Lỗi phát sinh ở biểu thức `values[-1]` trong `verdict`, vì list rỗng không có phần tử cuối.

Sau khi sửa, `verdict` kiểm tra list rỗng và trả `"chưa đủ số đo (cần ít nhất 2 kích thước)"`.

## 5. Bảng so từng cặp

Kết luận không đổi, vẫn là O(n²). Tỉ lệ đổi từ [4.0, 16.4, 66.1] thành [4.0, 4.1, 4.0].

Lỗi không lộ ra ở dòng kết luận vì tỉ lệ cuối sai (66.1) và tỉ lệ cuối đúng (4.0) đều từ 3 trở lên. Chỉ nhìn kết luận thì không phát hiện được, phải nhìn cả các tỉ lệ.

## 6. Vì sao nhận định theo tỉ lệ cuối

Tỉ lệ cuối đo ở kích thước lớn nhất. Ở đó chi phí cố định và nhiễu khi đo chiếm phần nhỏ hơn, nên tỉ lệ phản ánh đúng hơn tốc độ tăng của thuật toán.

Ví dụ bảng `[(1, 1.0), (2, 4.4), (4, 8.6)]` có tỉ lệ [4.4, 2.0]. Theo tỉ lệ đầu là O(n²), theo tỉ lệ cuối là O(n) hoặc O(n log n).

## 7. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `[]` | chưa đủ số đo (cần ít nhất 2 kích thước) | chưa đủ số đo (cần ít nhất 2 kích thước) |
| `[(1000, 0.5)]` | chưa đủ số đo (cần ít nhất 2 kích thước) | chưa đủ số đo (cần ít nhất 2 kích thước) |
| `[(1000, 2.0), (2000, 3.0)]` | tỉ lệ [1.5] → O(n) hoặc O(n log n) | tỉ lệ [1.5] → O(n) hoặc O(n log n) |
| `[(1000, 1.0), (2000, 3.0)]` | tỉ lệ [3.0] → O(n²) | tỉ lệ [3.0] → O(n²) |
| `[(1000, 2.0), (2000, 1.0)]` | tỉ lệ [0.5] → O(1) hoặc O(log n) | tỉ lệ [0.5] → O(1) hoặc O(log n) |
