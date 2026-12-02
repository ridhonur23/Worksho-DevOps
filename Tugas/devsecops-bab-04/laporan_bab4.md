# TUGAS PRAKTIKUM WORKSHOP DEVOPS BAB 4

**Dosen Pengampu:** Dr. Ferry Astika Saputra, ST, M.Sc  
**Disusun Oleh:** Moch Ridho Nur Mahendra Putra (3126640063)  
**Program Studi:** D4 - LJ Teknik Informatika / Program Studi D4 Teknik Informatika  
**Institusi:** Politeknik Elektronika Negeri Surabaya (PENS)  
**Tahun:** 2026  

---

## 1. Direktori Kerja

```bash
C:\Users\ridho>wsl -d Ubuntu
mkdir -p ~/docker-lab/bab-4/{apache/sites,nginx/conf,certs,logs/nginx,app}
cd ~/docker-lab/bab-4
```

Pemeriksaan struktur direktori:
```bash
ls -l
```
Output menunjukkan direktori: `apache`, `app`, `certs`, `logs`, `nginx`.

---

## 2. File Konfigurasi dan Kode Sumber

### Sertifikat TLS Laboratorium
```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout certs/lab.key -out certs/lab.crt \
  -subj "/CN=localhost"
chmod 644 certs/lab.crt
```

### File `compose.yaml`
```yaml
name: bab-4
services:
  proxy:
    image: nginx:alpine
    ports:
      - "127.0.0.1:8080:80"
      - "127.0.0.1:8443:443"
    volumes:
      - ./nginx/conf:/etc/nginx/conf.d:ro
      - ./certs:/etc/nginx/certs:ro
      - ./logs/nginx:/var/log/nginx
    networks:
      - web-net
    depends_on:
      apache-web:
        condition: service_started
      flask-app:
        condition: service_healthy

  apache-web:
    image: httpd:2.4-alpine
    volumes:
      - ./apache/sites:/usr/local/apache2/htdocs:ro
    networks:
      - web-net

  flask-app:
    build:
      context: ./app
    networks:
      - web-net
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:5000/health')"]
      interval: 5s
      timeout: 35s
      retries: 5
      start_period: 5s

networks:
  web-net:
```

### File `nginx/conf/default.conf`
```nginx
upstream apache_backend {
    server apache-web:80;
}

upstream flask_backend {
    server flask-app:5000;
}

server {
    listen 80;
    server_name localhost;
    return 301 https://$host:8443$request_uri;
}

server {
    listen 443 ssl;
    server_name localhost;

    ssl_certificate /etc/nginx/certs/lab.crt;
    ssl_certificate_key /etc/nginx/certs/lab.key;
    ssl_protocols TLSv1.2 TLSv1.3;

    add_header X-Content-Type-Options "nosniff" always;
    add_header X-Frame-Options "DENY" always;
    add_header Referrer-Policy "no-referrer" always;

    location / {
        proxy_pass http://apache_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /api/ {
        proxy_pass http://flask_backend/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### File `apache/sites/index.html`
```html
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<title>DevSecOps Bab 4</title>
</head>
<body>
<h1>Apache di Belakang Nginx</h1>
<p>Halaman Bab 4 berhasil dilayani melalui reverse proxy.</p>
<p><a href="/api/">Uji Flask API milik Ridho</a></p>
</body>
</html>
```

### File `app/requirements.txt`
```text
Flask==3.1.2
gunicorn==23.0.0
```

### File `app/app.py`
```python
from flask import Flask, jsonify, request
app = Flask(__name__)

@app.get("/")
def index():
    return jsonify(
        status="ok",
        service="flask-app",
        message="API Bab 4 berhasil diakses melalui Nginx",
        forwarded_proto=request.headers.get("X-Forwarded-Proto"),
    )

@app.get("/health")
def health():
    return jsonify(status="healthy"), 200
```

### File `app/Dockerfile`
```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py .
RUN useradd --system --uid 10001 --no-create-home appuser
USER appuser
EXPOSE 5000
CMD ["gunicorn", "--bind", "0.0.0.0:5000", "--workers", "2", "app:app"]
```

---

## 3. Validasi & Pengujian Stack

### Validasi Struktur & Konfigurasi
```bash
find -maxdepth 3 -type f | sort
docker compose config
docker compose config --services
```

### Build & Menjalankan Stack
```bash
docker compose up -d --build
```
Container yang berjalan:
* `bab-4-apache-web-1` (HTTPd 2.4-alpine)
* `bab-4-flask-app-1` (Flask app via Gunicorn, status healthy)
* `bab-4-proxy-1` (Nginx reverse proxy, port 8080 & 8443)

### Pengujian Cepat
1. **HTTP Redirect ke HTTPS:**
   ```bash
   curl -I http://localhost:8080/
   ```
2. **Halaman Apache melalui Nginx:**
   ```bash
   curl -k -i https://localhost:8443/
   ```
3. **Flask API melalui Nginx:**
   ```bash
   curl -k https://localhost:8443/api/
   ```
4. **Health Endpoint Flask:**
   ```bash
   curl -k -i https://localhost:8443/api/health
   ```
5. **Informasi TLS:**
   ```bash
   openssl s_client -connect localhost:8443 -servername localhost -brief </dev/null
   ```

### Pemeriksaan Isolasi & Jaringan
* Menggunakan docker network `bab-4_web-net` dengan subnet `172.19.0.0/16`.
* Apache dan Flask tidak memiliki published port langsung ke host (terisolasi dalam network privat), hanya proxy (Nginx) yang membuka port publik (`127.0.0.1:8080` dan `127.0.0.1:8443`).

---

## 4. Checklist Kelulusan Praktikum
* `docker compose config` tidak menghasilkan galat.
* `flask-app` berstatus `healthy`.
* HTTP port 8080 menghasilkan redirect `301`.
* HTTPS port 8443 menampilkan halaman Apache.
* `/api/` menghasilkan JSON Flask.
* TLS 1.2 atau TLS 1.3 berhasil dinegosiasikan.
* Apache dan Flask tidak memiliki published port.
* Request tercatat pada access log Nginx.

---

## 5. Ringkasan Peta Konsep Bab 4
1. **Web Service Container:** Apache dan Nginx sebagai web server container yang portabel dan repeatable.
2. **Web Service sebagai Boundary Aplikasi:** Reverse proxy memisahkan interface publik dari backend internal.
3. **HTTP, Routing & Header:** Routing berbasis host/path (`/` ke Apache, `/api/` ke Flask) dengan header penerusan (`Host`, `X-Forwarded-For`, `X-Forwarded-Proto`).
4. **TLS & Sertifikat:** Terminasi TLS pada reverse proxy menggunakan sertifikat self-signed untuk lab (produksi menggunakan CA terpercaya).
5. **Availability & Failure Mode:** Health check (liveness & readiness) dan penanganan timeout/error.
6. **Logging:** Access log dan error log melalui bind mount untuk monitoring dan troubleshooting.
7. **Tata Kelola Perubahan:** Konfigurasi sebagai kode, versioning, review, dan uji integrasi.
