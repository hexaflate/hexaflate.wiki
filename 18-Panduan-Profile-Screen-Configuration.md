# Panduan **Profile Screen Configuration**

Bagian ini membahas konfigurasi **halaman Profil**, yang bersifat **non-Canvas** dan punya sistem kustomisasi sendiri.

---

## Ringkasan Kapabilitas

Halaman **Profil** dapat dikonfigurasi untuk:

* Mengubah **layout avatar**
* Mengganti **ikon avatar**
* Menentukan **kartu informasi** yang tampil + urutannya
* Menambah **action button** (mirip Canvas action button)
* Mengaktifkan / menonaktifkan **Settings button**
* Menampilkan **banner jaringan / MLM**

---

## A. Masuk ke Profile

1. **Panel Admin → Layout Aplikasi**
2. Klik tab **Profil**
3. Lihat **Pratinjau Halaman Profil** di kiri

---

## B. Pengaturan Avatar

### 1. Layout Avatar

Pilih salah satu **Layout Avatar**:

* **Center Stack**
  Avatar di tengah, teks di bawah
* **Left Aligned**
  Avatar kiri, teks kanan
* **Right Aligned**
  Avatar kanan, teks kiri
* **Card Layout**
  Avatar & info di dalam kartu dengan background

Perubahan langsung terlihat di preview.

![image](https://firebasestorage.googleapis.com/v0/b/hexcate-mother-base.firebasestorage.app/o/assets%2F1766367718809-image.png?alt=media&token=508a3b86-a683-466c-b0f6-6fa1c8f6f2bc)

---

### 2. Ikon Avatar

* Pilih ikon default (contoh: **Person**)
* Digunakan jika user tidak punya foto profil

---

## C. Kartu Informasi

### 3. Kartu Informasi Profil

* Daftar informasi user (contoh: Status Verifikasi, Email, Poin, dll.)
* Fitur:

  * **Drag & drop** untuk ubah urutan
  * Klik ikon **mata** untuk show / hide
* Maksimal **8 kartu aktif**

Ini murni **UI visibility**, bukan akses data.

![image](https://firebasestorage.googleapis.com/v0/b/hexcate-mother-base.firebasestorage.app/o/assets%2F1766367727962-image.png?alt=media&token=c21bab42-3c88-4fac-8083-aa2f4f7fb612)

---

## D. Action Buttons

### 4. Settings Button

* Toggle **Tombol Settings**
* Jika aktif → ikon settings muncul di header profil
* Jika dimatikan → ikon settings hilang

![image](https://firebasestorage.googleapis.com/v0/b/hexcate-mother-base.firebasestorage.app/o/assets%2F1766367736674-image.png?alt=media&token=75242e5d-59fb-4ef7-92e2-41a255f8af8e)

---

### 5. Action Button Tambahan

* Tambah hingga **2 action button**
* Perilaku sama seperti **Canvas Action Button**
* Bisa diarahkan ke:

  * Rute internal
  * Layar
  * URL / WebView

Contoh use case:

* Ganti **Settings** dengan **Edit Profil**
* Tambah tombol **Bantuan**
* Tambah shortcut **Riwayat**

---

## E. Opsi Tampilan Tambahan

### 6. Banner Jaringan

* Toggle **Banner Jaringan**
* Digunakan untuk:

  * MLM
  * Referral
  * Downline info
* Bisa diaktifkan atau disembunyikan

---

## F. Catatan Penting (Cache)

Perubahan profil:

* Mengikuti **cycle cache**
* Bisa perlu:

  * Restart aplikasi
  * Clear cache manual

Ini normal untuk screen non-Canvas.
