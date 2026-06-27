# Panduan Public API untuk Extension

Dokumen ini ditujukan untuk developer yang ingin membuat extension, dashboard eksternal, bot, middleware, atau layanan tambahan yang terhubung ke backend Hexaflate.

API ini adalah boundary resmi untuk integrasi. Jangan membaca database Otomax atau database Hexaflate langsung dari extension kecuali extension tersebut memang komponen internal yang dikelola oleh owner server.

---

## Base URL

Gunakan URL backend yang sama dengan aplikasi mobile.

```text
https://backend-domain-anda.com
```

Contoh endpoint penuh:

```text
https://backend-domain-anda.com/products?limit=100&search_term=telkomsel
```

---

## Header Umum

Sebagian besar endpoint user membutuhkan header berikut.

```http
X-Token: <backend-x-token>
Session-Key: <session-key-user>
Auth-Seed: <auth-seed-user>
```

Endpoint yang mengubah data biasanya juga membutuhkan App Check.

```http
X-Firebase-Appcheck: <firebase-app-check-token>
Content-Type: application/json
```

Endpoint monitoring seperti `/health` tidak membutuhkan header session.

Untuk extension third-party, pola yang disarankan adalah extension menerima identitas user dari WebView encrypted authorization, lalu backend extension memanggil API Hexaflate hanya jika memang diberi akses oleh owner server.

---

## Extension Dibuka dari WebView Screen

Extension Hexaflate umumnya dibuka melalui menu dengan route WebView. Jadi extension tidak perlu membuat flow login sendiri. Data user, session, dan token bisa dikirim dari konfigurasi WebView screen arguments.

Di admin panel, buka konfigurasi menu WebView, lalu isi URL dan Custom Headers. Placeholder bisa dipasang di URL maupun header. Saat user membuka WebView, aplikasi mengganti placeholder tersebut dengan nilai session/user yang sedang aktif.

Peringatan: placeholder sensitif seperti `{{session_key}}`, `{{auth_seed}}`, `{{app_check_token}}`, dan `{{x_token}}` hanya boleh dikirim ke URL/domain yang dikenal dan dipercaya. Jangan memasang sensitive header atau query parameter pada URL acak, URL milik pihak yang tidak diverifikasi, atau halaman yang bisa diubah oleh pihak lain.

Placeholder penting untuk extension:

| Placeholder | Isi |
|---|---|
| `{{session_key}}` | Session-Key user aktif. |
| `{{auth_seed}}` | Auth-Seed user aktif. |
| `{{app_check_token}}` | Firebase App Check token dari aplikasi. |
| `{{x_token}}` | X-Token backend. |
| `{{user_id}}` atau `{{kode}}` | ID/kode user. |
| `{{nama}}` | Nama user/toko. |
| `{{email}}` | Email user jika tersedia. |
| `{{saldo}}` | Saldo user. |
| `{{komisi}}` | Komisi user. |
| `{{poin}}` | Poin user. |
| `{{encrypted_authorization}}` | Payload authorization terenkripsi untuk integrasi yang tidak ingin menerima session mentah. |

Contoh mengirim credential lewat URL:

```text
https://extension.example.com/start?user_id={{kode}}&session_key={{session_key}}&auth_seed={{auth_seed}}&app_check={{app_check_token}}
```

Contoh mengirim credential lewat Custom Headers:

```json
{
  "X-User-ID": "{{kode}}",
  "Session-Key": "{{session_key}}",
  "Auth-Seed": "{{auth_seed}}",
  "X-Firebase-Appcheck": "{{app_check_token}}"
}
```

Contoh yang lebih aman untuk third-party extension adalah encrypted authorization:

```json
{
  "Authorization": "{{encrypted_authorization}}"
}
```

Jika extension perlu memanggil API Hexaflate dari server extension, extension bisa menerima nilai tersebut dari WebView, lalu backend extension meneruskannya sebagai header API. Jangan expose token dan session ke halaman publik di luar konteks WebView aplikasi.

---

## Response dan Error

Tidak semua endpoint memakai envelope response yang sama. Ada endpoint yang mengembalikan object, array, atau response pass-through dari Otomax/config.

Pola response sukses yang umum:

```json
{
  "success": true,
  "message": "Operation completed"
}
```

Pola response gagal yang umum:

```json
{
  "success": false,
  "message": "Invalid PIN"
}
```

