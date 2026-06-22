## Konfigurasi S3 Storage (Opsional)

Konfigurasi S3 storage **hanya diperlukan untuk setup multi-cluster**. Jika Anda menjalankan single instance, lewati bagian ini.

S3 storage digunakan untuk:

- Menyimpan file konfigurasi secara terpusat
- Sinkronisasi data antar instance cluster
- Menyimpan assets, verification images, dan markdown files

### Konfigurasi S3

Login ke [portal.hexaflate.com](https://portal.hexaflate.com) dan atur konfigurasi berikut di menu Server Config:

| Variable             | Deskripsi                     | Contoh                      |
| -------------------- | ----------------------------- | --------------------------- |
| S3_ENABLED           | Aktifkan S3 storage           | `true` atau `false`         |
| S3_BUCKET            | Nama bucket                   | `hexaflate`                 |
| S3_REGION            | Region bucket                 | `us-east-1`                 |
| S3_ACCESS_KEY_ID     | Access key                    | `minio` atau AWS access key |
| S3_SECRET_ACCESS_KEY | Secret key                    | `your-secret-key`           |
| S3_ENDPOINT          | Endpoint (untuk MinIO/custom) | `http://192.168.1.100:9000` |

### Catatan S3

- **S3_ENDPOINT**: Kosongkan jika menggunakan AWS S3. Isi dengan URL endpoint jika menggunakan MinIO atau S3-compatible storage lainnya.
- **S3_REGION**: Untuk MinIO, gunakan `us-east-1` (default).
- Bucket harus sudah dibuat sebelumnya.
- Struktur folder di bucket mengikuti struktur home directory:
  - `.config/hexdial/` - file konfigurasi
  - `.local/share/hexdial/` - assets, verification, markdowns

### Contoh Setup MinIO

```bash
# Jalankan MinIO
docker run -d \
  --name minio \
  -p 9000:9000 \
  -p 9001:9001 \
  -v minio-data:/data \
  minio/minio server /data --console-address ":9001"

# Buat bucket 'hexaflate' via MinIO Console (http://localhost:9001)
# atau menggunakan mc (MinIO Client)
```

Kemudian set konfigurasi di portal:

- S3_ENABLED: `true`
- S3_BUCKET: `hexaflate`
- S3_REGION: `us-east-1`
- S3_ACCESS_KEY_ID: `minioadmin`
- S3_SECRET_ACCESS_KEY: `minioadmin`
- S3_ENDPOINT: `http://host.docker.internal:9000`
