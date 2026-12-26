<div style="font-size: 18px; line-height: 1.6;">

# Oopsie

<p align="center">
  <img src="image.png" alt="Oopsie cover" width="70%" />
</p>

## 1. Dò quét và thu thập thông tin

Frist, scan with `nmap`:

<p align="center">
  <img src="image-1.png" alt="Nmap scan" width="60%" />
</p>

show the ssh connect port and http website:

open the website in the browser and we see a page.

<p align="center">
  <img src="image-2.png" alt="Website homepage" width="60%" />
</p>

> làm biếng viết tiếng anh tiếp quá

---

## 2. Khai thác Broken Access Control (Bruteforce Cookie)

mở devtool lên và ta thấy đường dẫn tới trang đăng nhập, truy cập vào thì ta thấy có nút login as guest.

<p align="center">
  <img src="image-3.png" alt="Login as guest" width="60%" />
</p>

truy cập vào từng mục thì ta thấy phần uploads cần quyền admin, ta mở devtool kiểm tra cookie thì ta thấy thật ra trang web kiểm tra quyền bằng id. tức là nếu biết được id cookie của admin thì có thể truy cập dưới quyền admin mà không cần mật khẩu.

<p align="center">
  <img src="image-4.png" alt="Cookie inspection" width="60%" />
</p>

ta sử dụng `ffuf` với đoạn script như sau để brutforce từng id.

```bash
seq 1 100000 > users.txt

ffuf -u "[http://10.129.197.101/cdn-cgi/login/admin.php](http://10.129.197.101/cdn-cgi/login/admin.php)" \
     -H "Cookie: user=FUZZ; role=guest" \
     -w users.txt \
     -fc 302 \
     -t 100
```

và kết quả là ta thu được id admin là `34322`

sau khi có được, ta thay thế cookie value từ `guest` thành `admin` và id thành `34322`. sau đó reload thì ta đã có thể truy cập được vào trang uploads.

<p align="center">
  <img src="image-5.png" alt="Admin uploads page" width="60%" />
</p>

---

## 3. Upload Reverse Shell và lấy User Flag

Sau đó, ta thử upload 1 file `shell.php` xem trình duyệt có kiểm tra trang file được upload hay không?

<p align="center">
  <img src="image-6.png" alt="Upload shell.php test" width="60%" />
</p>

ok, đã upload thành công, vậy tức là ta có thể chèn đoạn code vào file `shell.php` đó và mở file đó lên ở trình duyêt, ta kiểm tra bằng `gobuster` thì ta thấy có folder `/uploads/` và đoán là file upload được lưu trong đó, ta sử dụng đoạn code reverse shell php có sẵn trên kali linux ở : `/usr/share/webshells/php/php-reverse-shell.php`

copy nó sang `shell.php` và chỉnh lại ip và port về máy attack, sau đó chạy listen ở máy attack:

<p align="center">
  <img src="image-7.png" alt="Reverse shell listener" width="60%" />
</p>

upload file lên thử và chạy lệnh:

```bash
curl [http://10.129.197.101/uploads/shell.php](http://10.129.197.101/uploads/shell.php)
```

và ta đã kết nối thành công

<p align="center">
  <img src="image-8.png" alt="Reverse shell connected" width="60%" />
</p>

vào folder home thì ta thấy user: `robert` và user flag.

<p align="center">
  <img src="image-9.png" alt="User flag" width="60%" />
</p>

---

## 4. Leo thang đặc quyền (Root Flag)

Nhưng đây không phải mục tiêu của chúng ta, vào thử folder `/var/www/html/` và truy tìm sâu hơn vào mục `cdn-cgi/login`, trong đó nôi bậc có file `db.php`. kiểm tra quyền thì ta thấy ta có quyền mở nó nên ta mở thử thì thấy pass đăng nhập của user `robert`.

<p align="center">
  <img src="image-10.png" alt="db.php credentials" width="60%" />
</p>

đăng nhập qua ssh, sau đó kiểm tra thấy ta đang ở 2 group: `robert` và `bugtracker`. ta chạy thử lệnh `find / -group bugtracker` xem có file nào do group bugtracker sở hữu hay không, và ta thấy 1 file: `/usr/bin/bugtracker`

<p align="center">
  <img src="image-11.png" alt="Find bugtracker group files" width="60%" />
</p>

kiểm tra thì nó là 1 file thực thi, chạy thử thì ta thấy thật ra nó là 1 file thực thi lệnh `cat` để mở các file với quyền root cao nhất. và thấy thư mục chạy mặc định là `/root/reports`

<p align="center">
  <img src="image-12.png" alt="Execute bugtracker" width="60%" />
</p>

### Cách 1:

Ta đơn giản nhập `../*` để in ra toàn bộ file trong thư mục `/root` và bum ba la bum:

<p align="center">
  <img src="image-13.png" alt="Path traversal root flag" width="60%" />
</p>

### Cách 2:

Do bản thân mình tìm thấy trên 1 bài writeup của Ola source: https://medium.com/@ola4299/oopsie-htb-walkthrough-exploiting-broken-access-control-02fc6d9dae0c

Khá là hay, đó là tạo 1 lệnh `cat` giả ở thư mục `/tmp/` rồi di chuyên đường link dẫn tới lệnh `cat` đúng thành đường link dẫn tới lệnh `cat` giả, lệnh `cat` này chỉ đơn giản tạo 1 root shell.

tạo file `cat` giả, nhớ cấp quyền thực thi cho file `cat`:

```bash
robert@oopsie:/tmp$ echo -e '#!/bin/bash\n/bin/sh' > cat
chmod +x cat
```

Sau đó thay đổi path để lệnh `cat` dẫn tới lệnh `cat` giả:

<p align="center">
  <img src="image-14.png" alt="Export PATH" width="60%" />
</p>

> **Giải thích 1 xíu:**  
> Do file `bugtracker` không sử dụng đường dẫn trực tiếp tới file `cat`, tức là nó chạy trưc tiếp `"sudo cat /root/report/..."` nên khi chạy lệnh, shell sẽ tìm trong biến `PATH` đường dẫn tới file `cat` từ trái qua phải như sau:
>
> ```bash
> PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
> ```
>
> Khi ta sài lệnh `export PATH=/tmp:$PATH`, tức là ta đang thêm vào trước biến `PATH` 1 đường dẫn tới thư mục `/tmp`, shell sẽ kiểm tra thư mục đó đầu tiên và thấy ngay chương trình `cat` giả.

sau đó, ta chạy thử lại file `/usr/bin/bugtracker` thì ta thấy đã vào được giao diện `sh`

<p align="center">
  <img src="image-15.png" alt="Root shell via bugtracker" width="60%" />
</p>

Và tìm kiểm vào `/root` 1 xíu thì bum ba la bùm, nhớ sài `/bin/cat` để chạy đúng file `cat`:

<p align="center">
  <img src="image-16.png" alt="Root flag" width="60%" />
</p>

</div>