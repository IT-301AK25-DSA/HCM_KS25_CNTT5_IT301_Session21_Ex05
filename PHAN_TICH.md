# Phân tích lỗi: đối soát hai khoản đặt cọc

## 1. Chạy tay mã hiện tại (khoản chuyển 700)

Với `amounts = [900, 350, 1250, 600, 350, 800]`, mã hiện tại thêm `amounts[j]` vào `seen` **trước** khi tra `need in seen`.

| j | amounts[j] | seen lúc tra | need | Có trong seen? |
|---|---|---|---|---|
| 0 | 900 | `[900]` | `700 - 900 = -200` | Không |
| 1 | 350 | `[900, 350]` | `700 - 350 = 350` | Có, tại vị trí 1 -> trả về `((1, 1), 2)` và dừng |

Hàm dừng ngay ở `j = 1` nên không xét các phần tử sau.

## 2. Lỗi ghép một đơn với chính nó

Dòng `seen.append(amounts[j])` đặt trước bước tra `need in seen` làm đơn đang xét đã nằm trong `seen`. Khi `need == amounts[j]` (tức `amounts[j]` bằng nửa khoản chuyển), hàm tìm thấy chính đơn đó và trả về `(j, j)`. Ví dụ khoản 1800 với đơn 900 ở `j = 0` trả về `(0, 0)`.

Lỗi này trái với bước B4/B5 của giải thuật: phải tra `need` trong `seen` trước (lúc đó `seen` chỉ chứa các đơn đứng trước), rồi mới ghi đơn hiện tại vào `seen`.

Khoản 1500 và 1600 không lộ lỗi vì:

- 1500 không có đơn nào bằng nửa khoản chuyển (750), nên không thể tự ghép với chính nó.
- 1600 có đơn 800 bằng nửa khoản chuyển ở vị trí 5, nhưng đến `j = 2` hàm đã tìm thấy cặp hợp lệ 350 + 1250 (đơn 1 và 2) và trả về trước khi xét tới vị trí 5.

## 3. Vì sao một vòng lặp mà vẫn O(n²)

`need in seen` trên `list` phải dò lần lượt từng phần tử của `seen` (và `seen.index(need)` cũng dò như vậy). Với sổ 60.000 đơn không có cặp nào khớp, ở vòng `j`, `seen` dài `j + 1` phần tử (do mã cũ thêm phần tử hiện tại trước khi tra), nên lần tra tốn tới `j + 1` phép so. Tổng số phép so xấp xỉ:

`1 + 2 + ... + 60.000 = 60.000 × 60.001 / 2 = 1.800.030.000` (khoảng 1,8 tỷ phép so).

Hàm chỉ có một vòng `for` chạy `n` lần, nhưng bên trong mỗi lần là thao tác tra trên `list` tốn O(n), nên tổng thời gian là O(n²), không phải O(n).

## 4. Ghi gì vào từ điển

Cần trả về vị trí `(i, j)` trong sổ gốc để kế toán đánh dấu đúng đơn đã thu, nên từ điển phải lưu `số tiền -> vị trí` (`seen[amounts[j]] = j`). Nếu chỉ lưu số tiền thì biết `need` đã xuất hiện nhưng không biết nó ở vị trí nào, nhất là khi có nhiều đơn cùng số tiền. Ngoài ra tra trong từ điển trung bình O(1), nhanh hơn dò trong list.

## 5. Chạy tay sau khi sửa (khoản chuyển 700)

Sau khi sửa, thứ tự mỗi vòng là: tính `need`, tra `need in seen`, nếu chưa có mới ghi `seen[amounts[j]] = j`.

| j | amounts[j] | need | seen trước khi tra | Kết quả |
|---|---|---|---|---|
| 0 | 900 | `-200` | `{}` | Không có -> `seen = {900: 0}` |
| 1 | 350 | `350` | `{900: 0}` | Không có -> `seen = {900: 0, 350: 1}` |
| 2 | 1250 | `-550` | `{900: 0, 350: 1}` | Không có -> thêm `1250: 2` |
| 3 | 600 | `100` | `{900: 0, 350: 1, 1250: 2}` | Không có -> thêm `600: 3` |
| 4 | 350 | `350` | `{900: 0, 350: 1, 1250: 2, 600: 3}` | Có `seen[350] = 1` -> trả về `((1, 4), 5)` và dừng |

Hàm dừng ở `j = 4` và trả về `((1, 4), 5)`.

## 6. Sổ có nhiều đơn cùng số tiền

Với hai đơn 350 ở vị trí 1 và 4: khi `j = 4`, trước lúc tra thì `seen[350]` đang là `1` (vị trí gặp đầu tiên). Hàm tra thấy `need = 350` nên trả về `(1, 4)` luôn, không ghi đè.

Nếu sổ có ba đơn 350 ở các vị trí 1, 4, 7 thì đến `j = 4` hàm đã trả về cặp `(1, 4)` và dừng, không xét tới đơn thứ ba. Nói chung hàm trả về cặp hai vị trí đầu tiên gặp nhau (ví dụ `(1, 4)`), vì `seen` chỉ lưu vị trí đầu tiên của mỗi số tiền.

## 7. Độ phức tạp, so với hai con trỏ

Sau khi sửa, hàm duyệt sổ một lần; mỗi bước tra `need in seen` và ghi `seen[amounts[j]] = j` trung bình O(1) với từ điển.

- Thời gian: **O(n)** trung bình.
- Bộ nhớ phụ: **O(n)** cho từ điển `seen` (tối đa n phần tử).

Không dùng hai con trỏ vì hai con trỏ đòi hỏi sổ phải được xếp tăng dần trước (O(n log n)), việc xếp lại làm mất thứ tự ghi sổ ban đầu; muốn trả đúng vị trí gốc còn phải lưu thêm vị trí và xử lý các đơn trùng số tiền. Đề yêu cầu không xếp lại `amounts` và cần vị trí gốc, nên duyệt một lượt với từ điển vừa nhanh hơn (O(n) so với O(n log n)) vừa giữ được vị trí trong sổ.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| Sổ rỗng `[]`, chuyển 1500 | `(None, 0)` | `(None, 0)` |
| Một đơn `[900]`, chuyển 1500 | `(None, 1)` | `(None, 1)` |
| Hai đơn cùng số tiền `[350, 350]`, chuyển 700 | `((0, 1), 2)` | `((0, 1), 2)` |
| Chuyển bằng hai lần một đơn duy nhất `[900]`, chuyển 1800 | `(None, 1)` (không ghép đơn với chính nó) | `(None, 1)` |
| Không có cặp `[900, 350, 1250]`, chuyển 500 | `(None, 3)` | `(None, 3)` |
