# Phân tích lỗi: thứ tự gọi khách lên xe

## 1. Chạy tay mã hiện tại

Ký hiệu A = app, C = counter. Mỗi dòng ghi trạng thái sau vòng while; cặp so sánh lấy trước khi pop. Ban đầu A = [V512, V430, V601], C = [V108, V220, V305], result = [].

| Vòng | Cặp so sánh (A[0], C[0]) | A còn lại | C còn lại | result |
|---|---|---|---|---|
| 1 | (07:05,V512), (07:05,V108) | V512,V430,V601 | V220,V305 | V108 |
| 2 | (07:05,V512), (07:40,V220) | V430,V601 | V220,V305 | V108,V512 |
| 3 | (07:20,V430), (07:40,V220) | V601 | V220,V305 | V108,V512,V430 |
| 4 | (08:00,V601), (07:40,V220) | V601 | V305 | V108,V512,V430,V220 |
| 5 | (08:00,V601), (09:10,V305) | rỗng | V305 | V108,V512,V430,V220,V601 |

For thứ nhất duyệt app rỗng nên không thêm gì. For thứ hai cũng duyệt app rỗng nên không thêm gì. V305 còn ở counter.

## 2. Lỗi cùng giờ đặt

app[0] <= counter[0] so sánh cả tuple: giờ bằng nhau thì so mã vé. V512 > V108 nên lấy V108 trước. Sửa thành app[i][0] <= counter[j][0] để chỉ so giờ, bằng nhau ưu tiên ứng dụng.

## 3. Lỗi bỏ sót khách

Vòng for cuối viết nhầm for time, code in app thay vì counter. Vì vậy V305 bị bỏ lại. Nếu counter hết trước thì app còn vé được duyệt hai lần, gây trùng khách; nếu cả hai cùng hết thì lỗi không lộ.

## 4. Lỗi sửa list vào và cách dùng chỉ số

pop(0) xóa trực tiếp phần tử đầu. Sau 5 lần lấy, app bị lấy 3 vé còn 0, counter bị lấy 2 vé còn 1 (V305). Vì vậy báo cáo in 0 và 1, không phải số vé đã bán.

Dùng i, j bắt đầu bằng 0, so app[i][0] với counter[j][0]. Lấy mã vé bên nào thì tăng chỉ số bên đó. Sau while, nối phần còn lại của cả hai nguồn bằng hai vòng while. Không thay đổi đầu vào.

Với list dài n, pop(0) phải dịch n-1 phần tử, chi phí O(n) mỗi lần (cộng thao tác xóa). Nhiều lần có thể thành O((m+n)^2). Dùng chỉ số tránh dịch phần tử.

## 5. Lỗi ứng với bước trộn

Quy ước B1: khởi tạo chỉ số và kết quả; B2: so sánh giờ; B3: lấy vé và tăng chỉ số; B4: nối phần còn lại; B5: trả kết quả.
- B2: so cả tuple, sai ưu tiên cùng giờ.
- B3: pop(0) làm thay đổi đầu vào và tốn thời gian; dùng chỉ số thay thế.
- B4: lặp app hai lần, thiếu counter.
- B1 và B5: khởi tạo result và return không sai.

## 6. Số phép so sánh và độ phức tạp

Có 5 lần so sánh giờ: 07:05/07:05, 07:20/07:05, 07:20/07:40, 08:00/07:40, 08:00/09:10. Sau đó nối V305, không cần so giờ.
Với m vé app, n vé quầy, thời gian O(m+n), tối đa m+n-1 phép so sánh khi cả hai nguồn không rỗng. Bộ nhớ kết quả O(m+n), bộ nhớ phụ ngoài kết quả O(1).

## 7. Nếu đổi quy định cùng giờ

Đổi <= thành < (xóa dấu =): khi bằng nhau nhánh else lấy vé quầy trước.

## 8. Bộ dữ liệu thử

Mỗi phần tử có dạng (giờ, mã vé). Các kết quả thực tế dưới đây được kiểm tra bằng hàm đã sửa.

| Dữ liệu | Kết quả mong đợi | Kết quả thực tế |
|---|---|---|
| app=[], counter=[("06:00","Q1")] | [Q1] | [Q1] |
| app=[("06:00","A9")], counter=[("06:00","Q1")] | [A9,Q1] | [A9,Q1] |
| app=[("05:00","A1")], counter=[("06:00","Q1"),("07:00","Q2")] | [A1,Q1,Q2] | [A1,Q1,Q2] |
| app=[("06:00","A1"),("07:00","A2")], counter=[("05:00","Q1")] | [Q1,A1,A2] | [Q1,A1,A2] |

## 9. Kết quả chạy

`python len_xe.py`:

```text
Thứ tự lên xe: V512, V108, V430, V220, V601, V305
Số khách: 6
Vé bán qua ứng dụng: 3 | Vé bán tại quầy: 3
```

`pytest -q`: 6 passed (gồm 200 lượt ngẫu nhiên trong một test).
