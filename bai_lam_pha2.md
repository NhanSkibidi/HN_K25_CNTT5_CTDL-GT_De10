# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 10
- **Họ tên:** Lương Thiện Nhân
- **Lớp:** CNNT5
- **Link repository:** https://github.com/NhanSkibidi/HN_K25_CNTT5_CTDL-GT_De10
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** https://share.gemini.google/4tijMP7ieSsU
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**

## 4.6. Máy rời hàng chờ

> Chấm trực tiếp trên file phonedoc/hang_doi.py (phương thức roi_hang).

- [ ] roi_hang
Các trường hợp biên đã được xử lý:
-Hàng rỗng: Trả về False ngay lập tức.
-Xóa ở đầu hàng (head): Dời head sang node kế tiếp. Nếu sau khi xóa mà hàng rỗng (head is None), gán tail = None.
-Xóa ở giữa hàng: Nối prev.next bỏ qua current (prev.next = current.next).
-Xóa ở cuối hàng (tail): Ngoài việc gán prev.next = None, cập nhật lại self.tail = prev để các lần enqueue sau không bị lỗi.
-Không tìm thấy: Giữ nguyên hàng đợi và trả về False.
-Bộ đếm _size: Chỉ giảm 1 khi thực sự tìm thấy và xóa node.
--Độ phức tạp:
-Thời gian: $O(n)$ (trường hợp xấu nhất phải duyệt hết danh sách).
-Không gian: $O(1)$ (chỉ dùng thêm 2 biến con trỏ prev và current).
## 4.7. Kiểm thử roi_hang với pytest

> Hai hàm test chấm trực tiếp trên file phonedoc/test_roi_hang.py.

### Kết quả chạy python -m pytest -q test_roi_hang.py

PS C:\Users\ADMIN\Downloads\starter-kit> python -m pytest -q phonedoc/test_roi_hang.py
..                                                                                                                                       [100%]
2 passed in 0.01s

## 4.8. Kiểm chứng và phân tích

### a) Kết quả chạy python kiem_chung.py

```text
(Dán toàn bộ kết quả vào đây – xoá dòng này)

```

| Trường hợp | Đúng/Sai so với Mục 4.6 | Nếu Sai: chỗ sai |
|---|---|---|
| TH1. Hàng rỗng | | |
| TH2. Hàng chỉ có 1 máy, máy đó rời hàng | | |
| TH3. Máy cuối rời hàng, sau đó thêm 1 máy mới | | |
| TH4. Mã bảo hành không có trong hàng | | |

### b) Độ phức tạp của roi_hang

| Bước | Độ phức tạp (xấu nhất) | Lý do (một câu) |
|---|---|---|
| Tìm node có giá trị value | | |
| Gỡ node khỏi hàng (đã biết node đó và node đứng trước) | | |

Đổi sang danh sách liên kết đôi, độ phức tạp của cả roi_hang có giảm không? Vì sao?

(Viết 1-2 câu – xoá dòng này)
