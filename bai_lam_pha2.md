# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 08
- **Họ tên:** Trịnh Quốc Trung
- **Lớp:** CNTT4
- **Link repository:** https://github.com/Qtrung474/CNTT4_CTDL-GT_H01.git
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Gemini
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:** https://share.gemini.google/a09tScvll5pf

## 4.6. Đơn giặt rời hàng chờ

> Chấm trực tiếp trên file cleanpro/hang_doi.py (phương thức roi_hang).

- [X]  roi_hang

## 4.7. Kiểm thử roi_hang với pytest

> Hai hàm test chấm trực tiếp trên file cleanpro/test_roi_hang.py.

### Kết quả chạy python -m pytest -q test_roi_hang.py

```text
"""Mục 4.7 (Pha 2): kiểm thử phương thức roi_hang của LinkedQueue.
Chạy trong thư mục cleanpro: python -m pytest -q test_roi_hang.py
Khi viết thân hàm test, xoá dòng assert False đi kèm.
"""
from hang_doi import LinkedQueue


def test_roi_don_giat_cuoi_hang():
    q = LinkedQueue()
    q.enqueue("DG-111")
    q.enqueue("DG-222")
    q.enqueue("DG-333")
    ket_qua = q.roi_hang("DG-333")
    q.enqueue("DG-444")
    assert ket_qua is True
    assert q.to_list() == ["DG-111", "DG-222", "DG-444"]
    assert q.size() == 3


def test_roi_don_giat_dau_hang():
    q = LinkedQueue()
    q.enqueue("DG-111")
    q.enqueue("DG-222")
    assert q.roi_hang("DG-111") is True
    assert q.dequeue() == "DG-222"
    assert q.size() == 0```[cite: 6]

```

## 4.8. Kiểm chứng và phân tích

### a) Kết quả chạy python kiem_chung.py

```text
(Dán toàn bộ kết quả vào đây – xoá dòng này)

```


| Trường hợp                                                        | Đúng/Sai so với Mục 4.6 | Nếu Sai: chỗ sai |
| -------------------------------------------------------------------- | --------------------------- | ------------------ |
| TH1. Hàng rỗng                                                     | Đúng                      |                    |
| TH2. Hàng chỉ có 1 đơn giặt, đơn giặt đó rời hàng       | Đúng                      |                    |
| TH3. Đơn giặt cuối rời hàng, sau đó thêm 1 đơn giặt mới | Đúng                      |                    |
| TH4. Mã đơn giặt không có trong hàng                          | Đúng                      |                    |

### b) Độ phức tạp của roi_hang


| Bước                                                              | Độ phức tạp (xấu nhất) | Lý do (một câu)                                                                                                                                                       |
| ------------------------------------------------------------------- | ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Tìm node có giá trị value                                       | O(n)                         | Trường hợp xấu nhất (node ở cuối hàng hoặc không tồn tại), vòng lặp`while` phải duyệt tuyến tính qua toàn bộ \$n\$ node từ `head` đến hết hàng. |
| Gỡ node khỏi hàng (đã biết node đó và node đứng trước) | o(1)                         | Chỉ cần cập nhật con trỏ`prev.next(cùng `head`/`tail`nếu ở biên) và giảm`_size` bằng số phép gán cố định không phụ thuộc \$n\$.                     |

![]()


Không giảm (vẫn là \$O(n)\$). Vì dù danh sách liên kết đôi cho phép gỡ node trong \$O(1)\$ mà không cần biến `prev`, ta vẫn phải duyệt tuyến tính mất \$O(n)\$ để tìm node có giá trị `value`, nên độ phức tạp tổng thể vẫn do bước tìm kiếm quyết định.(Viết 1-2 câu – xoá dòng này
