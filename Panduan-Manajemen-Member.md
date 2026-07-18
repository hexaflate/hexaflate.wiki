# Panduan **Member Management**

Modul ini digunakan admin untuk **melihat, memverifikasi, dan mengamankan akun member** secara detail. Semua aksi bersifat administratif dan tidak muncul di sisi user.

---

## Akses Halaman

1. Masuk ke **Panel Admin**
2. Pilih menu **Member Management**
3. Klik tombol **Detail** pada salah satu member

---

## Ringkasan Fitur di Detail Member

### 1. **Informasi Dasar Member**

Tab **Detail**

* Data identitas: nama, kode member, alamat
* Status akun: **Aktif / Nonaktif**
* Role: Admin / Member
* Saldo, level, upline, markup

Fungsi: *read-only reference* untuk admin.

![Informasi Dasar Member](assets/member-info-dasar.png)

![Informasi Akun Member](assets/member-akun-info.png)

---

### 2. **Device Session Management**

Tab **Session**

* Menampilkan daftar perangkat yang pernah login

  * Nomor HP
  * Device model
  * IMEI
  * Tanggal login
* Status perangkat:

  * **Aman**
  * **Tidak Aman**

Aksi admin:

* **Mark as Unsafe** → memaksa logout / flag security
* **Keluar** → revoke session aktif

Digunakan untuk:

* Deteksi Multiple Device
* Pengamanan jika device mencurigakan

![Device Session Management](assets/member-session.png)

---

### 3. **Identity Verification (KYC)**

Tab **Verification**

* Menampilkan dokumen:

  * **KTP**
  * **Selfie**
* Status per dokumen:

  * Pending
  * Verified
  * Rejected

Aksi admin per dokumen:

* **Verify**
* **Process**
* **Reject**

Catatan:

* Status KTP dan Selfie **independent**
* Admin bisa memverifikasi satu tanpa yang lain

![Identity Verification (KYC)](assets/member-verification.png)

---

### 4. **Referral Management**

Tab **Referral**

* Menampilkan:

  * Kode referral aktif
* Jika belum ada:

  * Status: *Member belum memiliki kode referral*

![Referral Management](assets/member-referral.png)