HTTP status yang perlu ditangani extension:

| Status | Arti |
|---:|---|
| `400` | Body atau query tidak valid. |
| `401` | Token atau session tidak valid. |
| `403` | Akses ditolak. |
| `404` | Data tidak ditemukan. |
| `429` | Rate limit. |
| `503` | Service, database, cache, atau node leader tidak siap. |

Untuk transaksi, jangan retry otomatis hanya karena timeout. Cek status transaksi terlebih dahulu dengan `/history` atau `/details_trx`.

---

## ID Transaksi

Untuk `/trx` dan `/combotrx`, kirim `trxid` sederhana berupa angka. Field ini menerima string, tetapi gunakan angka sederhana untuk menghindari error integrasi.

`trxid` dipakai backend untuk mendeteksi transaksi berulang. Jika `trxid` yang sama dikirim lagi untuk kombinasi transaksi yang sama, misalnya produk dan nomor tujuan yang sama, backend akan menolak transaksi tersebut.

Contoh format aman:

```text
100001
```

Simpan `trxid` di database extension sebelum memanggil API. Untuk transaksi baru, naikkan angka tersebut. Jika request timeout, gunakan `trxid` tersebut untuk rekonsiliasi, bukan membuat transaksi baru tanpa pengecekan.

---

## User dan Profil

### GET /infouser

Mengambil data user dari session yang sedang digunakan.

Headers:

```http
X-Token: <backend-x-token>
Session-Key: <session-key-user>
Auth-Seed: <auth-seed-user>
```

Request:

```http
GET /infouser HTTP/1.1
```

Response example:

```json
{
  "kode": "RS001",
  "nama": "Toko Contoh",
  "nama_pemilik": "Budi",
  "alamat": "Jl. Contoh No. 1",
  "email": "budi@example.com",
  "saldo": 1250000,
  "kode_level": "DLR"
}
```

Catatan: field dapat mengikuti struktur data reseller pada instalasi Otomax.

### GET /senders

Mengambil nomor pengirim/sender yang terdaftar untuk user.

Headers:

```http
X-Token: <backend-x-token>
Session-Key: <session-key-user>
Auth-Seed: <auth-seed-user>
```

Request:

```http
GET /senders HTTP/1.1
```

Response example:

```json
[
  {
    "pengirim": "08123456789",
    "tipe_pengirim": "S",
    "kode_reseller": "RS001"
  }
]
```

### PATCH /updateinfo

Mengubah informasi profil user. Semua field body bersifat optional; kirim hanya field yang ingin diubah.

Headers:

```http
X-Token: <backend-x-token>
Session-Key: <session-key-user>
Auth-Seed: <auth-seed-user>
X-Firebase-Appcheck: <firebase-app-check-token>
Content-Type: application/json
```

Request:

```http
PATCH /updateinfo HTTP/1.1
```

Body:

```json
{
  "nama_toko": "Toko Baru",
  "nama_pemilik": "Budi Santoso",
  "email": "budi.santoso@example.com",
  "alamat": "Jl. Baru No. 10"
}
```

Response example:

```json
{
  "success": true,
  "message": "User information updated successfully"
}
```

### POST /addsender

Menambahkan nomor sender ke akun user. OTP harus sudah tersedia dari flow aplikasi yang berlaku.

Headers:

```http
X-Token: <backend-x-token>
Session-Key: <session-key-user>
Auth-Seed: <auth-seed-user>
X-Firebase-Appcheck: <firebase-app-check-token>
Content-Type: application/json
```

Request:

```http
POST /addsender HTTP/1.1
```

Body:

```json
{
  "number": "628123456789",
  "otp": "123456"
}
```

Response example:

```json
{
  "success": true,
  "message": "Nomor berhasil ditambahkan"
}
```

Error response examples:

```json
{
  "success": false,
  "message": "OTP tidak valid"
}
```

```json
{
  "success": false,
  "message": "Nomor HP sudah terdaftar di akun lain"
}
```

---

## PIN

### POST /invokepin

Meminta PIN untuk nomor milik user. Nomor harus terdaftar pada akun session tersebut.

Headers:

```http
X-Token: <backend-x-token>
Session-Key: <session-key-user>
Auth-Seed: <auth-seed-user>
X-Firebase-Appcheck: <firebase-app-check-token>
Content-Type: application/json
```

Body:

```json
{
  "number": "628123456789"
}
```

Response example:

```json
{
  "success": true,
  "message": "PIN sent successfully"
}
```

Error response example:

```json
{
  "success": false,
  "message": "Number not registered for this user"
}
```

### POST /validatepin

Memvalidasi PIN user.

Headers:

```http
X-Token: <backend-x-token>
Session-Key: <session-key-user>
Auth-Seed: <auth-seed-user>
X-Firebase-Appcheck: <firebase-app-check-token>
Content-Type: application/json
```

Body:

```json
{
  "pin": "123456"
}
```

Response example:

```json
{
  "success": true,
  "message": "PIN is valid"
}
```

Invalid response example:

```json
{
  "success": false,
  "message": "Invalid PIN"
}
```

### POST /changepin

Mengubah PIN user. PIN harus 6 digit angka.

Headers:

```http
X-Token: <backend-x-token>
Session-Key: <session-key-user>
Auth-Seed: <auth-seed-user>
X-Firebase-Appcheck: <firebase-app-check-token>
Content-Type: application/json
```

Body:

```json
{
  "pin": "654321"
}
```

Response example:

```json
{
  "success": true,
  "message": "PIN updated successfully"
}
```

Invalid response example:

```json
{
  "success": false,
  "message": "PIN must be 6 digits"
}
```

---

## Produk dan Operator

### GET /products

Mengambil daftar produk dan harga final untuk user session.

Headers:

```http
X-Token: <backend-x-token>
Session-Key: <session-key-user>
Auth-Seed: <auth-seed-user>
```

Query parameters:

| Parameter | Tipe | Wajib | Keterangan |
|---|---|---:|---|
| `operators` | string | Tidak | Kode operator dipisah koma, contoh `TELKOMSEL,INDOSAT`. |
| `limit` | number | Tidak | Batas jumlah produk. |
| `search_term` | string | Tidak | Filter nama/kode produk. |
| `operator_filter` | string | Tidak | Filter operator tambahan. |
| `ignore_free` | boolean | Tidak | Jika `true`, produk gratis dapat diabaikan sesuai konfigurasi. |

Request:

```http
GET /products?operators=TELKOMSEL&limit=50&search_term=data&ignore_free=true HTTP/1.1
```

Response example:

```json
[
  {
    "kode": "TSEL10",
    "nama": "Telkomsel 10.000",
    "harga_jual": 10500,
    "harga_final": 10700,
    "aktif": 1,
    "gangguan": 0,
    "kode_operator": "TELKOMSEL",
    "kosong": 0,
    "harga_tetap": 0,
    "sms_end_user": 1,
    "postpaid": 0,
    "poin": 0,
    "rumus_harga": 0,
    "qty": "1",
    "operator_nama": "Telkomsel"
  }
]
```

### GET /operators

Mengambil data operator.

Headers:

```http
X-Token: <backend-x-token>
Session-Key: <session-key-user>
Auth-Seed: <auth-seed-user>
```

Query parameters:

| Parameter | Tipe | Wajib | Keterangan |
|---|---|---:|---|
| `operators` | string | Tidak | Kode operator dipisah koma. Jika kosong, backend dapat mengembalikan semua operator yang tersedia. |

Request:

```http
GET /operators?operators=TELKOMSEL,INDOSAT HTTP/1.1
```

Response example:

```json
[
  {
    "kode": "TELKOMSEL",
    "nama": "Telkomsel",
    "catatan": "TSEL,TELKOMSEL"
  }
]
```

### GET /operator-list

Mengambil list operator yang dapat dipakai untuk filter produk.

Headers:

```http
X-Token: <backend-x-token>
Session-Key: <session-key-user>
Auth-Seed: <auth-seed-user>
```

Request:

```http
GET /operator-list HTTP/1.1
```

Response example:

```json
[
  {
    "kode": "TELKOMSEL",
    "nama": "Telkomsel"
  },
  {
    "kode": "INDOSAT",
    "nama": "Indosat"
  }
]
```

---

## Transaksi

### POST /check

Melakukan pengecekan produk/tagihan sebelum transaksi.

Headers:

```http
X-Token: <backend-x-token>
Session-Key: <session-key-user>
Auth-Seed: <auth-seed-user>
X-Firebase-Appcheck: <firebase-app-check-token>
Content-Type: application/json
```

Body:

