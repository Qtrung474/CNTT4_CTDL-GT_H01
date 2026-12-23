# BÀI LÀM PHA 1 – HACKATHON 01

- **Mã đề:** 08
- **Họ tên : Trịnh Quốc Trung**
- **Lớp: CNTT 4 **
- **Link repository:**
- **Hệ điều hành (Windows/macOS): Windows **
- **Phiên bản Python (gõ `python --version`): 3.13 **

## 4.1. Phân tích độ phức tạp


| Hàm         | Độ phức tạp thời gian (xấu nhất) | Lý do (một câu)                                           |
| ------------ | --------------------------------------- | ------------------------------------------------------------ |
| tim_don_giat | O(n)                                    | Vòng lặp `for` duyệt tối đa `n` phần tử của `ds_don_giat` (trường hợp không có hoặc ở cuối), mỗi lần so sánh tốn O(1). |
| loc_trung    | O(n²)                                   | Vòng lặp `for` chạy `n` lần, mỗi lần dùng toán tử `not in ket_qua` phải duyệt tuyến tính qua danh sách `ket_qua` (tối đa gần `n` phần tử). |
| goi_het      | O(n²)                                   | Vòng lặp `while` chạy `n` lần, mỗi lần gọi `ds_cho.pop(0)` phải dịch chuyển toàn bộ các phần tử còn lại sang trái (tốn O(n)). |

## 4.2. Hàng đơn giặt chờ giặt

> Chấm trực tiếp trên file cleanpro/hang_doi.py. Đánh dấu `[x]` vào các mục đã làm để tự kiểm tra.

- [X]  enqueue
- [X]  dequeue (gồm trường hợp hàng rỗng và lấy phần tử cuối cùng)
- [X]  size

## 4.3. Lịch nhận đồ có nút Hoàn tác

> Chấm trực tiếp trên file cleanpro/lich_nhan.py.

- [X]  huy_nhan
- [X]  hoan_tac

## 4.4. Nút Làm lại

> Chấm trực tiếp trên file cleanpro/lich_nhan.py.

- [ ]  hoan_tac đẩy thao tác vào _lam_lai
- [ ]  lam_lai
- [ ]  dat_nhan, huy_nhan xoá hết các thao tác chờ làm lại

## 4.5. Đệ quy

> Mục a và phần sửa hàm ở mục b chấm trực tiếp trên file cleanpro/de_quy.py.

### b) Mã làm hàm la_doi_xung lỗi

```text


```

### b) Tên lỗi Python báo

```text
(Dán dòng lỗi cuối cùng vào đây – xoá dòng này)

```

### b) Nguyên nhân

(Viết 1-2 câu – xoá dòng này)
