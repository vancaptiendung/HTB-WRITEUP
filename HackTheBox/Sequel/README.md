<div style="font-size: 18px; line-height: 1.6;">

# Sequel-HTB

<p align="center">
  <img src="image.png" alt="Sequel-HTB cover" width="70%" />
</p>

## 1. Dò quét và thu thập thông tin

Scan với `nmap` thấy có port `3306` đang mở cho 1 dịch vụ `mysql` với version **MariaDB**.

<p align="center">
  <img src="image-1.png" alt="Nmap scan" width="60%" />
</p>

---

## 2. Truy cập MariaDB và lấy Flag

Thử sử dụng `mariadb` để truy cập vào dịch vụ thì thấy mật khẩu `root` chưa đổi nên ta truy cập thẳng vào bằng lệnh:

```bash
mariadb -h <dia chi server> -u root
```

<p align="center">
  <img src="image-2.png" alt="MariaDB root login" width="60%" />
</p>

Sử dụng lệnh `SHOW DATABASES;` thì thấy có 1 database là `htb`, `USE` dtb đó và kiểm tra bảng thì thấy có bảng `users` và bảng `config`, chạy thử từng bảng thì thấy flag nằm ở bảng `config`.

<p align="center">
  <img src="image-3.png" alt="Show databases and config flag" width="60%" />
</p>

</div>