# Backend Hexaflate Setup

Menjalankan backend Hexaflate.

## Prasyarat
- SQL Server dengan database Otomax
- Token dari [portal.hexaflate.com](https://portal.hexaflate.com)

## Konfigurasi Server

Login ke portal.hexaflate.com dan atur di menu Server Config:

### SQL Server
```
SQL_SERVER_HOST=localhost
SQL_SERVER_PORT=1433
SQL_SERVER_DATABASE=otomax_db
SQL_SERVER_USER=sa
SQL_SERVER_PASSWORD=YourStrong@Passw0rd
SQL_SERVER_ENCRYPT=False
```

### Server
```
PORT=7630
REST_HTTP_ADDRESSES=https://web.example.com
CORS_ALLOWED_ORIGINS=https://web.example.com
```

## Opsi 1: Binary Release

Download binary dari [GitHub Releases](https://portal.hexaflate.com/server-releases).

Jalankan via terminal console atau powershell:

**Linux:**
```bash
chmod +x hexdial-api
./hexdial-api --token YOUR_AUTH_TOKEN
```

**Windows:**
```powershell
.\hexdial-api.exe --token YOUR_AUTH_TOKEN
```

Catatan: untuk selanjutnya, tidak perlu jalankan dengan flag --token.

### Multiple Instance

Jalankan beberapa instance dengan port berbeda:
```bash
./hexdial-api --token YOUR_TOKEN --port 3000 &
./hexdial-api --token YOUR_TOKEN --port 3001 &
./hexdial-api --token YOUR_TOKEN --port 3002 &
```

Leader election otomatis via Redis - instance pertama jadi leader.

## Opsi 2: Docker

**Linux:**
```bash
docker run -d --name hexaflate --restart unless-stopped -p 7630:7630 -v $HOME/hexdial:/home/appuser hexaflate/hexaflate:latest --token YOUR_AUTH_TOKEN
```

**Windows:**
```powershell
docker run -d --name hexaflate --restart unless-stopped -p 7630:7630 -v "${env:USERPROFILE}\hexdial:/home/appuser" hexaflate/hexaflate:latest --token YOUR_AUTH_TOKEN
```

Ganti `YOUR_AUTH_TOKEN` dengan token dari portal.

Contoh dengan custom port:
```bash
docker run -d --name hexaflate -p 3000:3000 hexaflate/hexaflate:latest --token YOUR_TOKEN --port 3000
```

## Flags & Environment Variables (Optional)

| Flag | ENV | Default | Keterangan |
|------|-----|---------|------------|
| `--token <value>` | `TOKEN` | - | Authentication token (wajib) |
| `--bind <address>` | `BIND` | `0.0.0.0` | Bind address |
| `--port <port>` | `PORT` | dari config | Port number |
| `--ping` | - | - | Test Redis dan exit |

Prioritas: Flag > ENV > Firestore config

**Contoh (binary):**
```bash
./hexdial-api --token YOUR_TOKEN --bind 127.0.0.1 --port 3000

# Via environment
PORT=3000 BIND=127.0.0.1 ./hexdial-api --token YOUR_TOKEN
```

## Login Web Report

Login web report di browser 'http://localhost:7630' untuk inisiasi akun admin.

## Whitelist Hexaflate firewall

### Windows

**CMD (Admin):**

```bash
netsh advfirewall firewall add rule name="Allow 7630" dir=in action=allow protocol=TCP localport=7630
```

### Linux

```bash
sudo ufw allow 7630/tcp
```

## Langkah Selanjutnya
1. [Setup Cloudflare Tunnel](07-Panduan-Setup-Cloudflare-Tunnel) atau [Nginx Proxy Manager](08-Panduan-Setup-Nginx-Proxy-Manager)
2. [Build Aplikasi](11-Panduan-Build-Aplikasi-Hexaflate)
