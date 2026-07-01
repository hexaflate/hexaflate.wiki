# Socat Port Forwarding (Linux)

Port forwarding untuk menghubungkan Docker ke SQL Server di komputer lain.

## Install Socat

```bash
# Ubuntu/Debian
sudo apt install socat

# Arch
sudo pacman -S socat

# CentOS/RHEL
sudo yum install socat
```

## Setup Port Forward

```bash
# Forward port 1433 ke SQL Server remote
sudo socat TCP-LISTEN:1433,fork,reuseaddr TCP:10.0.0.2:1433
```

Ganti `10.0.0.2` dengan IP SQL Server Anda.

## Hexaflate Configuration

Di portal.hexaflate.com:
```
SQL_SERVER_HOST=172.17.0.1
SQL_SERVER_PORT=1433
```

## Auto-start on Boot

Buat service systemd di `/etc/systemd/system/sql-forward.service`:
```ini
[Unit]
Description=SQL Server Port Forward
After=network.target

[Service]
ExecStart=/usr/bin/socat TCP-LISTEN:1433,fork,reuseaddr TCP:10.0.0.2:1433
Restart=always
User=root

[Install]
WantedBy=multi-user.target
```

Enable service:
```bash
sudo systemctl enable sql-forward
sudo systemctl start sql-forward
```

## Test Koneksi

```bash
# Test dari host
nc -zv 127.0.0.1 1433

# Test dari container
docker exec -it hexaflate nc -zv 172.17.0.1 1433
```

Jika SQL Server ada di komputer yang sama dengan Docker, Anda tidak perlu socat. Lihat [Panduan Koneksi SQL Server dari Docker](02-Panduan-Koneksi-SQL-Server-dari-Docker) untuk skenario lainnya.

---

## Instalasi

### Ubuntu/Debian

```bash
sudo apt update
sudo apt install socat
```

### Arch Linux

```bash
sudo pacman -S socat
```

### Fedora/RHEL

```bash
sudo dnf install socat
```

---

## Configuration

### Langkah 1: Jalankan Socat

```bash
sudo socat TCP-LISTEN:1433,fork,reuseaddr TCP:10.0.0.2:1433
```

Penjelasan parameter:

| Parameter | Fungsi |
|-----------|--------|
| TCP-LISTEN:1433 | Listening di port 1433 |
| fork | Membuat proses baru untuk setiap koneksi |
| reuseaddr | Mengizinkan reuse port jika socat direstart |
| TCP:10.0.0.2:1433 | Tujuan forward (IP:Port SQL Server) |

Ganti `10.0.0.2` dengan IP SQL Server Anda.

### Langkah 2: Dapatkan Docker Bridge IP

```bash
docker network inspect bridge --format '{{range .IPAM.Config}}{{.Gateway}}{{end}}'
```

Output biasanya: `172.17.0.1`

### Langkah 3: Konfigurasi Hexaflate

Di portal.hexaflate.com, set:

```bash
SQL_SERVER_HOST=172.17.0.1
SQL_SERVER_PORT=1433
```

---

## Menjalankan di Background

### Opsi 1: Menggunakan nohup

```bash
sudo nohup socat TCP-LISTEN:1433,fork,reuseaddr TCP:10.0.0.2:1433 &
```

Catatan: Proses akan berhenti jika server reboot.

### Opsi 2: Menggunakan systemd (Recommended)

Buat service file agar socat berjalan otomatis saat boot.

1. Buat file service:

```bash
sudo nano /etc/systemd/system/socat-sqlserver.service
```

2. Isi dengan:

```ini
[Unit]
Description=Socat Port Forward untuk SQL Server
After=network.target

[Service]
Type=simple
ExecStart=/usr/bin/socat TCP-LISTEN:1433,fork,reuseaddr TCP:10.0.0.2:1433
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

3. Aktifkan dan jalankan:

```bash
sudo systemctl daemon-reload
sudo systemctl enable socat-sqlserver
sudo systemctl start socat-sqlserver
```

4. Cek status:

```bash
sudo systemctl status socat-sqlserver
```

---

## Service Management

### Melihat Status

```bash
sudo systemctl status socat-sqlserver
```

### Menghentikan Service

```bash
sudo systemctl stop socat-sqlserver
```

### Menonaktifkan Autostart

```bash
sudo systemctl disable socat-sqlserver
```

### Melihat Log

```bash
sudo journalctl -u socat-sqlserver -f
```

---

## Verifikasi

### Cek Port Listening

```bash
sudo netstat -tlnp | grep 1433
# atau
sudo ss -tlnp | grep 1433
```

Output yang diharapkan:

```bash
tcp    0    0 0.0.0.0:1433    0.0.0.0:*    LISTEN    <pid>/socat
```

### Test Koneksi

```bash
nc -zv 172.17.0.1 1433
```

---

## Troubleshooting

### Port sudah digunakan

```bash
socat[xxx]: E bind: Address already in use
```

Solusi:
1. Cek proses yang menggunakan port:
   ```bash
   sudo lsof -i :1433
   ```
2. Hentikan proses tersebut atau gunakan port lain

### Permission denied

```bash
socat[xxx]: E bind: Permission denied
```

Solusi: Jalankan dengan sudo karena port 1433 di bawah 1024.

### Connection refused ke SQL Server

1. Pastikan SQL Server di 10.0.0.2 running
2. Pastikan SQL Server mengizinkan remote connections
3. Cek firewall di komputer SQL Server
4. Test koneksi langsung:
   ```bash
   nc -zv 10.0.0.2 1433
   ```

### Container tidak bisa connect

1. Pastikan menggunakan Docker bridge IP yang benar
2. Verifikasi socat running:
   ```bash
   ps aux | grep socat
   ```
3. Cek firewall host tidak memblokir Docker network

### Service tidak start setelah reboot

1. Pastikan service enabled:
   ```bash
   sudo systemctl is-enabled socat-sqlserver
   ```
2. Cek log untuk error:
   ```bash
   sudo journalctl -u socat-sqlserver
   ```

---

## Catatan Penting

- Socat perlu dijalankan sebagai service agar tetap aktif setelah reboot
- Berbeda dengan netsh di Windows yang persist otomatis
- Gunakan systemd untuk production environment
- Port di bawah 1024 memerlukan root/sudo

---

## Referensi

- [Panduan Koneksi SQL Server dari Docker](02-Panduan-Koneksi-SQL-Server-dari-Docker) - Panduan lengkap semua skenario
- [Netsh Configuration](04-Netsh-Configuration) - Alternatif untuk Windows
- [Cek Docker Bridge IP](03-Cek-Docker-Bridge-IP) - Mendapatkan bridge IP
- [Panduan Setup Backend](06-Panduan-Setup-Backend-Hexaflate) - Setup backend Hexaflate
