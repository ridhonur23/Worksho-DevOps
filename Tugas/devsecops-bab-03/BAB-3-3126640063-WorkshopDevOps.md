# Laporan Tugas Praktikum Workshop DevOps — Bab 3

- **Dosen Pengampu:** Dr. Ferry Astika Saputra, ST, M.Sc
- **Penyusun:** Moch Ridho Nur Mahendra Putra (3126640063)
- **Program Studi:** D4 - LJ Teknik Informatika, Politeknik Elektronika Negeri Surabaya (PENS)
- **Tahun:** 2026

## 1. Arsitektur Lingkungan Kerja

Membuat direktori kerja untuk menyimpan seluruh konfigurasi dan file praktikum Bab 3.

```bash
mkdir -p ~/docker-lab/bab-3
cd ~/docker-lab/bab-3
```

![Direktori Kerja](images/gambar_02.png)

## 2. User-Defined Bridge Network

Membuat jaringan Docker khusus menggunakan driver bridge untuk menghubungkan beberapa container.

```bash
docker network create --driver bridge --subnet 172.20.0.0/16 lab-net
docker run -d --name server-a --network lab-net nginx:alpine
docker run -d --name server-b --network lab-net nginx:alpine
docker exec server-a ping -c 3 server-b
docker rm -f server-a server-b
```

**Penjelasan Perintah:**

1. **Membuat Docker Network**

   ```bash
   docker network create --driver bridge --subnet 172.20.0.0/16 lab-net
   ```

   Membuat jaringan kustom baru bernama `lab-net` dengan rentang IP `172.20.0.0/16`.

   ![Network Create](images/gambar_03.png)

2. **Menjalankan Container Server A**

   ```bash
   docker run -d --name server-a --network lab-net nginx:alpine
   ```

   Menjalankan container Nginx pertama bernama `server-a` secara background (`-d`) di dalam jaringan `lab-net`.

   ![Server A](images/gambar_04.png)

3. **Menjalankan Container Server B**

   ```bash
   docker run -d --name server-b --network lab-net nginx:alpine
   ```

   Menjalankan container Nginx kedua bernama `server-b` pada jaringan yang sama.

   ![Server B](images/gambar_05.png)

4. **Menguji Konektivitas Antarcontainer**

   ```bash
   docker exec server-a ping -c 3 server-b
   ```

   Menguji konektivitas dan DNS resolution bawaan Docker dengan mengirimkan tiga paket ICMP dari `server-a` menuju `server-b` menggunakan nama container.

   ![Ping Test](images/gambar_06.png)

5. **Membersihkan Container**

   ```bash
   docker rm -f server-a server-b
   ```

   Menghapus container `server-a` dan `server-b` agar tidak membebani resource host.

   ![Cleanup](images/gambar_07.png)

## 3. Volume Backup dan Restore

Pada tahap ini dilakukan pengujian penggunaan Docker Volume untuk memastikan data tetap tersimpan meskipun container dihapus. Selain itu, dilakukan pencadangan data menggunakan arsip TAR.

```bash
docker volume create data-vol
docker run -d --name writer -v data-vol:/app/data alpine:3.20 sh -c "while true; do date >> /app/data/log.txt; sleep 5; done"
sleep 15
docker rm -f writer
docker run --rm -v data-vol:/data alpine:3.20 cat /data/log.txt
docker run --rm -v data-vol:/source:ro -v $(pwd):/backup alpine:3.20 tar czf /backup/data-vol-backup.tar.gz -C /source .
```

**Penjelasan Perintah:**

1. **Membuat Docker Volume**

   ```bash
   docker volume create data-vol
   ```

   Membuat named volume bernama `data-vol` untuk menyimpan data secara persisten.

   ![Volume Create](images/gambar_08.png)

2. **Menjalankan Container Writer**

   ```bash
   docker run -d --name writer -v data-vol:/app/data alpine:3.20 sh -c "while true; do date >> /app/data/log.txt; sleep 5; done"
   ```

   Menjalankan container `writer` yang memasang volume `data-vol` ke direktori `/app/data`. Container akan menuliskan tanggal dan waktu ke file `log.txt` setiap lima detik.

   Perintah `sleep 15` digunakan untuk menunggu selama 15 detik agar proses penulisan log berjalan beberapa kali.

   ![Writer Container](images/gambar_09.png)

3. **Menghapus Container Writer**

   ```bash
   docker rm -f writer
   ```

   Menghapus container `writer` untuk membuktikan bahwa data pada Docker Volume tidak ikut terhapus meskipun container dihancurkan.

   ![Remove Writer](images/gambar_10.png)

