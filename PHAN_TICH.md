# Bài 02 — Phân tích sổ tài xế

## 1. Input và output

Các mã được chuẩn hóa bằng cách bỏ khoảng trắng ở hai đầu và đổi sang chữ hoa. Những phương thức nhận mã giả định đầu vào là chuỗi.

| Hàm/phương thức | Input | Kết quả |
|---|---|---|
| `normalize(code)` | Chuỗi mã | Trả chuỗi đã bỏ khoảng trắng hai đầu và viết hoa, ví dụ `" tx1002 "` thành `"TX1002"` |
| `is_valid_code(code)` | Chuỗi đã chuẩn hóa | `True` nếu có dạng `TX` + 4 hoặc 5 chữ số ASCII; ngược lại `False` |
| `register(code, name)` | Mã chuỗi, tên chuỗi | Mã mới hợp lệ: `Đã đăng ký TX1001: Nguyễn Văn An`; sai dạng: `Mã không hợp lệ: TX12A4`; đã đăng ký: `Mã đã tồn tại: TX1001`. Mã in trong thông báo luôn đã chuẩn hóa; tên cũ không bị thay thế |
| `set_status(code, status)` | Mã chuỗi, trạng thái chuỗi | Trạng thái hợp lệ và có tài xế: `TX1001: Sẵn sàng`; trạng thái sai: `Trạng thái không hợp lệ: Bay`; mã không có trong sổ: `Không có tài xế TX9999`. Trạng thái được kiểm tra trước khi tra mã |
| `lookup(code)` | Mã chuỗi | Có tài xế: `TX1002 | Trần Thị Bình | Đang chở khách`; không có: `Không có tài xế TX7777` |
| `count_available()` | Không có | Trả số nguyên là số tài xế đang `Sẵn sàng`; không duyệt bảng |

`register`, `set_status` và `lookup` đều chuẩn hóa mã trước khi kiểm tra hoặc tra cứu. Vì thế `" tx1002 "`, `"Tx1002"` và `"TX1002"` cùng trỏ tới một bản ghi. Hàm kiểm tra định dạng chỉ chấp nhận chữ số ASCII; các mã `""`, `TX`, `TX123`, `TX123456`, `TX12a4`, `AB1234` đều không hợp lệ.

## 2. Cấu trúc lưu trữ và bộ đếm

Mỗi khóa trong `HashTable` là mã tài xế chuẩn hóa. Giá trị là một list `[tên, trạng_thái]`, ví dụ `["Nguyễn Văn An", "Nghỉ"]`. `HashTable.get()` trả về đúng list đang được lưu; `set_status` có thể cập nhật phần tử trạng thái tại chỗ, không cần gọi `put` lại.

Hai mã trong ví dụ được đặt ở các bucket 4 và 5 khi bảng còn dung lượng 8:

```text
bucket 4: [["TX1001", ["Nguyễn Văn An", "Nghỉ"]]]
bucket 5: [["TX1002", ["Trần Thị Bình", "Nghỉ"]]]
```

Registry lưu thêm một số nguyên `_available_count`. Khi tài xế rời trạng thái `Sẵn sàng`, giảm bộ đếm; khi chuyển sang `Sẵn sàng`, tăng bộ đếm. Nếu trạng thái không đổi thì không sửa bộ đếm. Vì vậy lệnh đặt `Sẵn sàng` hai lần không đếm trùng.

## 3. Chạy tay sáu lệnh đổi trạng thái

Trạng thái ban đầu sau khi đăng ký: TX1001 = `Nghỉ`, TX1002 = `Nghỉ`, bộ đếm = 0.

| Lệnh | Kết quả | TX1001 | TX1002 | Bộ đếm |
|---|---|---|---|---:|
| `set_status("TX1001", "Sẵn sàng")` | `TX1001: Sẵn sàng` | Sẵn sàng | Nghỉ | 1 |
| `set_status("tx1002", "Sẵn sàng")` | `TX1002: Sẵn sàng` | Sẵn sàng | Sẵn sàng | 2 |
| `set_status("TX1002", "Đang chở khách")` | `TX1002: Đang chở khách` | Sẵn sàng | Đang chở khách | 1 |
| `set_status("TX1001", "Sẵn sàng")` | `TX1001: Sẵn sàng` | Sẵn sàng | Đang chở khách | 1 |
| `set_status("TX9999", "Nghỉ")` | `Không có tài xế TX9999` | Sẵn sàng | Đang chở khách | 1 |
| `set_status("TX1001", "Bay")` | `Trạng thái không hợp lệ: Bay` | Sẵn sàng | Đang chở khách | 1 |

Nếu `count_available()` duyệt sổ, một lần gọi phải xét đến 100.000 bản ghi. Gọi 100.000 lần sẽ tốn tối đa khoảng **10.000.000.000 lượt kiểm tra trạng thái**. Bộ đếm lưu sẵn trả lời trong O(1).

## 4. Tra mã trùng và chuẩn hóa

