# Panduan WebView JavaScript Bridge untuk Navigasi

Tutorial lengkap untuk membuat tombol dan link di halaman web (WebView) yang dapat menavigasi ke menu lain di aplikasi Hexaflate.

---

## Apa itu JavaScript Bridge?

JavaScript Bridge memungkinkan halaman web di dalam aplikasi berkomunikasi dengan aplikasi native Flutter. Dengan fitur ini, Anda bisa:

- **Navigasi ke menu lain** (menuId)
- **Buka screen tertentu** (route)
- **Buka WebView baru** (nested webview)
- **Buka submenu** (bottom sheet atau full screen)
- **Buka URL eksternal** (browser)
- **Reload halaman** atau **kembali**

---

## Daftar Action yang Tersedia

| Action | Fungsi | Prioritas |
|--------|--------|-----------|
| `menuId` | Navigasi ke menu berdasarkan ID | 🔥 Tertinggi |
| `navigate` | Navigasi ke Flutter route | ⭐ Tinggi |
| `webview` | Buka WebView baru | ⭐ Tinggi |
| `submenu` | Tampilkan submenu | ⭐ Tinggi |
| `print` | Tampilkan print preview dengan data custom | ⭐ Tinggi |
| `external` | Buka URL di browser eksternal | ✅ Sedang |
| `reload` | Refresh WebView | ✅ Sedang |
| `back` | Kembali/tutup WebView | ✅ Sedang |

### Bonus: URL Parameter Method
Selain JavaScript Bridge, ada cara lebih mudah untuk membuka link eksternal:
- Tambahkan `?newbrowser=ok` di URL untuk otomatis buka di browser eksternal
- **Tidak perlu JavaScript!** Contoh: `<a href="https://google.com?newbrowser=ok">Google</a>`
- Detail lengkap di bagian [Buka URL di Browser Eksternal](#6-buka-url-di-browser-eksternal-external)


---

## Cara Menggunakan JavaScript Bridge

### Template Dasar

Semua action menggunakan format yang sama:

```javascript
window.flutter_inappwebview.callHandler('AppBridge', JSON.stringify({
  action: 'nama_action',
  // parameter lainnya...
}));
```

---

## 1. Navigasi ke Menu Berdasarkan ID (`menuId`)

**Prioritas Tertinggi** - Sama seperti banner dan menu icon!

### Cara Mendapatkan Menu ID

1. Buka **Admin Panel** → **Layout Aplikasi** → **Canvas**
2. Pilih screen yang memiliki menu
3. Klik widget **Grup Menu**
4. Klik **Buka Editor Menu**
5. Copy **ID** dari menu yang ingin dituju

### Contoh HTML + JavaScript

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Navigasi ke Menu</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            padding: 20px;
            background: #f5f5f5;
        }
        .btn {
            display: block;
            width: 100%;
            padding: 15px;
            margin: 10px 0;
            font-size: 16px;
            font-weight: bold;
            color: white;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            border: none;
            border-radius: 8px;
            cursor: pointer;
            text-align: center;
            text-decoration: none;
        }
        .btn:active {
            transform: scale(0.98);
        }
    </style>
</head>
<body>
    <h1>Pilih Menu</h1>
    
    <!-- Tombol navigasi ke menu Pulsa -->
    <button class="btn" onclick="goToMenu('pulsa-menu-001')">
        Beli Pulsa
    </button>
    
    <!-- Tombol navigasi ke menu Data -->
    <button class="btn" onclick="goToMenu('data-menu-002')">
        Beli Paket Data
    </button>
    
    <!-- Link navigasi ke menu Listrik -->
    <a href="#" class="btn" onclick="goToMenu('listrik-menu-003'); return false;">
        Bayar Listrik
    </a>

    <script>
        function goToMenu(menuId) {
            window.flutter_inappwebview.callHandler('AppBridge', JSON.stringify({
                action: 'menuId',
                menuId: menuId,
                title: 'Menu dari WebView' // Optional
            }));
        }
    </script>
</body>
</html>
```


---

## 2. Navigasi ke Flutter Route (`navigate`)

Buka screen tertentu di aplikasi (seperti `/product`, `/history`, `/profile`).

### Contoh HTML + JavaScript

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Navigasi Route</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            padding: 20px;
            background: #f5f5f5;
        }
        .btn {
            display: block;
            width: 100%;
            padding: 15px;
            margin: 10px 0;
            font-size: 16px;
            font-weight: bold;
            color: white;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            border: none;
            border-radius: 8px;
            cursor: pointer;
        }
    </style>
</head>
<body>
    <h1>Navigasi Cepat</h1>
    
    <!-- Navigasi ke screen Product -->
    <button class="btn" onclick="navigateToRoute('/product')">
        Beli Produk
    </button>
    
    <!-- Navigasi ke screen History -->
    <button class="btn" onclick="navigateToRoute('/history')">
        Lihat Riwayat
    </button>
    
    <!-- Navigasi ke screen Product dengan arguments -->
    <button class="btn" onclick="navigateToProductWithOperator()">
        Beli Pulsa Indosat
    </button>

    <script>
        // Navigasi sederhana
        function navigateToRoute(route) {
            window.flutter_inappwebview.callHandler('AppBridge', JSON.stringify({
                action: 'navigate',
                route: route
            }));
        }
        
        // Navigasi dengan arguments
        function navigateToProductWithOperator() {
            window.flutter_inappwebview.callHandler('AppBridge', JSON.stringify({
                action: 'navigate',
                route: '/product',
                args: {
                    operators: ['INDOSAT'],
                    hintText: 'Masukkan nomor Indosat',
                    screenTitle: 'Pulsa Indosat'
                }
            }));
        }
    </script>
</body>
</html>
```