4. **Memeriksa Persistensi Data**

   ```bash
   docker run --rm -v data-vol:/data alpine:3.20 cat /data/log.txt
   ```

   Menjalankan container sementara untuk membaca isi file `/data/log.txt` di dalam `data-vol`. Tahap ini dilakukan untuk memverifikasi bahwa data tetap tersedia setelah container sebelumnya dihapus.

   ![Read Log](images/gambar_11.png)

5. **Melakukan Backup Volume**

   ```bash
   docker run --rm -v data-vol:/source:ro -v $(pwd):/backup alpine:3.20 tar czf /backup/data-vol-backup.tar.gz -C /source .
   ```

   Menjalankan container sementara untuk mengompres seluruh isi `data-vol` yang dipasang dalam mode read-only (`ro`) menjadi file arsip `data-vol-backup.tar.gz` pada direktori host saat ini.

   ![Backup Volume](images/gambar_12.png)

## 4. Compose Multi-Container (Nginx, Flask, dan PostgreSQL)

Pada tahap ini dibuat lingkungan aplikasi yang terdiri dari tiga service utama, yaitu Nginx sebagai web server, Flask sebagai backend aplikasi, dan PostgreSQL sebagai database.

### 4.1 Konfigurasi Docker Compose

**File `docker-compose.yml`**

File ini digunakan untuk mendefinisikan service, jaringan, volume, serta hubungan dependensi antarcontainer.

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

Konfigurasi tersebut membagi komunikasi aplikasi menjadi dua jaringan, yaitu `frontend` dan `backend`. Nginx terhubung ke jaringan frontend, sedangkan PostgreSQL hanya terhubung ke jaringan backend. Flask berada pada kedua jaringan sehingga dapat menerima request dari Nginx sekaligus berkomunikasi dengan database.

Selain itu, penggunaan `healthcheck` memastikan PostgreSQL sudah siap menerima koneksi sebelum service Flask dijalankan.

![docker-compose.yml](images/gambar_13.png)

### 4.2 Konfigurasi Nginx (`nginx.conf`)

Konfigurasi Nginx digunakan untuk mengatur layanan web server dan reverse proxy. Request yang mengakses halaman utama akan dilayani oleh Nginx, sedangkan request dengan path `/api/` diteruskan ke aplikasi Flask.

![nginx.conf](images/gambar_14.png)

### 4.3 Halaman HTML (`html/index.html`)

File `index.html` digunakan sebagai halaman utama aplikasi yang ditampilkan melalui web server Nginx.

![html/index.html](images/gambar_15.png)

### 4.4 Kebutuhan Python (`app/requirements.txt`)

File `requirements.txt` berisi daftar library Python yang diperlukan untuk menjalankan aplikasi Flask dan melakukan koneksi ke PostgreSQL.

![requirements.txt](images/gambar_16.png)

### 4.5 Kode Backend Flask (`app/main.py`)

Aplikasi Flask digunakan sebagai backend untuk menangani request API. Selain itu, aplikasi melakukan koneksi ke PostgreSQL untuk memastikan komunikasi antara backend dan database berjalan dengan baik.

![main.py](images/gambar_17.png)

### 4.6 Image Build Specification (`app/Dockerfile`)

Dockerfile digunakan untuk menentukan proses pembangunan image aplikasi Flask, termasuk pemilihan base image, instalasi dependency, penyalinan source code, dan perintah menjalankan aplikasi.

![Dockerfile](images/gambar_18.png)

### 4.7 Build dan Menjalankan Container

```bash
docker compose up -d --build
```

Perintah `docker compose up -d --build` digunakan untuk membangun image aplikasi berdasarkan Dockerfile sekaligus menjalankan seluruh service yang didefinisikan dalam file `docker-compose.yml`.

Hasilnya menunjukkan proses build berhasil diselesaikan, image berhasil disiapkan, serta network dan volume Docker berhasil dibuat. Container kemudian dijalankan di background menggunakan opsi `-d`.

![docker compose up](images/gambar_19.png)

### 4.8 Pengujian Akses Web Nginx

Pengujian dilakukan untuk memastikan web server Nginx dapat diakses melalui port 8080 pada host.

Hasil pengujian menunjukkan HTTP/1.1 `200 OK` dan respons berupa kode HTML. Hal tersebut membuktikan bahwa Nginx berhasil melayani static file `index.html`.

