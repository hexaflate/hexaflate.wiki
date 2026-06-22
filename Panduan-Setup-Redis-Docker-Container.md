# Panduan Setup Redis Docker Container (Optional)

Simple Redis setup untuk development lokal.

---

## Quick Setup

### 1. Jalankan Redis

```bash
docker run -d --name redis -p 6379:6379 redis:latest
```

### 2. Konfigurasi Hexaflate

Di portal.hexaflate.com masukkan redis url:

**Linux:**
```bash
REDIS_URL=redis://172.17.0.1:6379
```

**Windows Docker Desktop:**
```bash
REDIS_URL=redis://host.docker.internal:6379
```