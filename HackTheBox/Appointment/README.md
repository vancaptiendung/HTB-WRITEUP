<div style="font-size: 18px; line-height: 1.6;">

# Appointment-HTB

<p align="center">
  <img src="image.png" alt="Appointment-HTB cover" width="70%" />
</p>

## 1. Dò quét và thu thập thông tin

Scan với `nmap` thì thấy có 1 port `http` đang mở, nên vào trình duyệt mở lên thì thấy 1 trang đăng nhập.

Dựa vào gợi ý của htb thì có thể đoán đây là 1 cuộc tấn công **SQLI**.

> **Giải thích 1 xíu về SQLI - SQL injection:**
> - Là lỗ hổng bảo mật web cho phép kẻ tấn công chèn câu lệnh SQL độc hại vào ô nhập liệu (như form đăng nhập, thanh tìm kiếm, tham số URL), khiến cơ sở dữ liệu hiểu nhầm dữ liệu đó là một phần của câu lệnh và thực thi nó.
> - Có thể thấy đoạn login trong code này chạy như sau:

```php
<?php
mysql_connect("localhost", "db_username", "db_password"); # Connection to the SQL Database.
mysql_select_db("users"); # Database table where user information is stored.

$username=$_POST['username']; # User-specified username.
$password=$_POST['password']; #User-specified password.

$sql="SELECT * FROM users WHERE username='$username' AND password='$password'"; 
## lỗi nằm ở đây"

# Query for user/pass retrieval from the DB.
$result=mysql_query($sql);
# Performs query stored in $sql and stores it in $result.
$count=mysql_num_rows($result);
# Sets the $count variable to the number of rows stored in $result.

if ($count==1){
    # Checks if there's at least 1 result, and if yes:
    $_SESSION['username'] = $username; # Creates a session with the specified $username.
    $_SESSION['password'] = $password; # Creates a session with the specified $password.
    header("location:home.php"); # Redirect to homepage.
}
else { # If there's no singular result of a user/pass combination:
    header("location:login.php");
    # No redirection, as the login failed in the case the $count variable is not equal to 1,
    HTTP Response code 200 OK.
}
?>
```

---

## 2. Khai thác SQL Injection và lấy Flag

Ta có thể chèn ví dụ: `"admin' -- "` vào username. Như vậy thì code sql sẽ chạy như này:

```sql
SELECT * FROM users WHERE username='admin' -- ' AND password='$password'
```

Như đoạn code trên thì sau dấu `--` thì các đoạn code phía sau sẽ biến thành 1 đoạn ghi chú và sql sẽ không kiểm tra được mật khẩu.

Thử dùng nó vào web thì thấy đã đăng nhập vào tài khoản `admin` với bất kỳ mật khẩu nào.

<p align="center">
  <img src="image-2.png" alt="SQLi login success" width="60%" />
</p>

Và flag nằm ở đây.

</div>