```json
{
  "product": "PLNPOSTPAID",
  "destination": "535312345678",
  "val": "optional_value"
}
```

Response example:

```json
{
  "success": true,
  "message": "Check successful",
  "data": {
    "destination": "535312345678",
    "product": "PLNPOSTPAID",
    "customer_name": "BUDI",
    "amount": 150000,
    "admin": 2500,
    "total": 152500
  }
}
```

### POST /trx

Membuat transaksi produk.

Headers:

```http
X-Token: <backend-x-token>
Session-Key: <session-key-user>
Auth-Seed: <auth-seed-user>
X-Firebase-Appcheck: <firebase-app-check-token>
Content-Type: application/json
```

Body:

```json
{
  "combo_code": null,
  "destination": "628123456789",
  "last_destination": null,
  "product": "TSEL10",
  "trxid": "100001",
  "val": null
}
```

Response example:

```json
{
  "success": true,
  "message": "Transaction submitted",
  "data": {
    "kode": "1234567890",
    "trxid": "100001",
    "status": "PENDING",
    "product": "TSEL10",
    "destination": "628123456789"
  }
}
```

### POST /combotrx

Membuat transaksi combo. Beberapa flow memakai header tambahan `Product`.

Headers:

```http
X-Token: <backend-x-token>
Session-Key: <session-key-user>
Auth-Seed: <auth-seed-user>
X-Firebase-Appcheck: <firebase-app-check-token>
Product: <kode-produk>
Content-Type: application/json
```

Body:

```json
{
  "destination": "628123456789",
  "product": "TSEL10",
  "trxid": "100002",
  "val": "optional_value"
}
```

Response example:

```json
{
  "success": true,
  "message": "Combo transaction submitted",
  "data": {
    "trxid": "100002",
    "status": "PENDING"
  }
}
```

### GET /history

Mengambil riwayat transaksi user.

Headers:

```http
X-Token: <backend-x-token>
Session-Key: <session-key-user>
Auth-Seed: <auth-seed-user>
```

Query parameters:

| Parameter | Tipe | Wajib | Keterangan |
|---|---|---:|---|
| `cursor` | string | Tidak | Cursor halaman berikutnya. |
| `page_size` | number | Tidak | Jumlah data per halaman, contoh `30`. |
| `tgl_start` | string | Tidak | Tanggal awal filter. |
| `tgl_end` | string | Tidak | Tanggal akhir filter. |
| `status` | string | Tidak | Filter status transaksi. |
| `dest` | string | Tidak | Filter tujuan. |

Request:

```http
GET /history?page_size=30&status=&dest= HTTP/1.1
```

Response example:

```json
{
  "data": [
    {
      "kode": "1234567890",
      "tanggal": "2026-06-27 10:00:00",
      "produk": "TSEL10",
      "tujuan": "628123456789",
      "status": "SUKSES",
      "harga": 10700,
      "sn": "SN123456"
    }
  ],
  "next_cursor": "cursor-value",
  "has_more": true
}
```

### GET /details_trx

Mengambil detail transaksi.

Headers:

```http
X-Token: <backend-x-token>
Session-Key: <session-key-user>
Auth-Seed: <auth-seed-user>
```

Query parameters:

| Parameter | Tipe | Wajib | Keterangan |
|---|---|---:|---|
| `kode` | string | Ya jika `kode_inbox` kosong | Kode transaksi. |
| `kode_inbox` | string | Tidak | Kode inbox jika detail dicari dari inbox. |

Request:

```http
GET /details_trx?kode=1234567890 HTTP/1.1
```

Response example:

```json
{
  "kode": "1234567890",
  "status": "SUKSES",
  "produk": "TSEL10",
  "tujuan": "628123456789",
  "harga": 10700,
  "serial_number": "SN123456",
  "message": "Transaksi sukses"
}
```

### GET /receipt

Mengambil receipt transaksi.

Headers:

```http
X-Token: <backend-x-token>
Session-Key: <session-key-user>
Auth-Seed: <auth-seed-user>
```

Query parameters:

| Parameter | Tipe | Wajib | Keterangan |
|---|---|---:|---|
| `kode` | string | Ya | Kode transaksi. |

Request:

```http
GET /receipt?kode=1234567890 HTTP/1.1
```

Response example:

