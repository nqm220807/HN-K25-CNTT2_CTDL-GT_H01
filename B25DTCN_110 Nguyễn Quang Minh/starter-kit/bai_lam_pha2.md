# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 08
- **Họ tên:** Nguyễn Quang Minh
- **Lớp:** CNTT2
- **Link repository:** https://github.com/nqm220807/HN-K25-CNTT2_CTDL-GT_H01
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Gemini
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:https://share.gemini.google/N14Oo1FSUf8y
  - <Dán link Share công khai của cuộc trò chuyện Gemini vào đây>

## 4.6. Đơn giặt rời hàng chờ

> Chấm trực tiếp trên file cleanpro/hang_doi.py (phương thức roi_hang).

- [x] roi_hang

## 4.7. Kiểm thử roi_hang với pytest

> Hai hàm test chấm trực tiếp trên file cleanpro/test_roi_hang.py.

### Kết quả chạy python -m pytest -q test_roi_hang.py


## 4.8. Kiểm chứng và phân tích

### a) Kết quả chạy python kiem_chung.py

```text
<Chạy bạn cleanpro dán kết lệnh máy mục nguyên quả thư trong trên và vào văn đây>
```

| Trường hợp | Đúng/Sai so với Mục 4.6 | Nếu Sai: chỗ sai |
|---|---|---|
| TH1. Hàng rỗng | Đúng | |
| TH2. Hàng chỉ có 1 đơn giặt, đơn giặt đó rời hàng | Đúng | |
| TH3. Đơn giặt cuối rời hàng, sau đó thêm 1 đơn giặt mới | Đúng | |
| TH4. Mã đơn giặt không có trong hàng | Đúng | |

### b) Độ phức tạp của roi_hang

| Bước | Độ phức tạp (xấu nhất) | Lý do (một câu) |
|---|---|---|
| Tìm node có giá trị value | O(n) | Trong trường hợp xấu nhất (đơn giặt ở cuối hàng hoặc không có trong hàng), vòng lặp phải duyệt tuần tự qua toàn bộ n node từ head đến tail. |
| Gỡ node khỏi hàng (đã biết node đó và node đứng trước) | O(1) | Chỉ cần cập nhật một số cố định các con trỏ (prev.next, head, tail) và giảm _size đi 1, không phụ thuộc vào n. |

Đổi sang danh sách liên kết đôi, độ phức tạp của cả roi_hang có giảm không? Vì sao?

Không giảm, độ phức tạp xấu nhất của cả roi_hang vẫn là O(n). Dù danh sách liên kết đôi cho phép truy cập node đứng trước trong O(1) để gỡ node mà không cần theo dõi biến prev, thuật toán vẫn phải duyệt tuần tự từ đầu hàng để tìm node có giá trị value với chi phí O(n).