### Route Arguments yang Sering Dipakai

#### Untuk Route `/product`
```javascript
{
    operators: ['TELKOMSEL', 'INDOSAT'],  // Filter operator
    hintText: 'Masukkan nomor HP',        // Hint input
    alphanumeric: false,                   // Input alfanumerik?
    screenTitle: 'Beli Pulsa'              // Judul screen
}
```

#### Untuk Route `/webview`
```javascript
{
    url: 'https://example.com',            // URL yang dibuka
    title: 'Judul WebView'                 // Judul screen
}
```


---

## 3. Buka WebView Baru (`webview`)

Buka halaman web lain di dalam aplikasi (nested webview).

### Contoh HTML + JavaScript

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Buka WebView</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            padding: 20px;
            background: #f5f5f5;
        }
        .btn {
            display: block;
            width: 100%;
            padding: 15px;
            margin: 10px 0;
            font-size: 16px;
            font-weight: bold;
            color: white;
            background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
            border: none;
            border-radius: 8px;
            cursor: pointer;
        }
    </style>
</head>
<body>
    <h1>Link Eksternal</h1>
    
    <!-- Buka halaman promo -->
    <button class="btn" onclick="openWebView('https://example.com/promo', 'Promo Spesial')">
        Lihat Promo
    </button>
    
    <!-- Buka syarat & ketentuan -->
    <button class="btn" onclick="openWebView('https://example.com/terms', 'Syarat & Ketentuan')">
        S&K
    </button>

    <script>
        function openWebView(url, title) {
            window.flutter_inappwebview.callHandler('AppBridge', JSON.stringify({
                action: 'webview',
                url: url,
                title: title
            }));
        }
    </script>
</body>
</html>
```


---

## 4. Tampilkan Submenu (`submenu`)

Tampilkan daftar menu dalam bottom sheet atau full screen.

### Contoh HTML + JavaScript

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Submenu</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            padding: 20px;
            background: #f5f5f5;
        }
        .btn {
            display: block;
            width: 100%;
            padding: 15px;
            margin: 10px 0;
            font-size: 16px;
            font-weight: bold;
            color: white;
            background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
            border: none;
            border-radius: 8px;
            cursor: pointer;
        }
    </style>
</head>
<body>
    <h1>Menu Layanan</h1>
    
    <!-- Bottom Sheet Submenu -->
    <button class="btn" onclick="showBottomSheetSubmenu()">
        Pilih Operator (Bottom Sheet)
    </button>
    
    <!-- Full Screen Submenu -->
    <button class="btn" onclick="showFullScreenSubmenu()">
        Pilih Operator (Full Screen)
    </button>

    <script>
        // Bottom Sheet Submenu
        function showBottomSheetSubmenu() {
            window.flutter_inappwebview.callHandler('AppBridge', JSON.stringify({
                action: 'submenu',
                submenu: {
                    submenuTitle: 'Pilih Operator',
                    submenuStyle: 'bottomSheet',
                    submenuLayout: 'grid',
                    items: [
                        {
                            title: 'Telkomsel',
                            iconUrl: 'https://example.com/icon-telkomsel.png',
                            menuId: 'pulsa-telkomsel-001'
                        },
                        {
                            title: 'Indosat',
                            iconUrl: 'https://example.com/icon-indosat.png',
                            menuId: 'pulsa-indosat-002'
                        },
                        {
                            title: 'XL',
                            iconUrl: 'https://example.com/icon-xl.png',
                            menuId: 'pulsa-xl-003'
                        },
                        {
                            title: 'Tri',
                            iconUrl: 'https://example.com/icon-tri.png',
                            menuId: 'pulsa-tri-004'
                        }
                    ]
                }
            }));
        }
        
        // Full Screen Submenu
        function showFullScreenSubmenu() {
            window.flutter_inappwebview.callHandler('AppBridge', JSON.stringify({
                action: 'submenu',
                submenu: {
                    submenuTitle: 'Pilih Operator',
                    submenuStyle: 'fullScreen',
                    submenuLayout: 'grid',
                    items: [
                        {
                            title: 'Telkomsel',
                            iconUrl: 'https://example.com/icon-telkomsel.png',
                            route: '/product',
                            routeArgs: {
                                operators: ['TELKOMSEL'],
                                screenTitle: 'Pulsa Telkomsel'
                            }
                        },
                        {
                            title: 'Indosat',
                            iconUrl: 'https://example.com/icon-indosat.png',
                            route: '/product',
                            routeArgs: {
                                operators: ['INDOSAT'],
                                screenTitle: 'Pulsa Indosat'
                            }
                        }
                    ]
                }
            }));
        }
    </script>
</body>
</html>
```


---

## 5. Tampilkan Print Preview (`print`)

**BARU!** Tampilkan preview cetak struk/receipt dengan data custom dari WebView. Sangat berguna untuk sistem pembayaran, invoice, atau struk transaksi.

### Struktur Data Print

