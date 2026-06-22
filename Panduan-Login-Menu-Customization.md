# Panduan **Login Menu Customization**

Bagian ini menjelaskan bagaimana **halaman login** bisa dikustomisasi secara fleksibel.

---

![image](https://firebasestorage.googleapis.com/v0/b/hexcate-mother-base.firebasestorage.app/o/assets%2F1766367241364-image.png?alt=media&token=ff545e04-d0c8-40d2-a92d-a6acb278b199)

## Ringkasan Kemampuan Login

Halaman **Login** di Hexaflate bisa:

* Menggunakan **background image**
* Mengganti teks dengan **Markdown** (dirender sebagai *centered paragraph*)
* Mengatur **warna teks**
* Menampilkan, memindahkan, atau menyembunyikan **Customer Service button**

Semua konfigurasi bersifat **screen-level**, khusus login.

---

## A. Masuk ke Pengaturan Login

1. **Panel Admin → Layout Aplikasi**
2. Klik tab **Login**

Di kiri akan tampil **Pratinjau Login**,
di kanan panel konfigurasi.

---

## B. Mengatur Teks Login (Default)

### 1. Teks Konten Login

Di bagian **Teks Konten Login**:

* **Subtitle Login**
  Contoh:
  `Selamat datang di demo Hexaflate.`
* **Deskripsi Login**
  Paragraf penjelasan di bawah subtitle

Digunakan untuk login **tanpa Markdown**.

---

## C. Menggunakan Markdown (Opsional)

### 2. Konten Markdown

Masuk ke bagian **Konten Markdown**:

* Jika diisi, **Markdown akan menggantikan subtitle & deskripsi**
* Markdown dirender sebagai:

  * **Centered paragraph**
  * Cocok untuk teks bebas, link, atau formatting ringan

Contoh Markdown:

```md
### Selamat Datang 👋  
Gunakan nomor demo untuk mencoba fitur aplikasi.
```

> Jika Markdown aktif, teks default diabaikan.

---

## D. Background Login

### 3. Background Login

Masuk ke **Background Login**:

* Masukkan **URL gambar**
* Bisa dikosongkan untuk background default
* Background akan mengisi seluruh layar login

Disarankan:

* Gambar vertikal
* Kontras cukup agar teks tetap terbaca

---

## E. Warna Teks

### 4. Warna Teks Login Default

* Mengatur warna:

  * Judul
  * Subtitle
  * Deskripsi

### 5. Warna Teks Markdown

* Digunakan jika **Markdown aktif**
* Terpisah dari warna teks default

Ini penting agar teks tetap kontras dengan background image.

---

## F. Tombol Customer Service

### 6. Tombol Customer Service

Masuk ke **Tombol Customer Service**:

#### a. Aktif / Nonaktif

* Toggle **Tampilkan Tombol**
* Jika dimatikan → tombol tidak muncul sama sekali

#### b. Posisi Tombol

Pilih salah satu:

* **Kiri Atas**
* **Kanan Atas**
* **Kiri Bawah**
* **Kanan Bawah**

Perubahan langsung terlihat di preview login (clear cache jika tidak berubah)

![image](https://firebasestorage.googleapis.com/v0/b/hexcate-mother-base.firebasestorage.app/o/assets%2F1766367256359-image.png?alt=media&token=8cc09aa4-8c87-4e3a-8940-c21a7d664592)

---

## G. Simpan & Publish

1. Pastikan tidak ada peringatan *belum disimpan*
2. Klik **Publish**
