# Panduan **Deposit Screen Customization**

Fokus: mengatur **nominal deposit** dan **Syarat & Ketentuan** menggunakan **teks biasa** atau **Markdown**.

---

## A. Masuk ke Deposit

1. **Panel Admin → Layout Aplikasi**
2. Klik tab **Deposit**
3. Lihat **Pratinjau Menu Deposit** di kiri, konfigurasi di kanan

![image](https://firebasestorage.googleapis.com/v0/b/hexcate-mother-base.firebasestorage.app/o/assets%2F1766367482752-image.png?alt=media&token=ab4ef6d5-03aa-4c45-9164-9f5ab4a022be)

---

## B. Balance Card

* **Balance Card** dapat **ditampilkan / disembunyikan**
* Menampilkan saldo user di bagian atas layar deposit
  Tidak memengaruhi logic transaksi, hanya UI.

---

## C. Nominal Deposit

### 1. Nominal Saat Ini

* Daftar chip nominal (contoh: `Rp50K`, `Rp100K`, `Rp200K`, `Rp500K`, `Rp1JT`, `Rp2JT`)
* Klik **✕** untuk menghapus nominal tertentu

### 2. Tambah Nominal Baru

* Isi nominal (angka)
* Klik **+ Tambah**
* Gunakan **Reset ke default** untuk kembali ke set bawaan

> Nominal di sini hanya **preset UI**. User tetap bisa input manual.

---

## D. Syarat & Ketentuan Deposit

Masuk ke bagian **Syarat & Ketentuan**.
Di sini ada **3 mode konten**:

### 1. Default

* Menggunakan konten bawaan aplikasi
* Cocok jika tidak perlu kustomisasi
* Biasanya berisi:

  * Waktu pemrosesan
  * Minimal deposit
  * Keamanan

---

### 2. Markdown URL

* Mengambil konten Markdown dari URL eksternal
* Cocok untuk:

  * CMS
  * Syarat yang sering berubah
* Isi URL Markdown, konten akan dirender otomatis

![image](https://firebasestorage.googleapis.com/v0/b/hexcate-mother-base.firebasestorage.app/o/assets%2F1766367496978-image.png?alt=media&token=830611ee-ee54-4fd0-810e-087779b0ddfa)

---

### 3. Teks Kustom

* Menulis konten langsung di panel admin
* Bisa plain text atau Markdown ringan
* Cocok untuk:

  * White-label
  * Aturan khusus partner

Contoh Markdown:

```md
### Syarat & Ketentuan Deposit
- Minimal deposit Rp10.000
- Proses 1–5 menit
- Kesalahan input nomor bukan tanggung jawab sistem
```

---

## E. Panduan Penggunaan (Info Panel)

Bagian ini bersifat **informasional**:

* Mengingatkan bahwa:

  * Kartu saldo bisa diaktifkan/nonaktifkan
  * Nominal bisa dikustom
  * S&K mendukung default, markdown, atau teks kustom

Tidak memengaruhi perilaku UI.

---

## F. Simpan & Publish

1. Pastikan tidak ada peringatan *belum disimpan*
2. Klik **Publish**
3. Perubahan langsung aktif di aplikasi client
