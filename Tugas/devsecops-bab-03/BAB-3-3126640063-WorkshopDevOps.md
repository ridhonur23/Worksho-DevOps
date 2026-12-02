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

## Analisis Troubleshooting dan Diagnostik

1. **Masalah yang Terjadi:**
   - Saat mengeksekusi perintah pembuatan file HTML `cat << 'EOF' > html/index.html`, sistem mengembalikan error:
     ```bash
     -bash: html/index.html: No such file or directory
     ```

2. **Diagnostik:**
   - Pemeriksaan hierarki direktori menggunakan perintah shell menunjukkan bahwa subdirektori `html/` dan `app/` belum dibuat di dalam path `~/docker-lab/bab-3`.

3. **Tindakan Perbaikan:**
   - Membuat direktori tujuan menggunakan perintah `mkdir -p html app`.
   - Mengulangi proses penulisan file HTML dan komponen aplikasi Flask setelah direktori berhasil dibuat.

## Analisis Risiko Keamanan dan Operasional

1. **Risiko Keamanan:**
   - Kredensial database (`POSTGRES_USER`, `POSTGRES_PASSWORD`) ditulis secara eksplisit (*plain-text*) di dalam file `docker-compose.yml`.
   - Container aplikasi Flask berjalan menggunakan user `root` secara default sehingga meningkatkan risiko penyalahgunaan hak akses apabila container berhasil diretas.
   - Lalu lintas HTTP pada port 8080 belum dienkripsi menggunakan SSL/TLS sehingga berisiko disadap.

2. **Risiko Operasional:**
   - **Ketiadaan Limitasi Resource:** Tidak adanya batasan penggunaan Memory dan CPU dapat memicu kondisi *Out-of-Memory* (OOM) pada host apabila container mengalami *memory leak* atau menggunakan resource secara berlebihan.

## Rekomendasi Perbaikan (Production-Like Environment)

1. **Manajemen Kredensial:**
   - Gunakan Docker Secrets atau variabel lingkungan yang bersumber dari file `.env` untuk memisahkan kredensial dari manifest Docker Compose.
   - Pastikan file `.env` tidak dimasukkan ke repository Git.

2. **Security Hardening:**
   - Tambahkan instruksi `USER` pada Dockerfile Flask agar aplikasi berjalan menggunakan user non-root.
   - Terapkan Reverse Proxy HTTPS menggunakan Nginx dengan sertifikat SSL/TLS dari Certbot atau Let's Encrypt.

3. **Pembatasan Resource:**
   - Deklarasikan batasan penggunaan CPU dan Memory pada file `docker-compose.yml` untuk mencegah penggunaan resource secara berlebihan.

   Contoh konfigurasi:

   ```yaml
   deploy:
     resources:
       limits:
         cpus: '0.50'
         memory: 256M
   ```

4. **Strategi Backup Otomatis:**
   - Jadwalkan proses backup database PostgreSQL secara berkala menggunakan `pg_dump` yang diintegrasikan dengan cron job.
   - Simpan hasil backup pada lokasi penyimpanan terpisah atau layanan cloud storage.

## Evaluasi dan Latihan Mandiri

1. **Mengapa user-defined bridge lebih baik daripada default bridge untuk multi-container application?**

   User-defined bridge menyediakan fitur *Automatic DNS Resolution* antar-container berdasarkan nama service atau container dan memberikan isolasi jaringan yang lebih baik dibandingkan default bridge.

2. **Apa risiko bind mount terhadap keamanan host?**

   Bind mount memberikan akses langsung container ke sistem file host. Jika container diretas atau berjalan sebagai root, penyerang dapat mengubah atau menghapus file sensitif milik host.

3. **Apa perbedaan `docker compose down` dan `docker compose down -v`?**

   Perintah `docker compose down` hanya menghentikan dan menghapus container serta network. Sementara itu, penambahan opsi `-v` akan menghapus seluruh Named Volume yang terikat pada stack tersebut sehingga berisiko menyebabkan kehilangan data permanen.

4. **Kapan `depends_on` dengan healthcheck lebih tepat daripada `depends_on` biasa?**

   Penggunaan `condition: service_healthy` memastikan container yang bergantung pada service lain (seperti aplikasi) baru dijalankan setelah service utama (database) benar-benar siap menerima koneksi, bukan sekadar ketika container database mulai diinisialisasi.

5. **Bagaimana strategi backup volume untuk database produksi?**

   Menggunakan perkakas native seperti `pg_dump` atau `pg_dumpall` secara berkala (*scheduled backup*), mengaktifkan *Write-Ahead Logging* (WAL) streaming ke storage terpisah, serta menguji prosedur *disaster recovery* secara berkala.
