<div style="font-size: 18px; line-height: 1.6;">

# FAWN-HTB

<p align="center">
  <img src="image.png" alt="FAWN-HTB cover" width="70%" />
</p>

## 1. Dò quét và thu thập thông tin

Đầu tiên ta scan bằng `nmap` thì thấy có port `21` đang mở, chính là FPT service.

<p align="center">
  <img src="image-1.png" alt="Nmap scan" width="60%" />
</p>

---

## 2. Khai thác dịch vụ FTP và lấy Flag

Ta thử đăng nhập bằng tài khoảng `anonymous` thì thấy admin chưa tăt tính năng Anonymous.

Chạy lệnh `ls` để kiểm tra xem có những file nào thì thấy file `flag.txt`

<p align="center">
  <img src="image-2.png" alt="FTP anonymous login and ls" width="60%" />
</p>

`get` file đó về máy chủ rồi `cat` ra thì sẽ thấy flag.

<p align="center">
  <img src="image-3.png" alt="Get and cat flag.txt" width="60%" />
</p>

</div>