<div style="font-size: 18px; line-height: 1.6;">

# MEOW_HTB

<p align="center">
  <img src="image.png" alt="MEOW_HTB cover" width="70%" />
</p>

## 1. Dò quét và thu thập thông tin

Dò `nmap` thấy mở port `23/tcp` là ứng dụng `telnet`.

<p align="center">
  <img src="image-1.png" alt="Nmap scan" width="60%" />
</p>

---

## 2. Truy cập hệ thống

Ta kiểm tra xem `telnet` có đặt pass cho tài khoảng `root` hay chưa và ta thấy là chưa nên ta đã truy cặp vào được root terminal

<p align="center">
  <img src="image-2.png" alt="Telnet root login" width="60%" />
</p>

</div>