`register` chuẩn hóa và kiểm tra định dạng trước, sau đó gọi `HashTable.get(normalized_code)`. Giá trị `None` nghĩa là mã chưa có; list thông tin nghĩa là đã đăng ký. Với hàm băm phân bố hợp lý và hệ số tải tối đa 0,75, tra cứu trung bình O(1). Chuẩn hóa trước tra cứu bảo đảm các kiểu viết khác nhau không tạo nhiều bản ghi cho cùng một tài xế.

Không dùng `dict` hay `set` Python để lưu sổ. Tài xế được lưu trong `HashTable` có sẵn; bộ đếm là một thuộc tính số nguyên.

## 5. Bộ dữ liệu kiểm thử và kết quả

| # | Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---:|---|---|---|
| 1 | Đăng ký `" tx1002 "` tên Bình, rồi tra `"Tx1002"` | Đăng ký thành `TX1002`; tra về `TX1002 | Bình | Nghỉ` | Đúng như mong đợi |
| 2 | Đăng ký TX1001 tên An, đăng ký lại `"tx1001"` tên Cường | Từ chối với `Mã đã tồn tại: TX1001`; tên An được giữ | Đúng như mong đợi |
| 3 | Đăng ký lần lượt `""`, `TX`, `TX123`, `TX123456`, `TX12a4`, `AB1234` | Mỗi mã trả `Mã không hợp lệ: <mã đã chuẩn hóa>` | Cả 6 mã đều bị từ chối đúng |
| 4 | Đặt TX1001 sẵn sàng hai lần; đặt TX1002 sẵn sàng rồi đang chở khách; thử mã không tồn tại và trạng thái `Bay` | Bộ đếm lần lượt 1, 1, 2, 1; các lệnh bị từ chối không đổi bộ đếm | Bộ đếm thực tế lần lượt 1, 1, 2, 1; lỗi trả thông báo đúng |
| 5 | `set_status("TX9999", "Bay")` | Báo trạng thái không hợp lệ trước, không tra cứu mã | `Trạng thái không hợp lệ: Bay` |
| 6 | Đăng ký 100.000 mã, đặt trạng thái sẵn sàng cho một nửa, gọi `count_available()` 100.000 lần | Bộ đếm 50.000; tổng các lần đọc là 5.000.000.000; hoàn tất dưới 3 giây | Test `test_100000_tai_xe` đạt trong 1,08 giây; bộ đếm và tổng đúng |

Ngoài các trường hợp trên, `python so_tai_xe.py` đã in đúng kịch bản yêu cầu:

```text
Đã đăng ký TX1001: Nguyễn Văn An
Đã đăng ký TX1002: Trần Thị Bình
Mã đã tồn tại: TX1001
Mã không hợp lệ: TX12A4
TX1001: Sẵn sàng
TX1002: Sẵn sàng
TX1002: Đang chở khách
TX1001: Sẵn sàng
Không có tài xế TX9999
Trạng thái không hợp lệ: Bay
TX1002 | Trần Thị Bình | Đang chở khách / Không có tài xế TX7777
Đang sẵn sàng: 1
```

## 6. Độ phức tạp

Gọi `n` là số tài xế, `m` là số bucket, `L` là độ dài mã. Với hàm băm phân bố tương đối đều, độ dài chuỗi bucket trung bình được giữ nhỏ nhờ tự mở rộng. Các thao tác `get`/`put` trung bình O(1) theo số bản ghi, ngoài chi phí duyệt và tạo chuỗi mã O(L). Va chạm dồn vào một bucket có thể làm tra cứu xấu nhất O(n).

| Hàm/phương thức | Thời gian | Bộ nhớ phụ | Lý do |
|---|---|---|---|
| `normalize` | O(L) | O(L) | Tạo chuỗi đã bỏ khoảng trắng và viết hoa |
| `is_valid_code` | O(L) | O(1) | Kiểm tra tiền tố, độ dài và từng chữ số |
| `HashTable._index` | O(L) | O(1) | Tính hàm băm từ các ký tự |
| `HashTable.get` | Trung bình O(1) + O(L), xấu nhất O(n) | O(1) | Tính bucket rồi so sánh khóa trong bucket |
| `HashTable.put` | Trung bình khấu hao O(1) + O(L), xấu nhất O(n) | O(1) ngoài lúc mở rộng | Chèn/cập nhật; một lần mở rộng tốn O(n + m) |
| `HashTable._resize` | O(n + m) | O(n + m) tạm thời cho bucket mới | Tạo mảng bucket lớn hơn và phân phối lại tham chiếu |
| `HashTable.size`, `load_factor` | O(1) | O(1) | Đọc thuộc tính đã lưu |
| `register` | Trung bình khấu hao O(1) + O(L), xấu nhất O(n + L) | O(1) cho bản ghi mới, không tính chuỗi đầu vào | Chuẩn hóa, xác thực, tra cứu rồi chèn |
| `set_status` | Trung bình O(1) + O(L), xấu nhất O(n + L) | O(1) | Tra một mã rồi sửa list và bộ đếm |
| `lookup` | Trung bình O(1) + O(L + tên), xấu nhất O(n + L + tên) | O(L + tên) cho chuỗi kết quả | Tra một mã và tạo thông báo |
| `count_available` | O(1) | O(1) | Trả về bộ đếm, không duyệt bảng |
