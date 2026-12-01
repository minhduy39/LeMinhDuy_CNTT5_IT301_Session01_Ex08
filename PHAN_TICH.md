# Phân tích lỗi: xem lịch sử đơn hàng theo trang

## 1. Công thức số trang

| Số đơn | n_orders // size | Số trang đúng |
|--------|------------------|---------------|
| 6      | 2                | 2             |
| 7      | 2                | 3             |
| 0      | 0                | 0             |

Công thức làm tròn lên: (n_orders + size - 1) // size

## 2. start của trang 1 và công thức đúng
Đơn mới nhất nằm ở vị trí 0 của newest_first, trang 1 phải có start = 0
Công thức: start = (page - 1) * size
## 3. Vì sao trang 0 hiện đơn; điều kiện cần kiểm tra
Với page = 0, mã cũ có start = 0, đúng vị trí đầu danh sách, nên trả về đúng nội dung của trang 1
Cần kiểm tra page < 1 (và size < 1) trước khi lấy đơn, nếu đúng thì trả về []
## 4. Bộ nhớ phụ của orders[::-1]
Với 50.000 đơn, lát cắt tạo list mới 50.000 phần tử (tham chiếu). Bộ nhớ phụ của get_page cũ là O(n)
## 5. Vị trí đơn mới nhất của trang page; chạy tay trang 2

| Lượt | i | Đơn thêm vào kết quả |
|------|---|----------------------|
| 1    | 3 | DH8004               |
| 2    | 2 | DH8003               |
| 3    | 1 | DH8002               |

## 6. Bảng độ phức tạp

|               | Thời gian | Bộ nhớ phụ |
|---------------|-----------|------------|
| Trước khi sửa | O(n)      | O(n)       |
| Sau khi sửa   | O(size)   | O(size)    |
