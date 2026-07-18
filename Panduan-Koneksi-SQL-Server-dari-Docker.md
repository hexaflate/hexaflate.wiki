# SQL Server Connection dari Docker

Cara menghubungkan backend Hexaflate (Docker) ke SQL Server.

## Pilih Skenario

### A. SQL Server di Host yang Sama

**Windows/Mac Docker Desktop:**
```
SQL_SERVER_HOST=host.docker.internal
```

**Linux:**
```bash
# Cek Docker bridge IP
docker network inspect bridge --format '{{range .IPAM.Config}}{{.Gateway}}{{end}}'

# Gunakan IP tersebut (biasanya 172.17.0.1)
SQL_SERVER_HOST=172.17.0.1
```

### B. SQL Server di Komputer Lain

Perlu port forwarding dari host ke remote SQL Server.

**Windows (Command Prompt as Admin):**
```cmd
netsh interface portproxy add v4tov4 listenport=1433 listenaddress=0.0.0.0 connectport=1433 connectaddress=10.0.0.2
```

**Linux:**
```bash
# Install socat
sudo apt install socat

# Forward port
sudo socat TCP-LISTEN:1433,fork,reuseaddr TCP:10.0.0.2:1433
```

Lalu gunakan:
```
SQL_SERVER_HOST=host.docker.internal  # Windows/Mac
SQL_SERVER_HOST=172.17.0.1           # Linux
```

### C. SQL Server dengan Accessible IP

Langsung gunakan IP SQL Server:
```
SQL_SERVER_HOST=<IP_SQL_SERVER>
```

## Test Connection

```bash
# Masuk ke container
docker exec -it hexaflate /bin/sh

# Test port (jika ada nc)
nc -zv <SQL_SERVER_HOST> 1433
```


