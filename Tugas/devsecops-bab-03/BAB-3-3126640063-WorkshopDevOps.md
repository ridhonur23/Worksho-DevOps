# Laporan Tugas Praktikum Workshop DevOps — Bab 3

- **Dosen Pengampu:** Dr. Ferry Astika Saputra, ST, M.Sc
- **Penyusun:** Moch Ridho Nur Mahendra Putra (3126640063)
- **Program Studi:** D4 - LJ Teknik Informatika, Politeknik Elektronika Negeri Surabaya (PENS)
- **Tahun:** 2026

## 1. Arsitektur Lingkungan Kerja

```bash
mkdir -p ~/docker-lab/bab-3
cd ~/docker-lab/bab-3
```

![Direktori Kerja](images/gambar_02.png)

## 2. User-Defined Bridge Network

```bash
docker network create --driver bridge --subnet 172.20.0.0/16 lab-net
docker run -d --name server-a --network lab-net nginx:alpine
docker run -d --name server-b --network lab-net nginx:alpine
docker exec server-a ping -c 3 server-b
docker rm -f server-a server-b
```

![Network Create](images/gambar_03.png)
![Server A](images/gambar_04.png)
![Server B](images/gambar_05.png)
![Ping Test](images/gambar_06.png)
![Cleanup](images/gambar_07.png)

## 3. Volume Backup dan Restore

```bash
docker volume create data-vol
docker run -d --name writer -v data-vol:/app/data alpine:3.20 sh -c "while true; do date >> /app/data/log.txt; sleep 5; done"
sleep 15
docker rm -f writer
docker run --rm -v data-vol:/data alpine:3.20 cat /data/log.txt
docker run --rm -v data-vol:/source:ro -v $(pwd):/backup alpine:3.20 tar czf /backup/data-vol-backup.tar.gz -C /source .
```

![Volume Create](images/gambar_08.png)
![Writer Container](images/gambar_09.png)
![Remove Writer](images/gambar_10.png)
![Read Log](images/gambar_11.png)
![Backup Volume](images/gambar_12.png)

## 4. Compose Multi-Container (Nginx - Flask - PostgreSQL)

### `docker-compose.yml`

```yaml
services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80"
    volumes:
      - ./html:/usr/share/nginx/html:ro
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
    networks:
      - frontend
    depends_on:
      - app

  app:
    build: ./app
    environment:
      DB_HOST: db
      DB_NAME: labdb
      DB_USER: labuser
      DB_PASS: labpass123
    networks:
      - frontend
      - backend
    depends_on:
      db:
        condition: service_healthy

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: labdb
      POSTGRES_USER: labuser
      POSTGRES_PASSWORD: labpass123
    volumes:
      - pg-data:/var/lib/postgresql/data
    networks:
      - backend
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U labuser -d labdb"]
      interval: 5s
      timeout: 5s
      retries: 5

volumes:
  pg-data:

networks:
  frontend:
  backend:
```

![docker-compose.yml](images/gambar_13.png)
![nginx.conf](images/gambar_14.png)
![html/index.html](images/gambar_15.png)
![requirements.txt](images/gambar_16.png)
![main.py](images/gambar_17.png)
![Dockerfile](images/gambar_18.png)
![docker compose up](images/gambar_19.png)
![curl localhost:8080](images/gambar_20.png)
![curl localhost:8080/api/](images/gambar_21.png)
![nc port 5432](images/gambar_22.png)

## 5. Verifikasi dan Skenario Pengujian

![docker compose ps](images/gambar_23.png)
![docker compose logs](images/gambar_24.png)
![curl -v](images/gambar_25.png)
![docker network ls](images/gambar_26.png)
![docker volume ls](images/gambar_27.png)
![docker inspect](images/gambar_28.png)

## 6. Analisis Troubleshooting, Keamanan, dan Evaluasi

- **Troubleshooting:** Error `No such file or directory` saat menulis `html/index.html` diselesaikan dengan membuat direktori `mkdir -p html app` terlebih dahulu.
- **Keamanan & Operasional:** Hindari kredensial plain-text, jalankan proses aplikasi sebagai user non-root, gunakan TLS/HTTPS untuk trafik eksternal, tetapkan limit resource (`cpus` dan `memory`), serta lakukan backup database (`pg_dump` / volume snapshot) secara berkala.
- **Evaluasi:** User-defined bridge mendukung DNS otomatis antar-container dan isolasi jaringan; bind mount mengekspos path host sehingga perlu pembatasan akses; `docker compose down -v` ikut menghapus named volume; `depends_on` dengan `condition: service_healthy` menunggu database siap menerima koneksi.