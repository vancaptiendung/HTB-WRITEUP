<div style="font-size: 18px; line-height: 1.6;">

# DNS - zone transfert

## Statement

> An unconscious administrator set up a DNS service for the domain `ch11.challenge01.root-me.org`. . .
>
> **Challenge connection parameters:**
> - **Host:** `challenge01.root-me.org`
> - **Protocol:** `DNS`
> - **Port:** `54011`

**5 related ressource(s):**
- `fr` Faiblesse des serveurs DNS par transfert de zone. (Application)
- `en` rfc1034 (RFC)
- `en` rfc5936 (RFC)
- `en` rfc1035 (RFC)
- `fr` Master Slave XFR Transfert de Zone (Réseau)

---

## 1. Kiến thức cơ bản về DNS Zone Transfer (AXFR)

**DNS Zone Transfer (AXFR)** là cơ chế dùng để đồng bộ toàn bộ dữ liệu bản ghi DNS từ máy chủ chính (*Primary/Master DNS*) sang máy chủ phụ (*Secondary/Slave DNS*).

Vấn đề là khi quản trị viên không giới hạn IP được phép thực hiện truy vấn AXFR, bất kỳ ai cũng có thể yêu cầu máy chủ DNS đổ toàn bộ danh sách bản ghi (tên miền phụ, IP nội bộ, bản ghi TXT chứa thông tin nhạy cảm) của tên miền đó ra ngoài.

---

## 2. Bắt đầu rà thông tin của challenge

<p align="center">
  <img src="image-2.png" alt="Website listing" width="60%" />
</p>

Ta thấy đề cho tên miền `ch11.challenge01.root-me.org` và máy chủ DNS có tên miền là `challenge01.root-me.org`. Công việc của ta là lấy được dữ liệu DNS của tên miền `ch11...` từ máy chủ DNS.

Truy cập thử vào trang web:

<p align="center">
  <img src="image.png" alt="Website listing" width="60%" />
</p>

và ta thấy ... rất nhiều file.

> **Nói 1 chút về `dig`:** viết tắt của *Domain Information Groper*, là công cụ dòng lệnh dùng để truy vấn máy chủ DNS và kiểm tra thông tin tên miền, nó giúp quản trị viên mạng kiểm tra cấu hình và khắc phục sự cố DNS và đã thay thế các công cụ thời đại kỷ phấn trắng như `nslookup`.

Bây giờ chúng ta sẽ sử dụng thử lệnh `axfr` để xem có thể trích xuất dữ liệu từ DNS server hay không.

Sử dụng lệnh sau để chạy AXFR:

```bash
dig axfr ch11.challenge01.root-me.org @challenge01.root-me.org -p 54011
```

<p align="center">
  <img src="image-1.png" alt="dig axfr result" width="60%" />
</p>

và bùm, admin đã quên không tùy chỉnh IP có thể được chạy AXFR và ta đã có được DNS transfer secret key: `CBkFRwfNMMtRjHY`

</div>

