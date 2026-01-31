# Spring Boot Nginx Reverse Proxy & API Gateway

Proyek ini mendemonstrasikan implementasi **Nginx sebagai Reverse Proxy dan API Gateway** untuk mengelola beberapa layanan Spring Boot yang berjalan di host (Ubuntu) tanpa Docker.

## 🏗️ Arsitektur

Nginx berfungsi sebagai pintu gerbang utama yang meneruskan request ke layanan backend berdasarkan path atau beban kerja (load balancing).

```mermaid
graph TD
    Client[Client / Public] -->|Port 80| Nginx{Nginx Gateway}
    Nginx -->|Proxy Pass| S1[First Service :8081]
    Nginx -->|Proxy Pass| S2[Second Service :8082]
    Nginx -->|Proxy Pass| S3[Third Service :8083]
```

## ✨ Fitur Utama

- **API Gateway**: Routing request dari satu titik masuk.
- **Load Balancer**: Menggunakan algoritma `least_conn` dengan penambahan `weight`.
- **Rate Limiting**: Membatasi request per IP untuk mencegah abuse.
- **Custom Logging**: Pencatatan port backend target untuk memudahkan debugging.

## 📦 Layanan Backend

Terdapat tiga layanan Spring Boot sederhana:

1. **First Service**: Berjalan di port `8081` (Weight: 3)
2. **Second Service**: Berjalan di port `8082` (Weight: 2)
3. **Third Service**: Berjalan di port `8083` (Weight: 1)

## 🛠️ Persyaratan (Prerequisites)

- **Java 17 atau lebih baru**: Digunakan untuk menjalankan layanan Spring Boot.
- **Maven**: Untuk melakukan build pada layanan.
- **Nginx**: Terinstal pada host (Ubuntu/Debian direkomendasikan).

## 🚀 Cara Menjalankan

### 1. Jalankan Layanan Spring Boot

Masuk ke setiap folder layanan dan jalankan perintah:

```bash
./mvnw spring-boot:run
```

Lakukan hal yang sama untuk `firstservice`, `secondservice`, dan `thirdservice`.

### 2. Konfigurasi Nginx

Salin konfigurasi utama dari [catatan_reverse_proxy_nginx.md](catatan_reverse_proxy_nginx.md) ke file konfigurasi Nginx Anda (biasanya di `/etc/nginx/conf.d/default.conf`).

#### 🌐 Setup Domain Lokal (Opsional)

Jika berjalan secara lokal dan ingin menggunakan domain khusus (misal: `myapp-today`), ikuti langkah berikut:

1. Edit file `/etc/hosts`:
   ```bash
   sudo nano /etc/hosts
   ```
2. Tambahkan baris berikut:
   ```text
   127.0.0.1 myapp-today
   ```
3. Pastikan `server_name` pada konfigurasi Nginx sudah sesuai dengan domain tersebut:
   ```nginx
   server {
       listen 80;
       server_name myapp-today;
       ...
   }
   ```

**Konfigurasi Utama (Gateway & Load Balancer):**

```nginx
#### LOG FORMAT (Sangat direkomendasikan untuk debug)
log_format debug_port '$remote_addr - $remote_user [$time_local] '
                      '"$request" $status '
                      'TARGET: $upstream_addr '
                      'STATUS: $upstream_status';

access_log /var/log/nginx/access.log debug_port;

#### LOAD BALANCER
upstream api_backend {
  least_conn;
  server 127.0.0.1:8081 weight=3;
  server 127.0.0.1:8082 weight=2;
  server 127.0.0.1:8083 weight=1;
}

server {
  listen 80;
  server_name myapp-today;

  location /api/main/ {
    limit_req zone=api_limit burst=20 nodelay;
    proxy_pass http://api_backend/;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
  }
}
```

### 3. Reload Nginx

Setelah mengubah konfigurasi, jalankan:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

## 🔗 Pemetaan Endpoint (Mapping)

Karena adanya trailing slash `/` pada `proxy_pass`, prefix `/api/main/` akan dipotong sebelum dikirim ke backend.

| Request URL (Client)                   | URL yang Diterima Backend | Target Service            |
| -------------------------------------- | ------------------------- | ------------------------- |
| `http://myapp-today/api/main/products` | `/products`               | Load Balanced (8081-8083) |
| `http://myapp-today/api/main/v1/user`  | `/v1/user`                | Load Balanced (8081-8083) |
| `http://myapp-today/status`            | (Internal Response)       | Nginx                     |

## 🔄 Alternatif: Individual Routing

Jika Anda ingin mengarahkan path tertentu ke service tertentu secara manual (tanpa load balancer), gunakan konfigurasi ini:

```nginx
location /app1/ {
    proxy_pass http://127.0.0.1:8081/;
}
location /app2/ {
    proxy_pass http://127.0.0.1:8082/;
}
```

## 🔍 Verifikasi & Debugging

Gunakan perintah berikut untuk memantau request:

```bash
# Monitor log untuk melihat target backend (berkat custom log format)
sudo tail -f /var/log/nginx/access.log

# Cek status gateway
curl http://myapp-today/status
```

## 📝 Catatan Penting

- Gunakan `127.0.0.1` sebagai target backend alih-alih `localhost`.
- Pastikan trailing slash pada `location` dan `proxy_pass` sinkron agar path stripping berjalan benar.
- Selalu jalankan `nginx -t` sebelum reload untuk memastikan tidak ada typo pada config.
