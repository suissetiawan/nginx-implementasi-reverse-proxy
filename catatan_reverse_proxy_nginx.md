# Catatan Reverse Proxy Nginx (TANPA DOCKER)

Dokumen ini untuk penggunaan **Nginx sebagai Reverse Proxy / API Gateway** yang mengarah ke **Spring Boot langsung di host (Ubuntu)** tanpa Docker.

---

## Arsitektur Dasar

```
Client
  ↓
Nginx (Port 80)
  ↓
Spring Boot Services (127.0.0.1:8081, 8082, 8083)
```

Semua backend:

- Berjalan **langsung di host**
- Bind ke `127.0.0.1`
- Tidak diekspos ke publik

---

## Config 1 – API Gateway + Load Balancer + Rate Limiter (FINAL & UTAMA)

Config ini adalah **referensi utama** dan **paling direkomendasikan**.

### Tujuan

- API Gateway
- Load Balancer (`least_conn` + `weight`)
- Rate limit per IP
- Logging request ke backend port

### Config

```nginx
#### RATE LIMITER
limit_req_zone $binary_remote_addr zone=api_limit:10m rate=10r/s;

#### LOG FORMAT
log_format debug_port '$remote_addr - $remote_user [$time_local] '
                      '"$request" $status '
                      'TARGET: $upstream_addr '
                      'STATUS: $upstream_status';

access_log /var/log/nginx/access.log debug_port;

#### LOAD BALANCER (NO DOCKER)
upstream api_backend {
  least_conn;
  server 127.0.0.1:8081 weight=3;
  server 127.0.0.1:8082 weight=2;
  server 127.0.0.1:8083 weight=1;
}

#### API GATEWAY
server {
  listen 80;
  server_name myapp-today;

  location /api/main/ {
    limit_req zone=api_limit burst=20 nodelay;

    proxy_pass http://api_backend/;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
  }

  location /status {
    add_header Content-Type application/json;
    return 200 '{"status":"Gateway Online"}';
  }
}
```

### Alur Request

```
/api/main/v1/products
↓
/v1/products (di backend)
```

**Catatan penting:** trailing slash (`/`) pada `proxy_pass` WAJIB agar prefix `/api/main` dipotong.

---

## Config 2 – API Gateway + Load Balancer (Tanpa Rate Limit)

Digunakan jika hanya butuh routing + load balancing.

```nginx
log_format debug_port '$remote_addr - $remote_user [$time_local] '
                      '"$request" $status '
                      'TARGET: $upstream_addr '
                      'STATUS: $upstream_status';

access_log /var/log/nginx/access.log debug_port;

upstream bootcamp_backend {
  least_conn;
  server 127.0.0.1:8081;
  server 127.0.0.1:8082;
  server 127.0.0.1:8083;
}

server {
  listen 80;
  server_name bootcamptoday;

  location /api/main/ {
    proxy_pass http://bootcamp_backend/;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
  }

  location /status {
    add_header Content-Type application/json;
    return 200 '{"status":"Gateway Online"}';
  }
}
```

---

## Config 3 – Individual Routing (Path-based, Tanpa Load Balancer)

Digunakan untuk routing manual per service.

```nginx
log_format debug_port '$remote_addr - $remote_user [$time_local] '
                      '"$request" $status '
                      'TARGET: $upstream_addr '
                      'STATUS: $upstream_status';

access_log /var/log/nginx/access.log debug_port;

server {
  listen 80;
  server_name bootcamptoday;

  location /app1/ {
    proxy_pass http://127.0.0.1:8081/;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
  }

  location /app2/ {
    proxy_pass http://127.0.0.1:8082/;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
  }

  location /app3/ {
    proxy_pass http://127.0.0.1:8083/;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
  }

  location /status {
    add_header Content-Type application/json;
    return 200 '{"status":"Gateway online - individual routing model"}';
  }
}
```

---

## Rule Emas `proxy_pass`

| Konfigurasi                               | Efek ke Backend     |
| ----------------------------------------- | ------------------- |
| `location /x/` + `proxy_pass http://up/;` | `/x` DIPOTONG       |
| `location /x/` + `proxy_pass http://up;`  | `/x` TIDAK dipotong |

---

## Debug Checklist (WAJIB)

```bash
sudo nginx -t
sudo systemctl reload nginx
sudo tail -f /var/log/nginx/error.log
sudo tail -f /var/log/nginx/access.log
```

Cari di access log:

```
TARGET: 127.0.0.1:808X
```

---

## Best Practice

- Gunakan `127.0.0.1`, **hindari `localhost`**
- Backend **tidak expose port ke publik**
- Selalu gunakan trailing slash pada API Gateway
- Satu config = satu tujuan (gateway / routing)

---

> Dengan catatan ini, kamu sudah punya **fondasi Nginx reverse proxy level production (non-Docker)** yang siap dipakai di server kecil maupun VM.
