# Bài tập 1: Lý thuyết tổng quan về Web Service và định dạng dữ liệu

## 1. Khái niệm Web Service

### Khái niệm
Web Service là một hệ thống cho phép các ứng dụng khác nhau giao tiếp và trao đổi dữ liệu với nhau thông qua mạng Internet hoặc mạng nội bộ.

Web Service giúp các hệ thống được xây dựng bằng các ngôn ngữ lập trình hoặc nền tảng khác nhau vẫn có thể tương tác với nhau.

Thông thường, Web Service sử dụng giao thức HTTP để truyền dữ liệu.

### Ví dụ thực tế
- Ứng dụng thời tiết lấy dữ liệu nhiệt độ từ server của dịch vụ thời tiết.
- Ứng dụng ngân hàng kết nối với cổng thanh toán trực tuyến.
- Ứng dụng đặt đồ ăn sử dụng API bản đồ để xác định vị trí giao hàng.

---

# 2. Bảng so sánh SOAP và REST

| Tiêu chí | SOAP | REST |
|---|---|---|
| Giao thức truyền tải | Chỉ hỗ trợ chủ yếu HTTP, SMTP | Chủ yếu sử dụng HTTP |
| Định dạng dữ liệu chính | XML | JSON, XML |
| Trạng thái | Stateful hoặc Stateless | Stateless |
| Tính dễ dàng triển khai | Phức tạp hơn | Đơn giản hơn |
| Tốc độ xử lý | Chậm hơn do XML lớn | Nhanh hơn |
| Tính linh hoạt | Thấp hơn | Cao hơn |

---

# 3. Chuyển đổi dữ liệu JSON sang XML

## Dữ liệu JSON

```json
{
  "sinhvien": {
    "maso": "SV001",
    "hoten": "Nguyễn Văn A",
    "diem": [8.5, 7.0, 9.0]
  }
}
```

## Dữ liệu XML tương ứng

```xml
<?xml version="1.0" encoding="UTF-8"?>
<sinhvien>
    <maso>SV001</maso>
    <hoten>Nguyễn Văn A</hoten>

    <diem>8.5</diem>
    <diem>7.0</diem>
    <diem>9.0</diem>
</sinhvien>
```

---

# 4. Ưu điểm của JSON so với XML

## Một số ưu điểm của JSON

1. Cú pháp ngắn gọn hơn XML nên kích thước dữ liệu nhỏ hơn.

2. Tốc độ xử lý nhanh hơn do ít thẻ đóng mở.

3. Dễ đọc và dễ viết hơn.

4. Phù hợp với JavaScript và các ứng dụng Web hiện đại.

5. Giảm băng thông khi truyền tải dữ liệu qua mạng.