![curl localhost:8080](images/gambar_20.png)

### 4.9 Pengujian Reverse Proxy Flask dan PostgreSQL

Pengujian dilakukan untuk memastikan Nginx dapat meneruskan request dengan path `/api/` ke aplikasi Flask, kemudian Flask melakukan query ke PostgreSQL.

Respons JSON `{"status": "connected"}` mengonfirmasi bahwa seluruh rantai komunikasi aplikasi hingga database berjalan dengan normal.

![curl localhost:8080/api/](images/gambar_21.png)

### 4.10 Pengujian Isolasi Port Database

Pengujian dilakukan untuk memastikan port 5432 milik PostgreSQL tidak dapat diakses secara langsung dari host.

Pesan `Connection refused` menunjukkan bahwa database berada di dalam jaringan internal backend dan port-nya tidak dipetakan ke host. Konfigurasi ini diterapkan untuk membatasi akses langsung ke database.

![nc port 5432](images/gambar_22.png)

## 5. Verifikasi dan Skenario Pengujian

Tahap verifikasi dilakukan untuk memeriksa kondisi container, membaca log, serta memastikan konfigurasi jaringan dan volume berjalan sesuai dengan yang diharapkan.

1. **Memeriksa Status Container**

   ```bash
   docker compose ps
   ```

   Menampilkan status seluruh container yang dikelola oleh Docker Compose. Hasil pemeriksaan digunakan untuk mengetahui apakah service berjalan dan apakah database telah mencapai kondisi `healthy`.

   ![docker compose ps](images/gambar_23.png)

2. **Memeriksa Log Container**

   ```bash
   docker compose logs --tail 100
   ```

   Menampilkan 100 baris log terakhir dari seluruh container untuk membantu proses diagnosis apabila terjadi error atau exception pada aplikasi.

   ![docker compose logs](images/gambar_24.png)

3. **Menguji Koneksi HTTP**

   ```bash
   curl -v http://localhost:8080
   ```

   Melakukan request HTTP dengan mode verbose untuk melihat header respons, status koneksi, serta informasi komunikasi antara client dan web server.

   ![curl -v](images/gambar_25.png)

4. **Memeriksa Jaringan Docker**

   ```bash
   docker network ls
   ```

   Menampilkan daftar seluruh jaringan Docker yang terdaftar pada sistem host.

   ![docker network ls](images/gambar_26.png)

5. **Memeriksa Docker Volume**

   ```bash
   docker volume ls
   ```

   Menampilkan daftar seluruh named volume yang tersedia pada sistem host.

   ![docker volume ls](images/gambar_27.png)

6. **Memeriksa Detail Container**

   ```bash
   docker inspect <container-name>
   ```

   Menampilkan informasi detail konfigurasi internal container dalam format JSON, seperti alokasi IP, mount path, environment variables, dan status healthcheck.

   ![docker inspect](images/gambar_28.png)

## 6. Analisis Troubleshooting dan Diagnostik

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

## 7. Analisis Risiko Keamanan dan Operasional

1. **Risiko Keamanan:**
   - Kredensial database (`POSTGRES_USER`, `POSTGRES_PASSWORD`) ditulis secara eksplisit (*plain-text*) di dalam file `docker-compose.yml`.
   - Container aplikasi Flask berjalan menggunakan user `root` secara default sehingga meningkatkan risiko penyalahgunaan hak akses apabila container berhasil diretas.
   - Lalu lintas HTTP pada port 8080 belum dienkripsi menggunakan SSL/TLS sehingga berisiko disadap.

2. **Risiko Operasional:**
   - **Ketiadaan Limitasi Resource:** Tidak adanya batasan penggunaan Memory dan CPU dapat memicu kondisi *Out-of-Memory* (OOM) pada host apabila container mengalami *memory leak* atau menggunakan resource secara berlebihan.

## 8. Rekomendasi Perbaikan (Production-Like Environment)

1. **Manajemen Kredensial:**
   - Gunakan Docker Secrets atau variabel lingkungan yang bersumber dari file `.env` untuk memisahkan kredensial dari manifest Docker Compose.
   - Pastikan file `.env` dimasukkan ke `.gitignore` agar tidak terunggah ke repository Git.

2. **Security Hardening:**
   - Tambahkan instruksi `USER` pada Dockerfile Flask agar aplikasi berjalan menggunakan user non-root.
   - Terapkan Reverse Proxy HTTPS menggunakan Nginx dengan sertifikat SSL/TLS dari Certbot atau Let's Encrypt untuk mengamankan komunikasi.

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
   - Lakukan pengujian restore secara berkala untuk memastikan data hasil backup dapat dipulihkan.

