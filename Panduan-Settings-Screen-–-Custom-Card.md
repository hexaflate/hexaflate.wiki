# Panduan **Settings Screen – Custom Card**

Bagian ini melanjutkan konfigurasi **Settings**, fokus pada **menambahkan Custom Card** yang bisa menavigasi user ke menu / screen tertentu.

![image](https://firebasestorage.googleapis.com/v0/b/hexcate-mother-base.firebasestorage.app/o/assets%2F1766367940256-image.png?alt=media&token=e111335d-5500-47c3-88ee-154271804f89)

---

## A. Menambahkan Custom Card

1. **Panel Admin → Layout Aplikasi**
2. Masuk tab **Settings**
3. Pilih section (contoh: **Keamanan**)
4. Klik **+ Tambah Custom Item**

Akan muncul modal **Edit Custom Setting**.

---

## B. Field di Custom Setting

![image](https://firebasestorage.googleapis.com/v0/b/hexcate-mother-base.firebasestorage.app/o/assets%2F1766367954462-image.png?alt=media&token=ca949fa0-aae3-4e33-946d-36aa365a7301)

### 1. Icon

* Pilih ikon dari sistem (outline / filled)
* Ikon tampil di kiri card

Contoh:

* `Settings (Outline)`
* `Shield`
* `Info`

---

### 2. Section

* Menentukan **section tempat card muncul**
* Contoh:

  * Keamanan
  * Notifikasi
  * Akun
  * Tampilan

Card akan otomatis masuk ke section ini.

---

### 3. Judul

* Judul utama card
* Contoh:

  ```
  Custom Setting
  ```

---

### 4. Deskripsi

* Teks kecil di bawah judul
* Opsional, tapi direkomendasikan untuk kejelasan UX

Contoh:

```
Description
```

---

### 5. Route atau URL (Navigasi)

Custom card **harus punya tujuan**. Ada dua opsi:

#### a. Route

* Pilih **route internal**
* Membuka screen baru (stack baru)
* Cocok untuk:

  * Produk
  * Riwayat
  * Halaman internal lain

#### b. URL

* Masukkan URL (WebView / eksternal)
* Cocok untuk:

  * Help Center
  * FAQ
  * CMS page

> Route dan URL bersifat **mutually exclusive**.
> Isi salah satu.

---

### 6. Aktifkan Item

* Toggle **Aktifkan Item**
* Jika nonaktif:

  * Card tidak tampil
  * Konfigurasinya tetap tersimpan

---

## C. Simpan & Atur Urutan

1. Klik **Simpan**
2. Card muncul di section yang dipilih
3. Gunakan **drag & drop** untuk mengatur urutan
4. Bisa dipindahkan ke section lain dengan drag antar section