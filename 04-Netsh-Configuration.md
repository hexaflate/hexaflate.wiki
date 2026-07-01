# Netsh Port Forwarding (Windows)

Port forwarding untuk menghubungkan Docker ke SQL Server di komputer lain.

## Setup Port Forward

Buka Command Prompt sebagai Administrator:

```cmd
netsh interface portproxy add v4tov4 listenport=1433 listenaddress=0.0.0.0 connectport=1433 connectaddress=10.0.0.2
```

Ganti `10.0.0.2` dengan IP SQL Server Anda.

## Hexaflate Configuration

Di portal.hexaflate.com:
```
SQL_SERVER_HOST=host.docker.internal
SQL_SERVER_PORT=1433
```

## Management

**Lihat port proxy aktif:**
```cmd
netsh interface portproxy show all
```

**Hapus port proxy:**
```cmd
netsh interface portproxy delete v4tov4 listenport=1433 listenaddress=0.0.0.0
```

**Reset semua:**
```cmd
netsh interface portproxy reset
```

## Firewall

Jika ada masalah koneksi, buka port di Windows Firewall:

```cmd
netsh advfirewall firewall add rule name="SQL Forward" dir=in action=allow protocol=TCP localport=1433
```

## Test Koneksi

```cmd
# Test dari host
telnet localhost 1433

# Test dari PowerShell
Test-NetConnection -ComputerName localhost -Port 1433
```

Jika SQL Server ada di komputer yang sama dengan Docker, Anda tidak perlu netsh. Lihat [Panduan Koneksi SQL Server dari Docker](02-Panduan-Koneksi-SQL-Server-dari-Docker) untuk skenario lainnya.

---

## Configuration

### Langkah 1: Buka Command Prompt sebagai Administrator

Klik kanan pada Command Prompt dan pilih "Run as administrator".

### Langkah 2: Tambah Port Forward

```bash
netsh interface portproxy add v4tov4 listenport=1433 listenaddress=0.0.0.0 connectport=1433 connectaddress=10.0.0.2
```

Penjelasan parameter:

| Parameter | Nilai | Fungsi |
|-----------|-------|--------|
| listenport | 1433 | Port yang dibuka di host Windows |
| listenaddress | 0.0.0.0 | Menerima koneksi dari semua interface (termasuk Docker) |
| connectport | 1433 | Port SQL Server di remote |
| connectaddress | 10.0.0.2 | IP komputer yang menjalankan SQL Server |

Ganti `10.0.0.2` dengan IP SQL Server Anda.

### Langkah 3: Tambah Firewall Rule (Jika Diperlukan)

```bash
netsh advfirewall firewall add rule name="SQL Port Forward" protocol=TCP dir=in localport=1433 action=allow
```

### Langkah 4: Hexaflate Configuration

Di portal.hexaflate.com, set:

```bash
SQL_SERVER_HOST=host.docker.internal
SQL_SERVER_PORT=1433
```

---

## Verifikasi

### Cek Port Forward Aktif

```bash
netsh interface portproxy show all
```

Output yang diharapkan:

```bash
Listen on ipv4:             Connect to ipv4:

Address         Port        Address         Port
--------------- ----------  --------------- ----------
0.0.0.0         1433        10.0.0.2        1433
```

### Test Koneksi

Dari PowerShell:

```powershell
Test-NetConnection -ComputerName localhost -Port 1433
```

---

## Management

### Menghapus Port Forward

```cmd
netsh interface portproxy delete v4tov4 listenport=1433 listenaddress=0.0.0.0
```

### Menghapus Semua Port Forward

```cmd
netsh interface portproxy reset
```

### Menghapus Firewall Rule

```cmd
netsh advfirewall firewall delete rule name="SQL Port Forward"
```

---

## Catatan Penting

- Konfigurasi netsh bertahan setelah reboot (tidak perlu dijalankan ulang)
- Memerlukan hak Administrator untuk menambah atau menghapus aturan
- Hanya menangani IPv4 ke IPv4
- Berbeda dengan socat di Linux yang perlu dijalankan sebagai service

---

## Troubleshooting

### Port forward tidak bekerja

1. Pastikan Command Prompt dijalankan sebagai Administrator
2. Cek apakah port 1433 sudah digunakan:
   ```cmd
   netstat -an | findstr 1433
   ```
3. Jika ada service lain di port 1433, gunakan port berbeda untuk listenport

### Container tidak bisa connect

1. Pastikan menggunakan `host.docker.internal` sebagai host
2. Verifikasi port forward aktif dengan `netsh interface portproxy show all`
3. Cek firewall Windows

### SQL Server remote tidak merespons

1. Pastikan SQL Server di 10.0.0.2 running
2. Pastikan SQL Server mengizinkan remote connections
3. Cek firewall di komputer SQL Server
4. Test koneksi langsung dari host:
   ```cmd
   telnet 10.0.0.2 1433
   ```

### Koneksi lambat atau timeout

1. Cek latency ke SQL Server:
   ```cmd
   ping 10.0.0.2
   ```
2. Pastikan tidak ada packet loss di jaringan

---

## Referensi

- [Panduan Koneksi SQL Server dari Docker](02-Panduan-Koneksi-SQL-Server-dari-Docker) - Panduan lengkap semua skenario
- [Socat Configuration](05-Socat-Configuration) - Alternatif untuk Linux
- [Panduan Setup Backend](06-Panduan-Setup-Backend-Hexaflate) - Setup backend Hexaflate
