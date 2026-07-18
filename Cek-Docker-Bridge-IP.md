# Docker Bridge IP

Cara mendapatkan IP bridge Docker untuk koneksi container ke host.

## Cek Bridge IP

```bash
docker network inspect bridge --format '{{range .IPAM.Config}}{{.Gateway}}{{end}}'
```

Output biasanya: `172.17.0.1`

## Alternatif

```bash
# Dengan grep
docker network inspect bridge | grep Gateway

# Dengan ip command (Linux)
ip addr show docker0 | grep "inet " | awk '{print $2}' | cut -d/ -f1
```

## Penggunaan

Di portal.hexaflate.com:
```
SQL_SERVER_HOST=172.17.0.1
REDIS_URL=redis://172.17.0.1:6379
```

## Prasyarat

Service di host harus:
1. Bind ke `0.0.0.0` (bukan `127.0.0.1`)
2. Firewall mengizinkan koneksi dari Docker network

## Test Koneksi

```bash
# Dari container
docker exec -it hexaflate nc -zv 172.17.0.1 1433
```


