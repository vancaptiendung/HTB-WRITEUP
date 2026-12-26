<div style="font-size: 18px; line-height: 1.6;">

# REDEEMER-HTB

<p align="center">
  <img src="image.png" alt="REDEEMER-HTB cover" width="70%" />
</p>

## 1. Dò quét và thu thập thông tin

Scan với `nmap`:

<p align="center">
  <img src="image-1.png" alt="Nmap scan" width="60%" />
</p>

Scan thấy có port `6379` đang mở, đang chạy service **Redis**.

> **Redis** (viết tắt của *Remote Dictionary Server*) là cơ sở dữ liệu NoSQL mã nguồn mở lưu trữ dữ liệu dạng khóa–giá trị (*key–value*) chủ yếu trên RAM (*in-memory*), cho tốc độ đọc/ghi cực thấp và thường được dùng làm bộ nhớ đệm (*cache*) hoặc message broker.

---

## 2. Khai thác dịch vụ Redis và lấy Flag

Thử sử dụng lệnh `redis-cli -h <ip>` để kết nối tới csdl.

Ở Redis, không có khái niệm bảng hay cột hay hàng, nó chỉ đơn giản là cơ sở dữ liệu chứa dữ liệu dạng `{key: value}`.

Sau khi vào được csdl, sử dụng lệnh `KEYS *` để xem toàn bộ key trong cơ sở dữ liệu và tôi chú ý thấy key `"flag"`. `get flag` để lấy flag và done.

<p align="center">
  <img src="image-2.png" alt="Redis cli get flag" width="60%" />
</p>

</div>