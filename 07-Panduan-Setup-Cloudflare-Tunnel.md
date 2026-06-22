# Cloudflare Tunnel Setup

Simple setup untuk mengekspos backend ke internet menggunakan Cloudflare Tunnel.

## Langkah Setup

1. **Buat tunnel di Cloudflare Dashboard**
   - Buka [Cloudflare Zero Trust Dashboard](https://one.dash.cloudflare.com)
   - Networks > Tunnels > Create a tunnel
   - Beri nama tunnel dan save

2. **Jalankan tunnel dengan Docker**
   ```bash
   docker run cloudflare/cloudflared:latest tunnel --no-autoupdate run --token YOUR_TUNNEL_TOKEN
   ```
   Ganti `YOUR_TUNNEL_TOKEN` dengan token dari Cloudflare.

3. **Konfigurasi Public Hostname**
   - Di dashboard tunnel, tab Public Hostname
   - Add hostname: `web.yourdomain.com` → `localhost:7630`
   - Jika localhost tidak work, coba `host.docker.internal:7630` atau `172.17.0.1:7630`

4. **Test**
   ```bash
   curl https://web.yourdomain.com/health
   ```