```json
{
  "success": true,
  "data": {
    "title": "Struk Transaksi",
    "kode": "1234567890",
    "tanggal": "2026-06-27 10:00:00",
    "produk": "TSEL10",
    "tujuan": "628123456789",
    "status": "SUKSES",
    "sn": "SN123456",
    "total": 10700
  }
}
```

---

## Tiket Deposit

### POST /tiket

Membuat tiket deposit.

Headers:

```http
X-Token: <backend-x-token>
Session-Key: <session-key-user>
Auth-Seed: <auth-seed-user>
X-Firebase-Appcheck: <firebase-app-check-token>
Content-Type: application/json
```

Body:

```json
{
  "nominal": 100000
}
```

Response example:

```json
{
  "success": true,
  "message": "Tiket berhasil dibuat",
  "data": {
    "kode_tiket": "TKT12345",
    "nominal": 100000,
    "total_transfer": 100123,
    "status": "PENDING"
  }
}
```

### GET /tiketstatus

Mengecek status tiket deposit.

Headers:

```http
X-Token: <backend-x-token>
Session-Key: <session-key-user>
Auth-Seed: <auth-seed-user>
```

Query parameters:

| Parameter | Tipe | Wajib | Keterangan |
|---|---|---:|---|
| `tikets` | string | Ya | Satu atau beberapa kode tiket dipisah koma. |

Request:

```http
GET /tiketstatus?tikets=TKT12345,TKT12346 HTTP/1.1
```

Response example:

```json
[
  {
    "kode_tiket": "TKT12345",
    "nominal": 100000,
    "status": "PENDING"
  }
]
```

---

## Saldo, Mutasi, Poin, Komisi, Hadiah

### GET /balanceid

Mengambil saldo user.

Headers:

```http
X-Token: <backend-x-token>
Session-Key: <session-key-user>
Auth-Seed: <auth-seed-user>
```

Response example:

```json
{
  "balance": 1250000,
  "id": "RS001"
}
```

### POST /balancetransfer

Transfer saldo ke reseller lain.

Headers:

```http
X-Token: <backend-x-token>
Session-Key: <session-key-user>
Auth-Seed: <auth-seed-user>
X-Firebase-Appcheck: <firebase-app-check-token>
Content-Type: application/json
```

Body:

```json
{
  "destination": "RS002",
  "val": "100000"
}
```

Response example:

```json
{
  "success": true,
  "message": "Balance transfer submitted",
  "data": {
    "destination": "RS002",
    "amount": 100000,
    "status": "PENDING"
  }
}
```

### GET /estatement

Mengambil mutasi saldo user.

Headers:

```http
X-Token: <backend-x-token>
Session-Key: <session-key-user>
Auth-Seed: <auth-seed-user>
```

Query parameters:

| Parameter | Tipe | Wajib | Keterangan |
|---|---|---:|---|
| `cursor` | string | Tidak | Cursor halaman berikutnya. |
| `page_size` | number | Tidak | Jumlah data per halaman. |
| `tgl_start` | string | Tidak | Tanggal awal. |
| `tgl_end` | string | Tidak | Tanggal akhir. |
| `keterangan` | string | Tidak | Filter keterangan. |

Request:

```http
GET /estatement?page_size=30&keterangan= HTTP/1.1
```

Response example:

```json
{
  "data": [
    {
      "tanggal": "2026-06-27 10:00:00",
      "keterangan": "TRX TSEL10 628123456789",
      "debet": 10700,
      "kredit": 0,
      "saldo_akhir": 1250000
    }
  ],
  "next_cursor": "cursor-value",
  "has_more": true
}
```

### GET /poinid

Mengambil jumlah poin user.

Headers:

```http
X-Token: <backend-x-token>
Session-Key: <session-key-user>
Auth-Seed: <auth-seed-user>
```

Response example:

```json
{
  "id": "RS001",
  "poin": 2500
}
```

### POST /poinexchange

Menukar poin.

Headers:

```http
X-Token: <backend-x-token>
Session-Key: <session-key-user>
Auth-Seed: <auth-seed-user>
X-Firebase-Appcheck: <firebase-app-check-token>
Content-Type: application/json
```

Body:

```json
{
  "poin": 1000
}
```

Response example:

```json
{
  "success": true,
  "message": "Poin exchange submitted",
  "data": {
    "poin": 1000,
    "status": "PENDING"
  }
}
```

### GET /poininfo

Mengambil informasi aturan penukaran poin.

