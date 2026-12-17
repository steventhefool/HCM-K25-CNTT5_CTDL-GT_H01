# BÀI LÀM PHA 1 – HACKATHON 01

- **Mã đề:** 10
- **Họ tên:*Hoàng Dương Nam*
- **Lớp:*CNTT5*
- **Link repository:*https://github.com/steventhefool/HCM-K25-CNTT5_CTDL-GT_H01.git*
- **Hệ điều hành (Windows/macOS):*Window*
- **Phiên bản Python (gõ `python --version`):*3.14*

## 4.1. Phân tích độ phức tạp

| Hàm | Độ phức tạp thời gian (xấu nhất) | Lý do (một câu) |
|---|---|---|
| tim_may |O(n) |Do hàm phải duyệt qua toàn bộ mảng để kiểm tra có hay không, trường hợp xấu nhất là ở cuối mảng |
| loc_trung | O(n^2)| Vòng lặp for duyệt n và ở mỗi lần, toán tử not in phải duyệt tuyến tính qua list ketqua |
| goi_het |O(n^2) | vòng lặp while chạy n lần gọi cho ds_cho.pop(0) đeuef tốn o(n) để dịch chuyển các phần tử còn lại lên đằng trước |

## 4.2. Hàng máy chờ kiểm tra

> Chấm trực tiếp trên file phonedoc/hang_doi.py. Đánh dấu `[x]` vào các mục đã làm để tự kiểm tra.

- [X] enqueue
- [X] dequeue (gồm trường hợp hàng rỗng và lấy phần tử cuối cùng)
- [X] size

## 4.3. Lịch bảo hành có nút Hoàn tác

> Chấm trực tiếp trên file phonedoc/lich_bao_hanh.py.

- [X] huy_bao_hanh
- [X] hoan_tac

## 4.4. Nút Làm lại

> Chấm trực tiếp trên file phonedoc/lich_bao_hanh.py.

- [X] hoan_tac đẩy thao tác vào _lam_lai
- [X] lam_lai
- [X] dat_bao_hanh, huy_bao_hanh xoá hết các thao tác chờ làm lại

## 4.5. Đệ quy

> Mục a và phần sửa hàm ở mục b chấm trực tiếp trên file phonedoc/de_quy.py.

### b) Mã làm hàm la_doi_xung lỗi

```text
print("123321")

```

### b) Tên lỗi Python báo

```text
IndexError: string index out of range

```

### b) Nguyên nhân

Khi test là chẵn phần tử  thì nó sẽ hiển thị lỗi. Khi gần tiến tới base case thì kiểm tra xong cái vị trí 0 và -1 là đầu với cuối thi ở cuối cùng của cái mảng thì nó sẽ không còn gì, nên không có gì để so sánh gây lỗi indexerror. Sửa lại basecase bằng cách khi độ dài của chuỗi <=1 chứ không phải là ==1