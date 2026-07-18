# Panduan Global Config & Welcome Poster

Kustomisasi Global UI & **Welcome Poster**

---

## Tujuan

Melakukan konfigurasi **global (aplikasi-wide)**, meliputi:

* Mengatur **rounded corner (border radius)** seluruh aplikasi
* Menambahkan **Welcome Poster**
* Welcome Poster bisa memakai **navigasi yang sama** seperti Menu & Banner (Route / WebView / URL)

---

## A. Masuk ke Global Config

1. **Panel Admin → Layout Aplikasi**
2. Klik tab **Global Config**

Semua pengaturan di sini bersifat **global**, berlaku ke seluruh layar & widget.

![Global Config - Overview](assets/global-config-overview.png)

---

## B. Mengatur Rounded Corner Global

### 1. Pengaturan Global

Di bagian **Pengaturan Global**:

* **Border Radius**

  * Contoh: `30px`

![Border Radius Global - Pengaturan Global](assets/global-border-radius.png)

---

## C. Menambahkan Welcome Poster

### 2. Buka Welcome Poster

Scroll ke bagian **Welcome Poster**.

![Welcome Poster Section](assets/global-config-welcome.png)

Welcome Poster biasanya tampil:

* Saat user pertama kali masuk
* Atau sebagai highlight awal (tergantung konfigurasi client)

---

### 3. Atur Gambar & Judul

#### a. URL Gambar

![URL Gambar Field](assets/global-url-gambar.png)

Isi **URL Gambar**:

```
https://api.hexaflate.com/assets/xxxx.jpg
```

Bisa upload dari asset Hexaflate.

#### b. Judul

![Judul Field](assets/global-judul.png)

Contoh:

```
Welcome
```

Judul ini tampil sebagai overlay / caption poster.

---

## D. Navigasi Welcome Poster

Welcome Poster **tidak berdiri sendiri**, ia memakai sistem navigasi yang sama seperti:

* Menu Grid
* Banner Slider

### 4. Pilih Route

![Navigasi - Route Options](assets/global-navigasi.png)

Pada field **Route**, pilih salah satu:

#### Opsi 1: WebView (contoh di gambar)

* Route: **WebView**
* Konfigurasi WebView:

  * **URL**: `https://hexaflate.com`
  * **Judul**: `Hexaflate`
  * (Opsional) Centang **Sertakan Auth Header**
  * Custom Headers (JSON) jika dibutuhkan

---

#### Opsi 2: Route Internal

Bisa juga pilih:

* Produk
* Deposit
* Profil
* dll

Sama persis seperti konfigurasi navigasi banner.

---

#### Opsi 3: Tidak Ada

Jika ingin Welcome Poster **hanya visual**:

* Pilih *Tidak Ada*
* Tidak ada aksi saat diklik

---

## E. Simpan & Publish

1. Pastikan tidak ada warning *perubahan belum disimpan*
2. Klik **Publish**

---

## Hasil Akhir

* Rounded corner konsisten di seluruh aplikasi
* Welcome Poster tampil dengan gambar & judul
* Klik Welcome Poster bisa:

  * Buka WebView
  * Masuk halaman internal
  * Atau hanya sebagai visual
* Sistem navigasi **reuse**, tidak perlu konfigurasi ulang