Headers:

```http
X-Token: <backend-x-token>
```

Response example:

```json
{
  "enabled": true,
  "rate": 1,
  "minimum_exchange": 1000,
  "description": "1000 poin dapat ditukar sesuai konfigurasi server"
}
```

### GET /komisi

Mengambil jumlah komisi user.

Headers:

```http
X-Token: <backend-x-token>
Session-Key: <session-key-user>
Auth-Seed: <auth-seed-user>
```

Response example:

```json
{
  "id": "RS001",
  "komisi": 50000
}
```

### POST /tukarkomisi

Menukar komisi.

Headers:

```http
X-Token: <backend-x-token>
Session-Key: <session-key-user>
Auth-Seed: <auth-seed-user>
X-Firebase-Appcheck: <firebase-app-check-token>
Content-Type: application/json
```

Body:

```json
{
  "val": "50000"
}
```

Response example:

```json
{
  "success": true,
  "message": "Commission exchange submitted",
  "data": {
    "amount": 50000,
    "status": "PENDING"
  }
}
```

### GET /list_hadiah

Mengambil daftar hadiah.

Headers:

```http
X-Token: <backend-x-token>
Session-Key: <session-key-user>
Auth-Seed: <auth-seed-user>
```

Response example:

```json
[
  {
    "id": 1,
    "nama": "Voucher Belanja",
    "poin": 1000,
    "aktif": true
  }
]
```

### POST /hadiah_exchange

Menukar hadiah.

Headers:

```http
X-Token: <backend-x-token>
Session-Key: <session-key-user>
Auth-Seed: <auth-seed-user>
X-Firebase-Appcheck: <firebase-app-check-token>
Content-Type: application/json
```

Body:

```json
{
  "hadiah_id": 1
}
```

Response example:

```json
{
  "success": true,
  "message": "Hadiah exchange submitted",
  "data": {
    "hadiah_id": 1,
    "status": "PENDING"
  }
}
```

### GET /check_exchanged_hadiah

Mengecek hadiah yang sudah ditukar user.

Headers:

```http
X-Token: <backend-x-token>
Session-Key: <session-key-user>
Auth-Seed: <auth-seed-user>
```

Response example:

```json
[
  {
    "hadiah_id": 1,
    "nama": "Voucher Belanja",
    "status": "PENDING",
    "created_at": "2026-06-27 10:00:00"
  }
]
```

---

## Referral dan Downline

### POST /refreg

Mendaftarkan kode referral.

Headers:

```http
X-Token: <backend-x-token>
Session-Key: <session-key-user>
Auth-Seed: <auth-seed-user>
X-Firebase-Appcheck: <firebase-app-check-token>
Content-Type: application/json
```

Body:

```json
{
  "referral": "REFCODE123",
  "markup": 5
}
```

Response example:

```json
{
  "success": true,
  "message": "Referral registered successfully"
}
```

### GET /referral

Mengambil daftar kode referral user.

Headers:

```http
X-Token: <backend-x-token>
Session-Key: <session-key-user>
Auth-Seed: <auth-seed-user>
```

Response example:

```json
[
  {
    "id": "RS001",
    "referal": "REFCODE123",
    "markup": 5
  }
]
```

### POST /refdel

Menghapus kode referral.

Headers:

```http
X-Token: <backend-x-token>
Session-Key: <session-key-user>
Auth-Seed: <auth-seed-user>
X-Firebase-Appcheck: <firebase-app-check-token>
Content-Type: application/json
```

Body:

```json
{
  "referral": "REFCODE123"
}
```

Response example:

```json
{
  "success": true,
  "message": "Referral deleted successfully"
}
```

### GET /listDownline

Mengambil daftar downline dari referral user.

Headers:

```http
X-Token: <backend-x-token>
Session-Key: <session-key-user>
Auth-Seed: <auth-seed-user>
```

Response example:

```json
[
  {
    "id": "RS010",
    "nama": "Downline 1",
    "referal": "REFCODE123",
    "markup": 5
  }
]
```

### GET /revrefcheck

Mengecek pemilik atau status kode referral.

Headers:

```http
X-Token: <backend-x-token>
Session-Key: <session-key-user>
Auth-Seed: <auth-seed-user>
```

Query parameters:

| Parameter | Tipe | Wajib | Keterangan |
|---|---|---:|---|
| `referral` | string | Ya | Kode referral yang dicek. |

