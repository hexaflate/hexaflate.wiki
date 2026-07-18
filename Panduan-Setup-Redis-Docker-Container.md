# Panduan Setup Redis Docker Container (Opsional)

Simple Redis setup untuk local development.

---

## Quick Setup

### 1. Jalankan Redis

```bash
docker run -d --name redis -p 6379:6379 redis:latest
```

### 2. Hexaflate Configuration

Di portal.hexaflate.com masukkan Redis URL:

**Linux:**
```bash
REDIS_URL=redis://172.17.0.1:6379
```

**Windows Docker Desktop:**
```bash
REDIS_URL=redis://host.docker.internal:6379
```

