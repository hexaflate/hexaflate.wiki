# Hexaflate - Daftar Isi

Dokumentasi lengkap untuk setup dan penggunaan Hexaflate - aplikasi mobile untuk sistem Otomax.

---

## Panduan Utama

### Persiapan Awal

1. [Introduction](Introduction) - Pengenalan Hexaflate dan fitur-fiturnya
2. [Panduan Setup Backend Hexaflate](Panduan-Setup-Backend-Hexaflate) - Setup server backend dengan Docker
3. [Panduan Setup Redis Docker Container](Panduan-Setup-Redis-Docker-Container) - Konfigurasi Redis untuk caching

### Networking dan Konektivitas SQL Server

4. [Panduan Koneksi SQL Server dari Docker](Panduan-Koneksi-SQL-Server-dari-Docker) - Panduan lengkap menghubungkan Docker ke SQL Server (baca ini dulu)
5. [Cek Docker Bridge IP](Cek-Docker-Bridge-IP) - Untuk SQL Server di host yang sama (Linux)
6. [Netsh Configuration](Netsh-Configuration) - Port forwarding di Windows untuk SQL Server remote
7. [Socat Configuration](Socat-Configuration) - Port forwarding di Linux untuk SQL Server remote

### Reverse Proxy dan Domain

8. [Panduan Setup Cloudflare Tunnel](Panduan-Setup-Cloudflare-Tunnel) - Expose backend ke internet tanpa port forwarding
9. [Panduan Setup Nginx Proxy Manager](Panduan-Setup-Nginx-Proxy-Manager) - Reverse proxy dengan SSL certificate

### Build dan Deployment

10. [Panduan Build Aplikasi Hexaflate](Panduan-Build-Aplikasi-Hexaflate) - Build aplikasi Android dengan Firebase
11. [Panduan Web Report Deployment](Panduan-Web-Report-Deployment) - Deploy web report dengan Github Pages

---

## Urutan Setup yang Disarankan

Untuk setup baru, ikuti urutan berikut:

1. Setup Redis terlebih dahulu
2. Tentukan skenario koneksi SQL Server Anda (baca Panduan Koneksi SQL Server dari Docker)
3. Konfigurasi koneksi SQL Server sesuai skenario (Bridge IP / Netsh / Socat)
4. Jalankan backend Hexaflate
5. Setup reverse proxy (Cloudflare Tunnel atau Nginx Proxy Manager)
6. Build aplikasi Android
7. Deploy web report (opsional)

---

## Bantuan

- Telegram/WhatsApp: +6285128074595
- Website: [hexaflate.com](https://hexaflate.com)
