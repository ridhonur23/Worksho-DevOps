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
docker network create --driver bridge --subnet 172.20.0.0/16 lab-net 
Membuat jaringan kustom baru bernama lab-net dengan rentang IP 
172.20.0.0/16. 
![Network Create](images/gambar_03.png)

docker run -d --name server-a --network lab-net nginx:alpine 
Menjalankan container web server Nginx pertama bernama server-a secara 
background (-d) di dalam jaringan lab-net. 
![Server A](images/gambar_04.png)

docker run -d --name server-b --network lab-net nginx:alpine 
Menjalankan container Nginx kedua bernama server-b di dalam jaringan yang 
sama. 
![Server B](images/gambar_05.png)

docker exec server-a ping -c 3 server-b 
Menguji konektivitas dan DNS resolution bawaan Docker dengan mengirimkan 3 
paket ICMP ping dari server-a menuju server-b menggunakan nama containernya.
![Ping Test](images/gambar_06.png)

docker rm -f server-a server-b 
Menghapus container server-a dan server-b secara paksa agar tidak membebani 
resource host. 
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

docker volume create data-vol 
Membuat named volume terkelola bernama data-vol untuk penyimpanan data 
permanen.
![Volume Create](images/gambar_08.png)

docker run -d --name writer -v data-vol:/app/data alpine:3.20 sh -c "...": 
Menjalankan container writer yang memasang (mount) data-vol ke lokasi 
/app/data dan terus menerus menuliskan tanggal/waktu ke file log.txt setiap 5 
detik. sleep 15: Menunggu selama 15 detik agar perintah penulisan log di dalam 
container sempat berjalan beberapa kali. 
![Writer Container](images/gambar_09.png)

docker rm -f writer 
Menghapus container writer untuk membuktikan bahwa data tidak akan hilang 
meskipun containernya dihancurkan.
![Remove Writer](images/gambar_10.png)

docker run --rm -v data-vol:/data alpine:3.20 cat /data/log.txt 
Menjalankan container sementara (--rm) untuk membaca isi file /data/log.txt di 
dalam data-vol guna memverifikasi persistensi data. 
![Read Log](images/gambar_11.png)

docker run --rm -v data-vol:/source:ro -v $(pwd):/backup alpine:3.20 tar czf 
/backup/data-vol-backup.tar.gz -C /source . 
Menjalankan container sementara untuk mengompres seluruh isi data-vol (yang 
di-mount secara read-only) menjadi file arsip data-vol-backup.tar.gz di folder host 
saat ini.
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
docker-compose.yml 
Jalankan untuk membuat file docker-compose.yml dengan format indentasi 
YAML yang sudah dirapikan: 
![docker-compose.yml](images/gambar_13.png)

Konfigurasi Nginx (nginx.conf) 
![nginx.conf](images/gambar_14.png)

onfigurasi Nginx (nginx.conf) 
![html/index.html](images/gambar_15.png)

Kebutuhan Python (app/requirements.txt) 
![requirements.txt](images/gambar_16.png)

Kode Backend Flask
![main.py](images/gambar_17.png)

Image Build Specification
![Dockerfile](images/gambar_18.png)

Perintah docker compose up -d --build digunakan untuk membangun image aplikasi berdasarkan Dockerfile sekaligus menjalankan seluruh service yang didefinisikan dalam file compose.yaml. Hasilnya menunjukkan proses build berhasil diselesaikan, image berhasil disiapkan, serta network dan volume Docker berhasil dibuat. Container kemudian dijalankan di background menggunakan opsi -d.
![docker compose up](images/gambar_19.png)

Menguji akses ke web server Nginx pada port 8080 host. Header HTTP/1.1 
200 OK dan kembalian kode HTML membuktikan bahwa Nginx berhasil 
melayani static file index.html.
![curl localhost:8080](images/gambar_20.png)

Menguji alur kerja reverse proxy Nginx yang memposting ulang request jalur 
/api/ ke aplikasi Flask, lalu Flask melakukan query ke PostgreSQL. Response 
JSON {"status": "connected"} mengonfirmasi bahwa seluruh rantai komunikasi 
aplikasi hingga ke database berjalan normal. 
![curl localhost:8080/api/](images/gambar_21.png)

Mengecek apakah port 5432 (PostgreSQL) dapat diakses langsung dari host. 
Pesan Connection refused membuktikan isolasi jaringan berhasil, karena 
database berada di dalam jaringan internal (backend) dan port-nya sengaja 
tidak dipetakan ke host demi keamanan. 
![nc port 5432](images/gambar_22.png)

## 5. Verifikasi dan Skenario Pengujian

1. docker compose ps 
Mengecek status running/healthy seluruh service yang dikelola oleh Docker 
Compose.
![docker compose ps](images/gambar_23.png)

2. docker compose logs --tail 100 
Menampilkan 100 baris log terakhir dari seluruh container untuk mendiagnosis 
error/exception. 
![docker compose logs](images/gambar_24.png)

3. curl -v http://localhost:8080 
Melakukan request HTTP dengan mode verbose untuk melihat header respon 
dan status koneksi web server.
![curl -v](images/gambar_25.png)

4. docker network ls 
Menampilkan daftar seluruh jaringan Docker yang terdaftar di sistem.
![docker network ls](images/gambar_26.png)

5. docker volume ls 
Menampilkan daftar seluruh named volume yang ada di sistem host.
![docker volume ls](images/gambar_27.png)

6. docker inspect <container-name> 
Membuka informasi detail konfigurasi internal container (seperti alokasi IP, 
mount path, environment variables, dan status healthcheck) dalam bentuk 
JSON.
![docker inspect](images/gambar_28.png)

## 6. Analisis Troubleshooting, Keamanan, dan Evaluasi

- **Troubleshooting:** Error `No such file or directory` saat menulis `html/index.html` diselesaikan dengan membuat direktori `mkdir -p html app` terlebih dahulu.
- **Keamanan & Operasional:** Hindari kredensial plain-text, jalankan proses aplikasi sebagai user non-root, gunakan TLS/HTTPS untuk trafik eksternal, tetapkan limit resource (`cpus` dan `memory`), serta lakukan backup database (`pg_dump` / volume snapshot) secara berkala.
- **Evaluasi:** User-defined bridge mendukung DNS otomatis antar-container dan isolasi jaringan; bind mount mengekspos path host sehingga perlu pembatasan akses; `docker compose down -v` ikut menghapus named volume; `depends_on` dengan `condition: service_healthy` menunggu database siap menerima koneksi.