Request:

```http
GET /revrefcheck?referral=REFCODE123 HTTP/1.1
```

Response example:

```json
{
  "exists": true,
  "id": "RS001",
  "referral": "REFCODE123"
}
```

---

## Piutang

### POST /piutang

Menambahkan data piutang customer.

Headers:

```http
X-Token: <backend-x-token>
Session-Key: <session-key-user>
Auth-Seed: <auth-seed-user>
X-Firebase-Appcheck: <firebase-app-check-token>
Content-Type: application/json
```

Body example:

```json
{
  "nama": "Customer A",
  "nomor": "628123456789",
  "amount": 50000,
  "description": "Pulsa belum dibayar",
  "due_date": "2026-07-01"
}
```

Response example:

```json
{
  "success": true,
  "message": "Piutang added successfully",
  "data": {
    "id": "piutang-id"
  }
}
```

### GET /piutang

Mengambil daftar piutang.

Headers:

```http
X-Token: <backend-x-token>
Session-Key: <session-key-user>
Auth-Seed: <auth-seed-user>
```

Response example:

```json
[
  {
    "id": "piutang-id",
    "nama": "Customer A",
    "nomor": "628123456789",
    "amount": 50000,
    "paid_amount": 0,
    "status": "unpaid",
    "due_date": "2026-07-01"
  }
]
```

### PUT /piutang/prolong

Memperpanjang jatuh tempo piutang.

Body example:

```json
{
  "id": "piutang-id",
  "due_date": "2026-07-15"
}
```

Response example:

```json
{
  "success": true,
  "message": "Piutang prolonged successfully"
}
```

### PUT /piutang/pay

Mencatat pembayaran piutang.

Body example:

```json
{
  "id": "piutang-id",
  "amount": 50000
}
```

Response example:

```json
{
  "success": true,
  "message": "Piutang paid successfully"
}
```

### DELETE /piutang

Menghapus piutang.

Query/body example:

```json
{
  "id": "piutang-id"
}
```

Response example:

```json
{
  "success": true,
  "message": "Piutang deleted successfully"
}
```

---

## Bookkeeping

### POST /bookkeeping

Menambahkan catatan bookkeeping.

Headers:

```http
X-Token: <backend-x-token>
Session-Key: <session-key-user>
Auth-Seed: <auth-seed-user>
X-Firebase-Appcheck: <firebase-app-check-token>
Content-Type: application/json
```

Body example:

```json
{
  "type": "expense",
  "category": "operasional",
  "amount": 25000,
  "description": "Biaya parkir",
  "date": "2026-06-27"
}
```

Response example:

```json
{
  "success": true,
  "message": "Entry added successfully",
  "data": {
    "id": "entry-id"
  }
}
```

### GET /bookkeeping

Mengambil daftar bookkeeping.

Headers:

```http
X-Token: <backend-x-token>
Session-Key: <session-key-user>
Auth-Seed: <auth-seed-user>
```

Response example:

```json
[
  {
    "id": "entry-id",
    "type": "expense",
    "category": "operasional",
    "amount": 25000,
    "description": "Biaya parkir",
    "date": "2026-06-27"
  }
]
```

### PUT /bookkeeping/update

Mengubah entry bookkeeping.

Body example:

```json
{
  "id": "entry-id",
  "type": "expense",
  "category": "operasional",
  "amount": 30000,
  "description": "Biaya parkir dan tol",
  "date": "2026-06-27"
}
```

Response example:

```json
{
  "success": true,
  "message": "Entry updated successfully"
}
```

### DELETE /bookkeeping

Menghapus entry bookkeeping.

Body example:

```json
{
  "id": "entry-id"
}
```

Response example:

```json
{
  "success": true,
  "message": "Entry deleted successfully"
}
```

### GET /bookkeeping/analytics

Mengambil ringkasan bookkeeping.

Response example:

```json
{
  "income": 250000,
  "expense": 75000,
  "profit": 175000,
  "by_category": [
    {
      "category": "operasional",
      "amount": 75000
    }
  ]
}
```

### GET /bookkeeping/scan-transactions

Melakukan scan transaksi untuk membantu pencatatan bookkeeping.

Response example:

```json
{
  "success": true,
  "message": "Transactions scanned successfully",
  "data": {
    "scanned": 25,
    "created_entries": 10
  }
}
```

