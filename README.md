<div style="font-size: 16px; line-height: 1.6;">

# CTF-WriteUP

Tổng hợp các bài writeup thực hành CTF & Pentesting trên các nền tảng **Hack The Box (Starting Point)**, **picoCTF** và **Root-Me**.

---

## Cấu trúc thư mục

```text
CTF-WriteUP/
├── HackTheBox/
│   ├── Appointment/
│   ├── Crocodile/
│   ├── Dancing/
│   ├── Fawn/
│   ├── Meow/
│   ├── Oopsie/
│   ├── Redeemer/
│   ├── Responder/
│   ├── Sequel/
│   ├── Three/
│   └── Vaccine/
├── picoCTF/
│   └── Reverse engine/
│       ├── perlexed/
│       ├── Quantum_Scrambler/
│       ├── Tap_to_hash/
│       └── vault_door_7/
├── Root-Me/
│   └── DNS-zone-transfert/
└── README.md
```

---

## Danh sách các bài đã giải

### 1. Hack The Box (`HackTheBox/`)

| STT | Tên bài | Kỹ thuật / Dịch vụ chính | Writeup |
| :-: | :--- | :--- | :---: |
| 1 | **Meow** | Telnet (root không mật khẩu) | [Xem bài](./HackTheBox/Meow/README.md) |
| 2 | **Fawn** | FTP (Anonymous login) | [Xem bài](./HackTheBox/Fawn/README.md) |
| 3 | **Dancing** | SMB (Guest/Anonymous share) | [Xem bài](./HackTheBox/Dancing/README.md) |
| 4 | **Redeemer** | Redis (Unauthenticated access) | [Xem bài](./HackTheBox/Redeemer/README.md) |
| 5 | **Appointment** | SQL Injection (Login bypass) | [Xem bài](./HackTheBox/Appointment/README.md) |
| 6 | **Sequel** | MySQL / MariaDB (Root không mật khẩu) | [Xem bài](./HackTheBox/Sequel/README.md) |
| 7 | **Crocodile** | FTP Anonymous + Web Enumeration (`gobuster`) | [Xem bài](./HackTheBox/Crocodile/README.md) |
| 8 | **Responder** | LFI/RFI + Responder (NTLMv2) + WinRM | [Xem bài](./HackTheBox/Responder/README.md) |
| 9 | **Three** | Vhost Enumeration + AWS S3 + Reverse Shell | [Xem bài](./HackTheBox/Three/README.md) |
| 10 | **Oopsie** | Broken Access Control + File Upload + PATH Hijacking | [Xem bài](./HackTheBox/Oopsie/README.md) |
| 11 | **Vaccine** | FTP Anonymous + Cracking + SQLi (`sqlmap`) + `vi` PrivEsc | [Xem bài](./HackTheBox/Vaccine/README.md) |

---

### 2. picoCTF (`picoCTF/Reverse engine/`)

| STT | Tên bài | Mảng | Writeup |
| :-: | :--- | :--- | :---: |
| 1 | **perplexed** | Reverse Engineering | [Xem bài](./picoCTF/Reverse%20engine/perlexed/README.md) |
| 2 | **Quantum_Scrambler** | Reverse Engineering | [Xem bài](./picoCTF/Reverse%20engine/Quantum_Scrambler/README.md) |
| 3 | **Tap_to_hash** | Reverse Engineering | [Xem bài](./picoCTF/Reverse%20engine/Tap_to_hash/README.md) |
| 4 | **vault_door_7** | Reverse Engineering | [Xem bài](./picoCTF/Reverse%20engine/vault_door_7/README.md) |

---

### 3. Root-Me (`Root-Me/`)

| STT | Tên bài | Kỹ thuật / Dịch vụ chính | Writeup |
| :-: | :--- | :--- | :---: |
| 1 | **DNS - zone transfert** | DNS Zone Transfer (`AXFR`) bằng `dig` | [Xem bài](./Root-Me/DNS-zone-transfert/README.md) |

---

## Công cụ thường dùng

- **Recon & Enumeration:** `nmap`, `gobuster`, `ffuf`, `dig`, `smbclient`
- **Exploitation:** `sqlmap`, `responder`, `evil-winrm`, `aws-cli`, `netcat`
- **Cracking:** `john`, `zip2john`
- **Reverse Engineering:** Đọc mã nguồn / phân tích luồng thực thi

---

## Lưu ý

- Các bài writeup được viết với mục đích **học tập và nghiên cứu an toàn thông tin** trong môi trường lab được cấp phép.
- Một số thư mục bài HTB (`Oopsie`, `Responder`, `Vaccine`) có kèm các file phụ/wordlist/artifact thu thập được trong quá trình giải.

</div>