```javascript
{
    action: 'print',
    printData: {
        // === Data Utama (Required) ===
        id: 'TRX001',                    // ID transaksi / Nomor Resi
        kode_produk: 'PLN20',            // Kode produk
        tujuan: '081234567890',          // Nomor tujuan / No. Meter
        harga: 20000,                    // Harga (integer, rupiah)
        status: 20,                      // Status transaksi (20 = success)
        
        // === Data Opsional ===
        kode: 'TRX001',                  // Kode transaksi (jika berbeda dari id)
        tgl_status: '2026-06-24 10:30:00', // Tanggal transaksi
        jasa_outlet: 2000,               // Biaya jasa outlet (integer)
        sn: 'SN123456789',               // Serial Number (akan di-highlight jika ada)
        
        // === Custom Fields ===
        // Field apapun selain yang di atas akan otomatis ditampilkan
        // di bagian "Informasi Tambahan" pada struk
        // Contoh:
        token: '1234-5678-9012',        // Token PLN
        ref: 'REF9876543',               // Reference number
        nama_pelanggan: 'John Doe',      // Nama pelanggan
        // ... field custom lainnya
    }
}
```

> **Catatan Penting:**  
> - Field `sn` (Serial Number) akan otomatis **di-highlight** (ditampilkan besar dan bold) di struk  
> - Semua field custom akan muncul di bagian "Informasi Tambahan"  
> - Field `kode_produk`, `dash`, `highlight`, `info_text`, `receipt_title` adalah field internal, tidak perlu dikirim