---

## Feedback

### POST /feedback

Mengirim feedback dari user atau extension.

Headers:

```http
X-Token: <backend-x-token>
X-Firebase-Appcheck: <firebase-app-check-token>
Content-Type: application/json
```

Body:

```json
{
  "feedback": "Fitur berjalan baik",
  "name": "Budi",
  "user_id": "RS001"
}
```

Response example:

```json
{
  "success": true,
  "message": "Feedback submitted successfully"
}
```

---

## Health dan Analytics

Endpoint di bagian ini umumnya tidak membutuhkan session header.

### GET /health

Basic health check.

Response example:

```json
{
  "status": "healthy",
  "timestamp": "2026-06-27T10:00:00Z"
}
```

### GET /health/db

Health check database.

Response example:

```json
{
  "status": "healthy",
  "database": "connected"
}
```

### GET /health/leader

Status leader cluster.

Response example:

```json
{
  "is_leader": true,
  "server_id": "hostname:8080",
  "message": "This server is the cluster leader"
}
```

### GET /health/pool

Status pool koneksi database.

Response example:

```json
{
  "pool_size": 20,
  "active": 3,
  "idle": 17
}
```

### GET /health/stats

Statistik request backend.

Response example:

```json
{
  "total_requests": 12000,
  "requests_per_minute": 80,
  "uptime_seconds": 86400
}
```

### GET /analytics/sessions

Statistik session per bulan.

Query parameters:

| Parameter | Tipe | Wajib | Keterangan |
|---|---|---:|---|
| `year` | number | Tidak | Tahun, contoh `2026`. |
| `month` | number | Tidak | Bulan `1-12`. |

Response example:

```json
{
  "success": true,
  "data": {
    "year": 2026,
    "month": 6,
    "mobile_app_sessions": 145,
    "total_sessions": 523
  }
}
```

### GET /analytics/transactions

Statistik transaksi per bulan.

Query parameters:

| Parameter | Tipe | Wajib | Keterangan |
|---|---|---:|---|
| `year` | number | Tidak | Tahun. |
| `month` | number | Tidak | Bulan. |

Response example:

```json
{
  "success": true,
  "data": {
    "year": 2026,
    "month": 6,
    "total_transactions": 2400,
    "successful_transactions": 2300,
    "failed_transactions": 100
  }
}
```

### GET /analytics/monthly-summary

Ringkasan analytics bulanan. Jika `month` tidak dikirim, response dapat berisi ringkasan 12 bulan dalam tahun tersebut.

Query parameters:

| Parameter | Tipe | Wajib | Keterangan |
|---|---|---:|---|
| `year` | number | Tidak | Tahun. |
| `month` | number | Tidak | Bulan tertentu. |

Response example:

```json
{
  "success": true,
  "data": [
    {
      "year": 2026,
      "month": 6,
      "sessions": 523,
      "transactions": 2400
    }
  ]
}
```

---

## Minimal Client JavaScript

```js
const baseUrl = "https://backend-domain-anda.com";

async function api(path, options = {}) {
  const response = await fetch(`${baseUrl}${path}`, {
    ...options,
    headers: {
      "X-Token": process.env.HEXAFLATE_X_TOKEN,
      "Session-Key": process.env.HEXAFLATE_SESSION_KEY,
      "Auth-Seed": process.env.HEXAFLATE_AUTH_SEED,
      "Content-Type": "application/json",
      ...options.headers,
    },
  });

  const text = await response.text();
  const body = text ? JSON.parse(text) : null;

  if (!response.ok) {
    throw new Error(body?.message || `Hexaflate API error ${response.status}`);
  }

  return body;
}

const user = await api("/infouser");
const products = await api("/products?limit=100&search_term=telkomsel");
```

---

## Checklist Keamanan Extension

- Jangan expose `X-Token`, `Session-Key`, atau `Auth-Seed` di frontend publik.
- Simpan credential hanya di backend extension atau secure storage yang disetujui owner server.
- Gunakan HTTPS untuk semua request.
- Catat semua transaksi extension dengan `trxid`, user id, IP, timestamp, dan response backend.
- Jangan retry endpoint mutasi tanpa idempotency atau pengecekan status.
- Validasi input user sebelum meneruskan request ke backend Hexaflate.
- Batasi endpoint yang dapat dipanggil extension sesuai kebutuhan bisnis.
