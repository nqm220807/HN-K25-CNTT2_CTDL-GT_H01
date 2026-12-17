# BÀI LÀM PHA 1 – HACKATHON 01

- **Mã đề:** 08
- **Họ tên:** Nguyễn Quang Minh
- **Lớp:CNTT2
- **Link repository https://github.com/nqm220807/HN-K25-CNTT2_CTDL-GT_H01.git
- **Hệ điều hành (Windows/macOS):** Windows
- **Phiên bản Python (gõ `python --version`):** Python 3.14.7

## 4.1. Phân tích độ phức tạp

| Hàm | Độ phức tạp thời gian (xấu nhất) | Lý do (một câu) |
|---|---|---|
| tim_don_giat | O(n) | Vòng lặp `for` duyệt tối đa `n` phần tử trong `ds_don_giat` (khi mã cần tìm ở cuối danh sách hoặc không tồn tại), mỗi lần lặp chỉ so sánh trong O(1). |
| loc_trung | O(n^2) | Vòng lặp `for` chạy `n` lần và trong mỗi lần lặp phép kiểm tra `not in ket_qua` phải duyệt tuyến tính qua tối đa `n` phần tử của list `ket_qua` (khi mọi mã đơn giặt đều khác nhau). |
| goi_het | O(n^2) | Vòng lặp `while` chạy `n` lần và mỗi lần gọi `ds_cho.pop(0)` phải dịch chuyển toàn bộ các phần tử còn lại của list sang trái tốn O(n). |

## 4.2. Hàng đơn giặt chờ giặt

> Chấm trực tiếp trên file cleanpro/hang_doi.py. Đánh dấu `[x]` vào các mục đã làm để tự kiểm tra.

- [x] enqueue
- [x] dequeue (gồm trường hợp hàng rỗng và lấy phần tử cuối cùng)
- [x] size

## 4.3. Lịch nhận đồ có nút Hoàn tác

> Chấm trực tiếp trên file cleanpro/lich_nhan.py.

- [x] huy_nhan
- [x] hoan_tac

## 4.4. Nút Làm lại

> Chấm trực tiếp trên file cleanpro/lich_nhan.py.

- [x] hoan_tac đẩy thao tác vào _lam_lai
- [x] lam_lai
- [x] dat_nhan, huy_nhan xoá hết các thao tác chờ làm lại

## 4.5. Đệ quy

> Mục a và phần sửa hàm ở mục b chấm trực tiếp trên file cleanpro/de_quy.py.

### b) Mã làm hàm la_doi_xung lỗi

```text
ABBA
```

### b) Tên lỗi Python báo

```text
IndexError: string index out of range
```

### b) Nguyên nhân

(Viết 1-2 câu – xoá dòng này)

