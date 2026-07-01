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

![image](https://firebasestorage.googleapis.com/v0/b/hexcate-mother-base.firebasestorage.app/o/assets%2F1766368766919-image.png?alt=media&token=1745c3b9-47d9-404d-ba7c-99f7ba6365d4)

![image](https://firebasestorage.googleapis.com/v0/b/hexcate-mother-base.firebasestorage.app/o/assets%2F1766368781759-image.png?alt=media&token=cb22c61b-90b7-41ac-8279-fdd336db3ae3)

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

![image](https://firebasestorage.googleapis.com/v0/b/hexcate-mother-base.firebasestorage.app/o/assets%2F1766368800254-image.png?alt=media&token=e8ddb51d-66a7-4cda-940a-feaccb8ff20c)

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

![image](https://firebasestorage.googleapis.com/v0/b/hexcate-mother-base.firebasestorage.app/o/assets%2F1766368833417-image.png?alt=media&token=895a8fa0-0592-41c8-8faa-993cdd424788)

---

### 4. **Referral Management**

Tab **Referral**

* Menampilkan:

  * Kode referral aktif
* Jika belum ada:

  * Status: *Member belum memiliki kode referral*

![image](https://firebasestorage.googleapis.com/v0/b/hexcate-mother-base.firebasestorage.app/o/assets%2F1766368845137-image.png?alt=media&token=9a9ee4cd-5ab9-414b-a1c2-c665a442bfec)