## 9. Evaluasi dan Latihan Mandiri

### 1. Mengapa user-defined bridge lebih baik daripada default bridge untuk multi-container application?

User-defined bridge menyediakan fitur *Automatic DNS Resolution* antar-container berdasarkan nama service atau container dan memberikan isolasi jaringan yang lebih baik dibandingkan default bridge. Dengan demikian, container dapat saling berkomunikasi menggunakan nama tanpa harus mengetahui alamat IP masing-masing.

### 2. Apa risiko bind mount terhadap keamanan host?

Bind mount memberikan akses langsung container ke sistem file host. Jika container diretas atau berjalan sebagai root, penyerang dapat mengubah atau menghapus file sensitif milik host. Oleh karena itu, penggunaan bind mount perlu dibatasi pada direktori yang benar-benar dibutuhkan dan menggunakan mode read-only apabila memungkinkan.

### 3. Apa perbedaan `docker compose down` dan `docker compose down -v`?

Perintah `docker compose down` hanya menghentikan dan menghapus container serta network. Sementara itu, penambahan opsi `-v` akan menghapus seluruh Named Volume yang terikat pada stack tersebut sehingga berisiko menyebabkan kehilangan data permanen.

### 4. Kapan `depends_on` dengan healthcheck lebih tepat daripada `depends_on` biasa?

Penggunaan `condition: service_healthy` memastikan container yang bergantung pada service lain, seperti aplikasi, baru dijalankan setelah service utama (database) benar-benar siap menerima koneksi, bukan sekadar ketika container database mulai diinisialisasi.

### 5. Bagaimana strategi backup volume untuk database produksi?

Menggunakan perkakas native seperti `pg_dump` atau `pg_dumpall` secara berkala (*scheduled backup*), mengaktifkan *Write-Ahead Logging* (WAL) streaming ke storage terpisah, serta menguji prosedur *disaster recovery* secara berkala. Strategi ini bertujuan untuk mengurangi risiko kehilangan data dan memastikan database dapat dipulihkan ketika terjadi gangguan.

### Kesimpulan

## 10. Kesimpulan

Berdasarkan hasil praktikum Workshop DevOps Bab 3, dapat disimpulkan bahwa Docker menyediakan lingkungan yang terstruktur untuk menjalankan dan mengelola aplikasi berbasis multi-container. Melalui praktikum ini, telah dipelajari penerapan User-Defined Bridge Network untuk menghubungkan beberapa container menggunakan nama container sebagai identitas komunikasi, sehingga komunikasi antarservice dapat dilakukan dengan lebih mudah dan terisolasi.

Praktikum penggunaan Docker Volume juga menunjukkan bahwa data dapat tetap tersimpan meskipun container dihapus. Proses backup menggunakan arsip TAR berhasil memberikan pemahaman mengenai pentingnya pengelolaan dan pencadangan data untuk menghindari kehilangan informasi. Selain itu, implementasi Docker Compose dengan Nginx, Flask, dan PostgreSQL berhasil menunjukkan bagaimana beberapa service dapat diintegrasikan dalam satu lingkungan aplikasi. Hasil pengujian HTTP memperoleh respons `200 OK`, sedangkan pengujian endpoint API menghasilkan respons JSON `{"status": "connected"}`. Hal ini membuktikan bahwa komunikasi antara Nginx, Flask, dan PostgreSQL telah berjalan sesuai konfigurasi.

Dari sisi keamanan dan operasional, praktikum ini memberikan pemahaman mengenai pentingnya isolasi jaringan, pembatasan akses database, pengelolaan kredensial, penggunaan user non-root, serta pembatasan resource container. Proses troubleshooting juga memberikan pengalaman dalam mengidentifikasi kesalahan konfigurasi direktori dan memperbaikinya melalui pemeriksaan struktur file serta pembuatan direktori yang diperlukan.

Secara keseluruhan, praktikum ini memberikan pemahaman dan pengalaman langsung dalam membangun, menghubungkan, menguji, serta mengelola aplikasi berbasis container menggunakan Docker. Konsep yang telah dipelajari menjadi dasar penting dalam membangun lingkungan aplikasi yang lebih terisolasi, terintegrasi, aman, dan mudah dikelola, khususnya untuk penerapan DevOps pada lingkungan pengembangan maupun production-like environment.
