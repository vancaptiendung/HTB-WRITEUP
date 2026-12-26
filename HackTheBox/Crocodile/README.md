<div style="font-size: 18px; line-height: 1.6;">

# Crocodile-HTB

<p align="center">
  <img src="image.png" alt="Crocodile-HTB cover" width="70%" />
</p>

## 1. Dò quét và thu thập thông tin

Quét với `nmap`:

<p align="center">
  <img src="image-1.png" alt="Nmap scan" width="60%" />
</p>

Thấy có `http` và dịch vụ `ftp` mở.

- Thử truy cập vào trang web:

<p align="center">
  <img src="image-2.png" alt="Website homepage" width="60%" />
</p>

Là 1 trang web giới thiệu.

Ta thử sử dụng `gobuster` dò dir xem có gì không, sử dụng flag `-x` để tìm các file `php`, `js`:

<p align="center">
  <img src="image-5.png" alt="Gobuster scan" width="60%" />
</p>

Ta thấy file `login.php`.

Truy cập vào trang đăng nhập và thử SQL injection thì thấy không hoạt động.

---

## 2. Khai thác dịch vụ FTP và lấy Flag

Truy cập vào dịch vụ `ftp` qua tài khoản `anonymous` và kiểm tra thì thấy trong đó có 2 file là `userlist` và `userlist.passwd`. Nghe có vẻ là 2 file quan trọng, thử tải về chạy ra thì thấy tên và mật khẩu:

<p align="center">
  <img src="image-3.png" alt="FTP files credentials" width="60%" />
</p>

Đăng nhập vào trang web thông qua mật khẩu được cung cấp và đã thấy flag:

<p align="center">
  <img src="image-7.png" alt="Login success and flag" width="60%" />
</p>

</div>