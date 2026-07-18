# Nginx Proxy Manager Setup

Reverse proxy dengan SSL certificate otomatis menggunakan web interface.

## Quick Setup

### 1. Docker Compose

```bash
mkdir nginx-proxy-manager && cd nginx-proxy-manager
```

Buat `docker-compose.yml`:
```yaml
services:
  nginx-proxy-manager:
    image: jc21/nginx-proxy-manager:latest
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
      - "81:81"
    volumes:
      - ./data:/data
      - ./letsencrypt:/etc/letsencrypt
```

### 2. Jalankan

```bash
docker compose up -d
```

### 3. Setup Admin

1. Buka `http://YOUR_SERVER_IP:81`
2. Login: `admin@example.com` / `changeme`
3. Ubah email dan password

### 4. Tambah Proxy Host

**Details tab:**
- Domain: `web.yourdomain.com`
- Forward to: `host.docker.internal:7630` (atau `172.17.0.1:7630` untuk Linux)
- Centang: Block Common Exploits, Websockets Support

**SSL tab:**
- Request new SSL Certificate
- Centang: Force SSL, HTTP/2 Support
- Email: `your@email.com`
- Centang: I Agree to Let's Encrypt ToS

### 5. Update Hexaflate Config

Di portal.hexaflate.com:
```
REST_HTTP_ADDRESSES=https://web.yourdomain.com
```

## Linux Host IP

Jika `host.docker.internal` tidak work:

```bash
# Cek Docker bridge IP
docker network inspect bridge --format '{{range .IPAM.Config}}{{.Gateway}}{{end}}'

# Atau tambah ke docker-compose.yml
extra_hosts:
  - "host.docker.internal:host-gateway"
```


