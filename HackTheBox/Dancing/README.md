<div style="font-size: 18px; line-height: 1.6;">

# DANCING-HTB

<p align="center">
  <img src="image.png" alt="DANCING-HTB cover" width="70%" />
</p>

## 1. Dò quét và thu thập thông tin

Scan với `nmap`:

<p align="center">
  <img src="image-1.png" alt="Nmap scan" width="60%" />
</p>

---

## 2. Khai thác dịch vụ SMB và lấy Flag

Ta thấy có vài dịch vụ của Windows, trong đó có dịch vụ **SMB**.

Chạy thử `smbclient -L` để xem có những folder nào được share:

<p align="center">
  <img src="image-2.png" alt="smbclient list shares" width="60%" />
</p>

Thấy có dịch vụ `WorkShares`, truy cập thử vào thì thấy nó không cần password.

Chạy thử lệnh `ls` thì thấy có 2 folder là `Amy.J` và `James.P`. Truy cập thử vào từng cái thì thấy flag.

<p align="center">
  <img src="image-3.png" alt="SMB WorkShares listing" width="60%" />
</p>

<p align="center">
  <img src="image-4.png" alt="Retrieve flag from SMB" width="60%" />
</p>

</div>