### Contoh HTML + JavaScript

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Print Receipt</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            padding: 20px;
            background: #f5f5f5;
        }
        .btn {
            display: block;
            width: 100%;
            padding: 15px;
            margin: 10px 0;
            font-size: 16px;
            font-weight: bold;
            color: white;
            background: linear-gradient(135deg, #43e97b 0%, #38f9d7 100%);
            border: none;
            border-radius: 8px;
            cursor: pointer;
        }
        .card {
            background: white;
            border-radius: 12px;
            padding: 20px;
            margin: 20px 0;
            box-shadow: 0 2px 8px rgba(0,0,0,0.1);
        }
        .field {
            display: flex;
            justify-content: space-between;
            padding: 8px 0;
            border-bottom: 1px solid #eee;
        }
        .field:last-child {
            border-bottom: none;
        }
        .label {
            font-weight: 600;
            color: #666;
        }
        .value {
            color: #333;
        }
    </style>
</head>
<body>
    <h1>Detail Transaksi</h1>
    
    <!-- Card detail transaksi -->
    <div class="card">
        <h2>Transaksi #TRX001</h2>
        <div class="field">
            <span class="label">Produk</span>
            <span class="value">Token PLN 20K</span>
        </div>
        <div class="field">
            <span class="label">No. Meter</span>
            <span class="value">12345678901</span>
        </div>
        <div class="field">
            <span class="label">Token</span>
            <span class="value">1234-5678-9012-3456</span>
        </div>
        <div class="field">
            <span class="label">Total</span>
            <span class="value">Rp 20.000</span>
        </div>
        <div class="field">
            <span class="label">Status</span>
            <span class="value" style="color: green;">✓ Berhasil</span>
        </div>
    </div>
    
    <!-- Tombol print -->
    <button class="btn" onclick="printReceipt()">
        🖨️ Cetak Struk
    </button>

    <script>
        function printReceipt() {
            window.flutter_inappwebview.callHandler('AppBridge', JSON.stringify({
                action: 'print',
                printData: {
                    // Data utama
                    id: 'TRX001',
                    kode_produk: 'PLN20',
                    tujuan: '12345678901',
                    harga: 20000,
                    status: 'Berhasil',
                    tanggal: '2026-06-24 10:30:00',
                    
                    // Informasi tambahan (akan muncul di struk)
                    token: '1234-5678-9012-3456',
                    nama_pelanggan: 'John Doe',
                    alamat: 'Jakarta',
                    daya: '900 VA',
                    
                    // Info tambahan
                    nama_produk: 'Token PLN 20K',
                    catatan: 'Pembelian via WebView'
                }
            }));
        }
    </script>
</body>
</html>
```

### Contoh Lanjutan: Invoice dengan Custom Fields

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Invoice Payment</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Segoe UI', sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            padding: 20px;
            min-height: 100vh;
        }
        
        .container {
            max-width: 600px;
            margin: 0 auto;
        }
        
        .card {
            background: white;
            border-radius: 16px;
            padding: 24px;
            margin-bottom: 20px;
            box-shadow: 0 8px 16px rgba(0,0,0,0.2);
        }
        
        .header {
            text-align: center;
            margin-bottom: 24px;
            padding-bottom: 16px;
            border-bottom: 2px solid #f0f0f0;
        }
        
        .header h1 {
            font-size: 24px;
            color: #333;
            margin-bottom: 8px;
        }
        
        .header .invoice-no {
            font-size: 14px;
            color: #666;
        }
        
        .field {
            display: flex;
            justify-content: space-between;
            padding: 12px 0;
            border-bottom: 1px solid #f0f0f0;
        }
        
        .field:last-child {
            border-bottom: none;
        }
        
        .field .label {
            font-weight: 600;
            color: #666;
            font-size: 14px;
        }
        
        .field .value {
            color: #333;
            font-size: 14px;
            text-align: right;
            max-width: 60%;
        }
        
        .total {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 16px;
            border-radius: 12px;
            margin: 16px 0;
        }
        
        .total .amount {
            font-size: 28px;
            font-weight: bold;
        }
        
        .status {
            display: inline-block;
            padding: 6px 12px;
            border-radius: 20px;
            font-size: 12px;
            font-weight: 600;
        }
        
        .status.success {
            background: #d4edda;
            color: #155724;
        }
        
        .btn-print {
            width: 100%;
            padding: 16px;
            font-size: 16px;
            font-weight: bold;
            color: white;
            background: linear-gradient(135deg, #43e97b 0%, #38f9d7 100%);
            border: none;
            border-radius: 12px;
            cursor: pointer;
            box-shadow: 0 4px 12px rgba(67, 233, 123, 0.4);
            transition: transform 0.2s;
        }
        
        .btn-print:active {
            transform: scale(0.98);
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="card">
            <div class="header">
                <h1>📄 Invoice Pembayaran</h1>
                <div class="invoice-no">#INV-2026-001</div>
            </div>
            
            <div class="field">
                <span class="label">Pelanggan</span>
                <span class="value">John Doe</span>
            </div>
            
            <div class="field">
                <span class="label">Produk</span>
                <span class="value">Token PLN 50K</span>
            </div>
            
            <div class="field">
                <span class="label">No. Meter</span>
                <span class="value">52312345678</span>
            </div>
            
            <div class="field">
                <span class="label">Token Listrik</span>
                <span class="value">1234-5678-9012-3456-7890</span>
            </div>
            
            <div class="field">
                <span class="label">Daya</span>
                <span class="value">1300 VA</span>
            </div>
            
            <div class="field">
                <span class="label">Tanggal</span>
                <span class="value">24 Juni 2026, 10:30 WIB</span>
            </div>
            
            <div class="field">
                <span class="label">Status</span>
                <span class="value">
                    <span class="status success">✓ Berhasil</span>
                </span>
            </div>
            
            <div class="total">
                <div style="font-size: 14px; opacity: 0.9; margin-bottom: 4px;">
                    Total Pembayaran
                </div>
                <div class="amount">Rp 50.000</div>
            </div>
        </div>
        
        <button class="btn-print" onclick="cetakStruk()">
            🖨️ Cetak Struk
        </button>
    </div>

    <script>
        function cetakStruk() {
            const transactionData = {
                // Data utama (required)
                id: 'INV-2026-001',
                kode_produk: 'PLN50',
                tujuan: '52312345678',
                harga: 50000,
                status: 20,
                tgl_status: '2026-06-24 10:30:00',
                
                // Data tambahan yang akan muncul di struk
                sn: '1234-5678-9012-3456-7890', // Akan di-highlight
                nama_pelanggan: 'John Doe',
                daya: '1300 VA',
                tarif: 'R1 - Rumah Tangga',
                
                // Jasa outlet
                jasa_outlet: 2500,
                
                // Custom fields (akan muncul di bagian "Informasi Tambahan")
                ref_number: 'REF123456789',
                payment_channel: 'Mobile App',
                customer_id: 'CUST001'
            };
            
            window.flutter_inappwebview.callHandler('AppBridge', JSON.stringify({
                action: 'print',
                printData: transactionData
            }));
        }
    </script>
</body>
</html>
```

### Field-Field yang Didukung

#### Required Fields (Wajib)
- `id` - ID transaksi/invoice
- `kode_produk` - Kode produk
- `tujuan` - Nomor tujuan/meter/akun
- `harga` - Harga dalam integer (rupiah)
- `status` - Status transaksi (20 = success, other = failed)

#### Optional Fields (Opsional)
- `kode` - Kode transaksi (jika berbeda dari id)
- `tgl_status` - Tanggal transaksi
- `jasa_outlet` - Biaya jasa outlet (integer)
- `sn` - Serial Number (akan otomatis **di-highlight** jika ada)
- **Custom fields** - Field apapun selain yang wajib akan otomatis ditampilkan di "Informasi Tambahan"

### Field Highlighting

**Bagaimana field di-highlight?**

Ada 2 cara field bisa di-highlight di struk:

#### 1. Dari Backend (Otomatis)
Jika transaksi sudah ada di sistem (punya `id` atau `kode`), backend akan menentukan field mana yang di-highlight berdasarkan jenis produk:
- Backend mengembalikan `snDetails` dengan key `highlight` yang menunjuk ke field tertentu
- Contoh: untuk PLN, backend bisa set `highlight: "token"`, untuk voucher game `highlight: "pin"`

#### 2. Dari WebView (Manual - gunakan field `sn`)
Jika transaksi baru dari WebView (belum ada di backend), gunakan field `sn` untuk highlight:
```javascript
printData: {
    id: 'NEW-TRX-001',
    kode_produk: 'PLN20',
    tujuan: '12345678901',
    harga: 20000,
    status: 20,
    sn: '1234-5678-9012-3456'  // Ini akan otomatis di-highlight
}
```

**Catatan:** Field `sn` akan otomatis di-highlight jika tidak ada data dari backend. Format otomatis dengan dash setiap 4 karakter.

### Footer Text (Info Text)

Footer text di bawah struk dikontrol oleh:
1. **Backend** - via `snDetails['info_text']` (prioritas tertinggi)
2. **Fallback** - text default dari `app_rules` jika backend tidak mengembalikan

Dari WebView, Anda **tidak bisa mengubah** footer text karena ini dikontrol dari backend/konfigurasi aplikasi.

### Tips Penggunaan

1. **Harga dan jasa_outlet harus integer** (tidak pakai string atau desimal):
   ```javascript
   harga: 50000,          // ✅ Benar
   harga: "50000",        // ❌ Salah
   harga: 50000.00,       // ❌ Salah
   
   jasa_outlet: 2000,     // ✅ Benar
   jasa_outlet: "2000",   // ❌ Salah
   ```

2. **Status harus integer** (20 = success):
   ```javascript
   status: 20,            // ✅ Benar (success)
   status: "Berhasil",    // ❌ Salah
   status: 0,             // ✅ Benar (failed/pending)
   ```

3. **Tanggal format ISO atau string biasa**:
   ```javascript
   tgl_status: '2026-06-24 10:30:00',     // ✅
   tgl_status: '24/06/2026',              // ✅
   tgl_status: '2026-06-24T10:30:00Z',    // ✅
   ```

4. **Custom fields** otomatis muncul:
   ```javascript
   // Field apapun selain yang required/optional akan muncul di struk
   promo_code: 'DISC50',
   validity: '30 hari',
   ref_number: 'REF123'
   ```

5. **Field `sn` untuk highlight**:
   ```javascript
   sn: '1234-5678-9012',  // Akan ditampilkan besar di tengah struk
   ```

---

### Backend Integration (Advanced)

Aplikasi akan otomatis fetch data tambahan dari backend endpoint `/receipt?kode={id}` jika transaksi sudah ada di sistem.

**Backend response format:**
```json
{
    "data": {
        "highlight": "token",           // Field mana yang di-highlight
        "token": "1234-5678-9012-3456", // Nilai field yang di-highlight
        "receipt_title": "TOKEN PLN",   // Judul struk (optional)
        "info_text": "Terima kasih",    // Footer text (optional)
        "dash": true,                   // Format dengan dash setiap 4 char
        "ref": "REF123",                // Custom fields
        "nama_pelanggan": "John Doe"    // Custom fields
    }
}
```

**Field khusus backend:**
- `highlight` - Nama field yang akan di-highlight (e.g., "token", "pin", "sn")
- `receipt_title` - Judul di atas struk (default dari app_rules)
- `info_text` - Text footer di bawah struk (default dari app_rules)
- `dash` - Boolean, format value dengan dash setiap 4 karakter
- `kode_produk`, `dash`, `highlight`, `info_text`, `receipt_title` - Reserved, jangan kirim dari WebView

**Prioritas data:**
1. Data dari backend (`snDetails`) - jika transaksi ada
2. Data dari `printData` WebView - jika transaksi baru
3. Default app configuration



Buka URL di browser default sistem (Chrome, Safari, dll).

Ada **2 cara** untuk membuka URL di browser eksternal:

### Cara 1: Menggunakan JavaScript Bridge (Rekomendasi)

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Link Eksternal</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            padding: 20px;
            background: #f5f5f5;
        }
        .btn {
            display: block;
            width: 100%;
            padding: 15px;
            margin: 10px 0;
            font-size: 16px;
            font-weight: bold;
            color: white;
            background: linear-gradient(135deg, #fa709a 0%, #fee140 100%);
            border: none;
            border-radius: 8px;
            cursor: pointer;
        }
    </style>
</head>
<body>
    <h1>Link Eksternal</h1>
    
    <button class="btn" onclick="openExternal('https://www.google.com')">
        Buka Google
    </button>
    
    <button class="btn" onclick="openExternal('https://www.youtube.com')">
        Buka YouTube
    </button>

    <script>
        function openExternal(url) {
            window.flutter_inappwebview.callHandler('AppBridge', JSON.stringify({
                action: 'external',
                url: url
            }));
        }
    </script>
</body>
</html>
```

### Cara 2: Menggunakan URL Parameter `?newbrowser=ok`

Cara ini **lebih sederhana** karena tidak perlu JavaScript! Cukup tambahkan `?newbrowser=ok` di URL.

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Link Eksternal</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            padding: 20px;
            background: #f5f5f5;
        }
        .btn {
            display: block;
            width: 100%;
            padding: 15px;
            margin: 10px 0;
            font-size: 16px;
            font-weight: bold;
            color: white;
            background: linear-gradient(135deg, #fa709a 0%, #fee140 100%);
            border: none;
            border-radius: 8px;
            cursor: pointer;
            text-decoration: none;
            text-align: center;
        }
    </style>
</head>
<body>
    <h1>Link Eksternal (Tanpa JavaScript)</h1>
    
    <!-- Link langsung dengan parameter newbrowser=ok -->
    <a href="https://www.google.com?newbrowser=ok" class="btn">
        Buka Google
    </a>
    
    <a href="https://www.youtube.com?newbrowser=ok" class="btn">
        Buka YouTube
    </a>
    
    <a href="https://wa.me/6281234567890?newbrowser=ok" class="btn">
        WhatsApp CS
    </a>
    
    <!-- Jika URL sudah punya query parameter, gunakan & -->
    <a href="https://example.com/page?id=123&newbrowser=ok" class="btn">
        Link dengan Parameter Lain
    </a>
</body>
</html>
```

### Perbandingan Kedua Cara

| Fitur | JavaScript Bridge | URL Parameter |
|-------|------------------|---------------|
| **Kemudahan** | Perlu JavaScript | Tidak perlu JavaScript ✅ |
| **Fleksibilitas** | Tinggi (bisa dynamic) | Sedang (static links) |
| **Performance** | Cepat | Lebih cepat ✅ |
| **Use Case** | Dynamic buttons, complex logic | Static links, simple pages ✅ |

**Rekomendasi:**
- Gunakan **URL Parameter** (`?newbrowser=ok`) untuk link statis yang sederhana
- Gunakan **JavaScript Bridge** untuk navigasi yang dinamis atau kompleks


---

## 7. Reload & Back (`reload`, `back`)

Fungsi utilitas untuk refresh halaman atau kembali.

### Contoh HTML + JavaScript

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Utilitas</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            padding: 20px;
            background: #f5f5f5;
        }
        .btn {
            display: block;
            width: 100%;
            padding: 15px;
            margin: 10px 0;
            font-size: 16px;
            font-weight: bold;
            color: white;
            background: linear-gradient(135deg, #a8edea 0%, #fed6e3 100%);
            border: none;
            border-radius: 8px;
            cursor: pointer;
        }
    </style>
</head>
<body>
    <h1>Utilitas WebView</h1>
    
    <button class="btn" onclick="reloadPage()">
        Refresh Halaman
    </button>
    
    <button class="btn" onclick="goBack()">
        Kembali
    </button>

    <script>
        function reloadPage() {
            window.flutter_inappwebview.callHandler('AppBridge', JSON.stringify({
                action: 'reload'
            }));
        }
        
        function goBack() {
            window.flutter_inappwebview.callHandler('AppBridge', JSON.stringify({
                action: 'back'
            }));
        }
    </script>
</body>
</html>
```


---

## Contoh Lengkap: Halaman Dashboard

Halaman lengkap dengan berbagai jenis navigasi.

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Dashboard Layanan</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            padding: 20px;
            min-height: 100vh;
        }
        
        .container {
            max-width: 600px;
            margin: 0 auto;
        }
        
        .header {
            color: white;
            text-align: center;
            margin-bottom: 30px;
        }
        
        .header h1 {
            font-size: 28px;
            margin-bottom: 10px;
        }
        
        .header p {
            opacity: 0.9;
            font-size: 14px;
        }
        
        .card {
            background: white;
            border-radius: 12px;
            padding: 20px;
            margin-bottom: 20px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
        }
        
        .card h2 {
            font-size: 18px;
            color: #333;
            margin-bottom: 15px;
            display: flex;
            align-items: center;
        }
        
        .card h2::before {
            content: '';
            width: 4px;
            height: 18px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            margin-right: 10px;
            border-radius: 2px;
        }
        
        .btn {
            display: block;
            width: 100%;
            padding: 15px;
            margin: 10px 0;
            font-size: 15px;
            font-weight: 600;
            color: white;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            border: none;
            border-radius: 8px;
            cursor: pointer;
            transition: transform 0.2s;
        }
        
        .btn:active {
            transform: scale(0.98);
        }
        
        .btn-secondary {
            background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
        }
        
        .btn-success {
            background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
        }
        
        .btn-warning {
            background: linear-gradient(135deg, #fa709a 0%, #fee140 100%);
        }
        
        .footer {
            text-align: center;
            color: white;
            opacity: 0.8;
            font-size: 12px;
            margin-top: 30px;
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>Dashboard Layanan</h1>
            <p>Pilih layanan yang Anda butuhkan</p>
        </div>
        
        <!-- Menu Utama -->
        <div class="card">
            <h2>Menu Utama</h2>
            <button class="btn" onclick="goToMenu('pulsa-menu-001')">
                💳 Beli Pulsa
            </button>
            <button class="btn" onclick="goToMenu('data-menu-002')">
                📱 Paket Data
            </button>
            <button class="btn" onclick="goToMenu('listrik-menu-003')">
                ⚡ Token Listrik
            </button>
        </div>
        
        <!-- Navigasi Cepat -->
        <div class="card">
            <h2>Navigasi Cepat</h2>
            <button class="btn btn-secondary" onclick="navigateToRoute('/history')">
                📋 Riwayat Transaksi
            </button>
            <button class="btn btn-secondary" onclick="navigateToRoute('/profile')">
                👤 Profil Saya
            </button>
        </div>
        
        <!-- Informasi -->
        <div class="card">
            <h2>Informasi</h2>
            <button class="btn btn-success" onclick="openWebView('https://example.com/promo', 'Promo')">
                🎁 Lihat Promo
            </button>
            <button class="btn btn-success" onclick="openWebView('https://example.com/help', 'Bantuan')">
                ❓ Bantuan
            </button>
        </div>
        
        <!-- Link Eksternal -->
        <div class="card">
            <h2>Link Eksternal</h2>
            <button class="btn btn-warning" onclick="openExternal('https://wa.me/6281234567890')">
                💬 Hubungi CS via WhatsApp
            </button>
        </div>
        
        <div class="footer">
            © 2026 Hexaflate. All rights reserved.
        </div>
    </div>

    <script>
        // Navigasi ke menu berdasarkan ID
        function goToMenu(menuId) {
            window.flutter_inappwebview.callHandler('AppBridge', JSON.stringify({
                action: 'menuId',
                menuId: menuId
            }));
        }
        
        // Navigasi ke Flutter route
        function navigateToRoute(route) {
            window.flutter_inappwebview.callHandler('AppBridge', JSON.stringify({
                action: 'navigate',
                route: route
            }));
        }
        
        // Buka WebView baru
        function openWebView(url, title) {
            window.flutter_inappwebview.callHandler('AppBridge', JSON.stringify({
                action: 'webview',
                url: url,
                title: title
            }));
        }
        
        // Buka URL eksternal
        function openExternal(url) {
            window.flutter_inappwebview.callHandler('AppBridge', JSON.stringify({
                action: 'external',
                url: url
            }));
        }
    </script>
</body>
</html>
```


---

## Referensi Lengkap Parameter

### `menuId` Action
```javascript
{
    action: 'menuId',
    menuId: 'string',      // Required: ID menu dari admin panel
    title: 'string'        // Optional: Judul untuk tracking
}
```

### `navigate` Action
```javascript
{
    action: 'navigate',
    route: 'string',       // Required: Route Flutter (contoh: '/product')
    args: {                // Optional: Arguments untuk route
        // Key-value sesuai kebutuhan route
    }
}
```

### `webview` Action
```javascript
{
    action: 'webview',
    url: 'string',         // Required: URL yang akan dibuka
    title: 'string',       // Optional: Judul WebView
    headers: {             // Optional: Custom headers
        'Header-Name': 'value'
    }
}
```

### `submenu` Action
```javascript
{
    action: 'submenu',
    submenu: {
        submenuTitle: 'string',      // Required: Judul submenu
        submenuStyle: 'string',      // 'bottomSheet' atau 'fullScreen'
        submenuLayout: 'string',     // 'grid' atau 'list'
        items: [                     // Required: Array menu items
            {
                title: 'string',     // Required
                iconUrl: 'string',   // Optional
                menuId: 'string',    // Option 1: Reference menu lain
                route: 'string',     // Option 2: Route langsung
                routeArgs: {},       // Optional: Args untuk route
                url: 'string'        // Option 3: URL eksternal
            }
        ]
    }
}
```

### `print` Action
```javascript
{
    action: 'print',
    printData: {
        // Required fields
        id: 'string',               // ID transaksi
        kode_produk: 'string',      // Kode produk
        tujuan: 'string',           // Nomor tujuan
        harga: number,              // Harga (integer, rupiah)
        status: number,             // Status (20 = success, 0 = failed)
        
        // Optional fields
        kode: 'string',             // Kode transaksi (alternatif id)
        tgl_status: 'string',       // Tanggal transaksi
        jasa_outlet: number,        // Jasa outlet (integer)
        sn: 'string',               // Serial number (auto-highlighted)
        
        // Custom fields - akan otomatis ditampilkan
        // Tambahkan field apapun sesuai kebutuhan
    }
}
```

### `external` Action
```javascript
{
    action: 'external',
    url: 'string'          // Required: URL yang dibuka di browser
}
```

### `reload` Action
```javascript
{
    action: 'reload'       // Tidak perlu parameter tambahan
}
```

### `back` Action
```javascript
{
    action: 'back'         // Tidak perlu parameter tambahan
}
```


---

## Tips & Best Practices

### 1. Gunakan `menuId` untuk Fleksibilitas Tertinggi
```javascript
// ✅ REKOMENDASI: Gunakan menuId
goToMenu('pulsa-telkomsel-001');

// ❌ TIDAK FLEKSIBEL: Hardcode route & args
navigateToRoute('/product', { operators: ['TELKOMSEL'] });
```

**Alasan:** Dengan `menuId`, admin bisa mengubah konfigurasi menu dari admin panel tanpa perlu update kode HTML.

### 2. Gunakan URL Parameter untuk Link Eksternal Sederhana
```html
<!-- ✅ REKOMENDASI: Untuk link statis, pakai ?newbrowser=ok -->
<a href="https://wa.me/6281234567890?newbrowser=ok">Chat WhatsApp</a>

<!-- ❌ OVERKILL: JavaScript untuk link statis -->
<button onclick="openExternal('https://wa.me/6281234567890')">Chat</button>
```

**Alasan:** URL parameter lebih cepat, tidak perlu JavaScript, dan lebih mudah dipahami.

### 3. Tambahkan Loading Feedback
```javascript
function goToMenu(menuId) {
    // Tampilkan loading indicator
    document.getElementById('btn-' + menuId).textContent = 'Loading...';
    
    window.flutter_inappwebview.callHandler('AppBridge', JSON.stringify({
        action: 'menuId',
        menuId: menuId
    }));
}
```

### 4. Handle Error dengan Graceful
```javascript
function safeNavigate(action, params) {
    try {
        window.flutter_inappwebview.callHandler('AppBridge', JSON.stringify({
            action: action,
            ...params
        }));
    } catch (error) {
        console.error('Navigation error:', error);
        alert('Gagal melakukan navigasi. Silakan coba lagi.');
    }
}
```

### 5. Gunakan Event Delegation untuk Performa
```javascript
// ✅ BAIK: Event delegation
document.addEventListener('click', function(e) {
    if (e.target.dataset.menuId) {
        goToMenu(e.target.dataset.menuId);
    }
});

// ❌ BURUK: Banyak event listener
buttons.forEach(btn => {
    btn.addEventListener('click', () => goToMenu(btn.dataset.menuId));
});
```

### 6. Responsive Design
```css
/* Pastikan tombol responsif di semua device */
.btn {
    width: 100%;
    max-width: 600px;
    margin: 10px auto;
    font-size: clamp(14px, 4vw, 16px);
}
```


---

## Troubleshooting

### 1. JavaScript Bridge Tidak Bekerja

**Masalah:**
```javascript
Uncaught ReferenceError: flutter_inappwebview is not defined
```

**Solusi:**
- Pastikan JavaScript sudah di-load setelah DOM ready
- Tambahkan delay kecil untuk memastikan bridge siap:
```javascript
setTimeout(function() {
    window.flutter_inappwebview.callHandler('AppBridge', ...);
}, 100);
```

### 2. Menu ID Tidak Ditemukan

**Masalah:** Navigasi tidak terjadi saat klik tombol

**Solusi:**
- Periksa Menu ID di Admin Panel
- Pastikan menu sudah di-publish
- Gunakan console.log untuk debug:
```javascript
console.log('Navigating to menu:', menuId);
```

### 3. Route Arguments Tidak Terkirim

**Masalah:** Arguments tidak sampai ke screen tujuan

**Solusi:**
- Pastikan format JSON valid
- Gunakan `JSON.stringify()` dengan benar
- Periksa tipe data arguments


---

## FAQ (Frequently Asked Questions)

### Q: Apakah bisa navigasi ke menu yang ada di screen lain?
**A:** Ya! Gunakan `menuId` dari menu manapun di aplikasi, tidak peduli di screen mana menu tersebut berada.

### Q: Bagaimana cara mendapatkan Menu ID?
**A:** Buka Admin Panel → Layout Aplikasi → Canvas → Pilih screen → Klik Grup Menu → Buka Editor Menu → Copy ID menu yang diinginkan.

### Q: Apakah bisa passing data kompleks ke route?
**A:** Ya, gunakan parameter `args` dalam action `navigate`:
```javascript
{
    action: 'navigate',
    route: '/product',
    args: {
        operators: ['TELKOMSEL', 'INDOSAT'],
        metadata: {
            source: 'webview',
            campaign: 'promo-2026'
        }
    }
}
```

### Q: Bagaimana cara membedakan navigasi dari WebView dengan navigasi normal?
**A:** Sistem otomatis menambahkan flag `fromWebView: true` pada semua navigasi dari JavaScript Bridge.

### Q: Apakah JavaScript Bridge bekerja di semua browser?
**A:** JavaScript Bridge hanya bekerja di dalam aplikasi (WebView Flutter). Tidak akan bekerja jika dibuka di browser biasa.

### Q: Bagaimana cara mengetahui action berhasil atau gagal?
**A:** Saat ini tidak ada callback. Navigasi akan terjadi jika berhasil, tidak ada response jika gagal. Best practice adalah validasi input sebelum memanggil bridge.

### Q: Apakah ada cara lebih mudah untuk membuka link eksternal tanpa JavaScript?
**A:** Ya! Gunakan parameter URL `?newbrowser=ok`:
```html
<a href="https://www.google.com?newbrowser=ok">Buka Google</a>
```
Cara ini lebih sederhana dan cepat karena tidak perlu JavaScript Bridge. Cocok untuk link statis.

### Q: Bagaimana jika URL sudah punya query parameter lain?
**A:** Gunakan `&` untuk menambahkan parameter tambahan:
```html
<a href="https://example.com/page?id=123&newbrowser=ok">Link</a>
```

### Q: Bagaimana cara print struk dari WebView?
**A:** Gunakan action `print` dengan data transaksi:
```javascript
window.flutter_inappwebview.callHandler('AppBridge', JSON.stringify({
    action: 'print',
    printData: {
        id: 'TRX001',
        kode_produk: 'PLN20',
        tujuan: '081234567890',
        harga: 20000,
        status: 20,
        sn: '1234-5678-9012'
    }
}));
```

### Q: Field apa saja yang akan di-highlight dalam struk?
**A:** Hanya field `sn` (Serial Number) yang otomatis di-highlight (ditampilkan besar dan bold di tengah struk). Cocok untuk token PLN, voucher code, PIN, atau password.

### Q: Apakah bisa menambahkan custom field di struk?
**A:** Ya! Semua field selain yang required/optional standar akan otomatis muncul di bagian "Informasi Tambahan" struk. Contoh:
```javascript
printData: {
    // ... field required ...
    promo_code: 'DISC50',      // Custom field
    validity: '30 hari',       // Custom field
    ref_number: 'REF123'       // Custom field
}
```

### Q: Status transaksi harus pakai angka atau string?
**A:** Harus pakai angka (integer). `status: 20` untuk success, `status: 0` atau angka lain untuk failed/pending.


---

## Kesimpulan

JavaScript Bridge di Hexaflate WebView memberikan kontrol penuh untuk navigasi antar menu dan screen. Dengan menggunakan `menuId`, Anda mendapatkan fleksibilitas setara dengan banner dan menu icon.

### Prioritas Navigasi (Sama seperti Banner & Menu Icon)
1. **menuId** (Tertinggi) - Reference menu by ID
2. **submenu** - Tampilkan submenu
3. **route** - Navigate ke Flutter route
4. **url** - Buka external URL

### Action yang Tersedia
- ✅ `menuId` - Reference menu lain (BARU!)
- ✅ `navigate` - Navigate ke route
- ✅ `webview` - Buka WebView baru
- ✅ `submenu` - Tampilkan submenu
- ✅ `print` - Print preview custom data (BARU!)
- ✅ `external` - Buka browser eksternal
- ✅ `reload` - Refresh halaman
- ✅ `back` - Kembali/tutup

### Resources
- [Admin Panel Layout Editor](https://admin.hexaflate.com/layout)
- [Menu Configuration Guide](./24-Panduan-Menambahkan-Menu-Grid.md)
- [WebView Encrypted Auth Guide](./27-Panduan-WebView-Menu-dengan-Encrypted-Authorization.md)

---

**Need help?** Hubungi tim support atau buka issue di repository GitHub.
