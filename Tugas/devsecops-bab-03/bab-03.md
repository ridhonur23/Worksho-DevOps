# Laporan Praktikum Workshop DevOps — Bab 3
## Docker Compose: Nginx, Flask, dan PostgreSQL

**Dosen Pengampu:** Dr. Ferry Astika Saputra, ST, M.Sc  
**Disusun oleh:** Moch Ridho Nur Mahendra Putra (3126640063)  
**Program:** D4 - LJ Teknik Informatika  
**Institusi:** Politeknik Elektronika Negeri Surabaya  
**Tahun:** 2026

---

## 1. Tujuan Praktikum

Praktikum Bab 3 bertujuan membangun aplikasi multi-container menggunakan Docker Compose. Stack terdiri dari Nginx sebagai web server dan reverse proxy, Flask sebagai backend aplikasi, serta PostgreSQL sebagai database. Praktikum meliputi pembuatan direktori, konfigurasi Compose, pembuatan aplikasi dan Dockerfile, konfigurasi Nginx, validasi, menjalankan stack, pengujian melalui curl dan browser, pemeriksaan log, serta penghentian lingkungan.

## 2. Persiapan Direktori Praktikum

Direktori praktikum dibuat pada `~/docker-lab/bab-3` dengan folder `app` untuk source code Flask dan `html` untuk halaman statis. File utama yang digunakan adalah `compose.yaml`, `nginx.conf`, serta file pendukung aplikasi.

```bash
mkdir -p ~/docker-lab/bab-3/app
mkdir -p ~/docker-lab/bab-3/html
cd ~/docker-lab/bab-3
```

### Dokumentasi Halaman 1

![Dokumentasi laporan halaman 1](assets/bab-03-halaman-01.png)

### Dokumentasi Halaman 2

Gambar berikut menunjukkan persiapan direktori praktikum dan pembuatan konfigurasi awal Docker Compose.

![Persiapan direktori dan konfigurasi awal Compose - halaman 2](assets/bab-03-halaman-02.png)

## 3. Konfigurasi Aplikasi dan Container

### 3.1 File `compose.yaml`

Docker Compose mendefinisikan tiga service, yaitu `web`, `app`, dan `db`.

- `web` menggunakan image `nginx:alpine`, memublikasikan port host `8080` ke port container `80`, serta memasang folder halaman statis dan konfigurasi Nginx sebagai bind mount read-only.
- `app` dibangun dari Dockerfile pada folder `app`, menerima konfigurasi koneksi database melalui environment variable, dan terhubung ke network `frontend` serta `backend`.
- `db` menggunakan image `postgres:16-alpine`, menyimpan data pada named volume `pg-data`, serta memiliki healthcheck menggunakan `pg_isready`.

Network `frontend` dan `backend` memisahkan jalur komunikasi. Nginx berada pada frontend, sedangkan PostgreSQL hanya berada pada backend. Aplikasi Flask terhubung ke kedua network agar dapat menerima request dari Nginx dan mengakses database.

Pada file yang terlihat di laporan, port Nginx dipetakan ke `127.0.0.1:8080:80`, sehingga hanya dapat diakses dari host lokal. Konfigurasi database menggunakan environment variable `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, dan `DB_PASS`.

### 3.2 Aplikasi Flask dan Dependencies

File `requirements.txt` memuat Flask, psycopg dengan binary package, dan Gunicorn. Flask berperan sebagai backend, sedangkan psycopg digunakan untuk koneksi ke PostgreSQL. Gunicorn menjalankan aplikasi sebagai WSGI server.

### 3.3 Dockerfile Aplikasi

Dockerfile menggunakan base image Python Alpine, menyalin file requirements dan source aplikasi, memasang dependency, kemudian membuat user sistem `appuser` dengan UID 10001. Instruksi `USER appuser` membuat aplikasi berjalan sebagai user non-root. Aplikasi diekspos pada port container 5000 dan dijalankan menggunakan Gunicorn dengan dua worker.

### 3.4 Konfigurasi Nginx

Nginx dikonfigurasi dengan upstream `flask_backend` yang mengarah ke service `app` pada port 5000. Request pada `/` diteruskan ke Flask melalui `proxy_pass`. Header `Host`, `X-Real-IP`, `X-Forwarded-For`, dan `X-Forwarded-Proto` diteruskan agar backend dapat mengetahui informasi request asal. Lokasi `/static.html` diarahkan ke direktori konten statis Nginx.

### 3.5 Halaman Statis

Halaman HTML statis dibuat pada folder `html`. Halaman tersebut menampilkan judul praktikum Docker Compose Bab 3 dan nama penyusun. Pada konfigurasi Nginx, halaman statis ditujukan untuk diakses melalui path `/static.html`.

### Dokumentasi Halaman 3

Gambar ini ditempatkan setelah pembahasan pembuatan aplikasi Flask dan konfigurasi service/container.

![Pembuatan aplikasi dan konfigurasi service - halaman 3](assets/bab-03-halaman-03.png)

### Dokumentasi Halaman 4

Gambar ini melanjutkan dokumentasi pembuatan halaman statis serta pemeriksaan awal konfigurasi Compose.

![Halaman statis dan validasi Compose - halaman 4](assets/bab-03-halaman-04.png)

## 4. Validasi dan Menjalankan Stack

### 4.1 Validasi Konfigurasi

Sebelum menjalankan container, konfigurasi diperiksa menggunakan:

```bash
docker compose config
docker compose config --services
```

Perintah pertama memvalidasi dan menampilkan konfigurasi Compose hasil penggabungan. Perintah kedua menampilkan service yang akan dibuat. Service yang diharapkan adalah `db`, `app`, dan `web`.

Pada terminal terdapat peringatan bahwa ditemukan beberapa file Compose yang didukung dan Docker Compose memilih `compose.yaml`. Peringatan tersebut bukan berarti stack gagal, tetapi sebaiknya direktori kerja dirapikan agar hanya file Compose yang memang digunakan atau pemanggilan file ditentukan secara eksplisit.

### 4.2 Build dan Startup

Stack dijalankan menggunakan:

```bash
docker compose up -d --build
```

Perintah tersebut membangun image aplikasi Flask dan menjalankan seluruh service di background. Status container diperiksa menggunakan:

```bash
docker compose ps
```

Hasil pada laporan menunjukkan container PostgreSQL berstatus `Up (healthy)`, sedangkan container aplikasi dan Nginx berstatus berjalan.

### Dokumentasi Halaman 5

Gambar berikut menjadi bukti validasi konfigurasi, proses build, dan pemeriksaan status container.

![Validasi konfigurasi dan status container - halaman 5](assets/bab-03-halaman-05.png)

## 5. Pengujian Aplikasi

### 5.1 Pengujian Menggunakan curl

Aplikasi diuji melalui alamat lokal:

```bash
curl http://localhost:8080/
curl -i http://localhost:8080/health
curl http://localhost:8080/static.html
```

Pada bukti pengujian, endpoint utama menghasilkan respons JSON yang memuat informasi PostgreSQL, sedangkan endpoint `/health` menghasilkan HTTP `200 OK` dengan status `healthy`. Permintaan ke `/static.html` pada percobaan yang terdokumentasi menghasilkan halaman `404 Not Found`.

### 5.2 Pengujian Browser

Browser digunakan untuk membuka `http://localhost:8080`. Halaman yang ditampilkan berisi judul “Docker Compose Bab 3” dan nama penyusun. Hal ini menunjukkan request dari browser dapat mencapai halaman melalui service web.

### 5.3 Pengujian Health Endpoint dan Halaman Statis

Health endpoint diperiksa secara terpisah menggunakan curl dan menghasilkan HTTP `200 OK`. Sementara itu, pengujian halaman statis yang terlihat pada laporan masih menghasilkan `404 Not Found`, sehingga pemetaan path dan lokasi file perlu diperiksa kembali.

### Dokumentasi Halaman 6

Gambar ini memperlihatkan hasil pengujian aplikasi melalui terminal, termasuk respons endpoint yang diuji.

![Hasil pengujian aplikasi - halaman 6](assets/bab-03-halaman-06.png)

### Dokumentasi Halaman 7

Gambar ini melanjutkan pengujian halaman statis dan dokumentasi awal pemeriksaan log.

![Pengujian halaman statis dan pemeriksaan log - halaman 7](assets/bab-03-halaman-07.png)

## 6. Pemeriksaan Log

Log seluruh service diperiksa menggunakan:

```bash
docker compose logs --tail 100
```

Untuk mengikuti log secara real-time:

```bash
docker compose logs -f
```

Log service tertentu dapat diperiksa secara terpisah:

```bash
docker compose logs app
docker compose logs db
docker compose logs web
```

Pemeriksaan log membantu membedakan kondisi setiap service. Log PostgreSQL menunjukkan proses inisialisasi dan database siap menerima koneksi. Log Flask menunjukkan Gunicorn berjalan dengan worker. Log Nginx menunjukkan request yang diterima dan juga memuat pesan error konfigurasi.

Pada log Nginx terlihat pesan `unknown directive "loaction"` pada file konfigurasi. Pesan tersebut mengindikasikan kemungkinan salah ketik direktif `location` menjadi `loaction`. Kesalahan sintaks ini perlu diperbaiki sebelum mengandalkan konfigurasi Nginx. Log juga memperlihatkan request `/static.html` yang berakhir dengan status 404.

### Dokumentasi Halaman 8

Gambar berikut berisi pemeriksaan log service dan pemantauan log secara real-time.

![Pemeriksaan log service dan log real-time - halaman 8](assets/bab-03-halaman-08.png)

### Dokumentasi Halaman 9

Gambar ini melanjutkan pemeriksaan log PostgreSQL dan Nginx, termasuk pesan yang digunakan untuk analisis troubleshooting.

![Pemeriksaan log PostgreSQL dan Nginx - halaman 9](assets/bab-03-halaman-09.png)

## 7. Menghentikan Lingkungan

Praktikum menunjukkan dua perintah dengan dampak berbeda terhadap data PostgreSQL.

Menghapus container dan network, tetapi mempertahankan volume:

```bash
docker compose down
```

Menghapus container, network, sekaligus volume:

```bash
docker compose down -v
```

Perintah `docker compose down` mempertahankan named volume `pg-data`, sehingga data database dapat digunakan kembali ketika stack dijalankan lagi. Sebaliknya, `docker compose down -v` menghapus volume yang dikelola Compose dan dapat menghilangkan data PostgreSQL secara permanen apabila tidak tersedia backup.

### Dokumentasi Halaman 10

Gambar terakhir pada rangkaian bukti praktikum menunjukkan proses penghentian stack dan penghapusan volume.

![Penghentian stack dan penghapusan volume - halaman 10](assets/bab-03-halaman-10.png)

## 8. Evaluasi dan Latihan Mandiri

### 1. Mengapa user-defined bridge lebih baik daripada default bridge untuk multi-container app?

User-defined bridge menyediakan resolusi DNS otomatis berdasarkan nama service atau container, sehingga antar-container dapat berkomunikasi menggunakan nama seperti `app` atau `db` tanpa menuliskan alamat IP secara manual. Network juga dapat dipisahkan sesuai fungsi, seperti `frontend` dan `backend`, sehingga komunikasi antarservice lebih terkontrol dibandingkan menggunakan default bridge.

### 2. Apa risiko bind mount terhadap keamanan host?

Bind mount memberikan akses langsung container terhadap file atau direktori pada host. Jika mount diberikan dengan hak tulis, aplikasi yang kompromi dapat mengubah atau menghapus file host yang ter-mount. Risiko lainnya adalah file sensitif host dapat terbaca dari container jika direktori yang dipasang terlalu luas. Gunakan direktori khusus, batasi permission, dan gunakan mode read-only (`:ro`) jika container hanya perlu membaca file.

### 3. Apa perbedaan `docker compose down` dan `docker compose down -v`?

`docker compose down` menghentikan dan menghapus container serta network yang dibuat oleh Compose, tetapi named volume tetap dipertahankan. `docker compose down -v` juga menghapus named volume yang dikelola Compose. Pada praktikum ini, volume `pg-data` menyimpan data PostgreSQL, sehingga opsi `-v` dapat menghapus seluruh data database di dalam volume tersebut.

### 4. Kapan `depends_on` dengan healthcheck lebih tepat daripada `depends_on` biasa?

`depends_on` biasa mengatur urutan startup container, tetapi tidak menjamin service yang menjadi dependency sudah siap menerima koneksi. `depends_on` dengan kondisi `service_healthy` lebih tepat ketika aplikasi membutuhkan dependency yang benar-benar siap, misalnya Flask membutuhkan PostgreSQL yang sudah menerima koneksi. Healthcheck seperti `pg_isready` dapat digunakan untuk memeriksa kesiapan PostgreSQL sebelum service aplikasi dijalankan.

### 5. Bagaimana strategi backup volume untuk database produksi?

Backup perlu dilakukan secara terjadwal dan konsisten dengan mekanisme database, misalnya logical backup menggunakan `pg_dump` atau physical backup menggunakan tool PostgreSQL yang sesuai. Simpan salinan backup di lokasi terpisah dari host utama, lindungi dengan enkripsi dan kontrol akses, tetapkan kebijakan retensi, serta pantau hasil backup. Lakukan restore test berkala agar dapat dipastikan backup benar-benar dapat digunakan untuk pemulihan. Jangan mengandalkan penyalinan file volume secara langsung saat database aktif tanpa prosedur yang menjamin konsistensi.

## 9. Troubleshooting dan Analisis Hasil

| Gejala | Penyebab yang mungkin | Tindakan korektif |
|---|---|---|
| `no configuration file provided` | Perintah dijalankan dari direktori yang salah | Masuk ke direktori `~/docker-lab/bab-3` atau tentukan file Compose menggunakan `-f` |
| Muncul peringatan beberapa file Compose | Terdapat lebih dari satu file Compose yang dikenali | Rapikan file yang tidak digunakan atau tentukan file secara eksplisit |
| PostgreSQL berstatus `unhealthy` | Credential, nama database, atau healthcheck tidak sesuai | Periksa environment variable, `pg_isready`, dan `docker compose logs db` |
| Nginx menampilkan `502 Bad Gateway` | Flask belum siap, service name salah, atau backend tidak dapat dijangkau | Periksa `docker compose logs app`, upstream `app:5000`, dan network |
| Nginx gagal memuat konfigurasi | Salah ketik atau sintaks pada file konfigurasi | Periksa log Nginx dan validasi konfigurasi, termasuk direktif `location` |
| `/static.html` menghasilkan 404 | File tidak berada pada lokasi yang dipetakan atau konfigurasi `root`/path tidak sesuai | Periksa mount `./html`, keberadaan `html/static.html`, serta konfigurasi `location` |
| Port 8080 tidak dapat digunakan | Port sudah dipakai proses lain | Periksa port dengan `ss -lntp` dan gunakan port host lain |
| Perubahan password tidak berlaku | Volume lama masih menyimpan database yang telah diinisialisasi | Gunakan credential yang sesuai dengan database yang sudah ada atau reset hanya setelah backup dan konfirmasi data boleh dihapus |

### Analisis Masalah dan Diagnosis

Salah satu masalah yang terlihat pada hasil praktikum adalah error konfigurasi Nginx dengan pesan `unknown directive "loaction"`. Diagnosis dilakukan melalui pemeriksaan log service menggunakan `docker compose logs web`. Pesan tersebut menunjukkan direktif pada konfigurasi Nginx salah ketik; penulisan yang benar adalah `location`. Setelah memperbaiki file konfigurasi, konfigurasi Nginx perlu divalidasi dan container web dimuat ulang agar perubahan diterapkan.

Selain itu, pengujian `/static.html` menghasilkan `404 Not Found`. Hal ini menunjukkan endpoint halaman statis belum berhasil dilayani pada percobaan yang didokumentasikan. Pemeriksaan perlu difokuskan pada keberadaan file `html/static.html`, bind mount direktori `html`, serta kecocokan path dan direktif `root` pada konfigurasi Nginx. Kedua temuan tersebut menunjukkan bahwa status container berjalan belum otomatis membuktikan seluruh route aplikasi berfungsi.

## 10. Risiko Keamanan dan Operasional

1. **Kredensial database terekspos.** Password yang ditulis langsung pada `compose.yaml` dapat terbaca oleh siapa pun yang memperoleh akses ke repository atau file konfigurasi. Gunakan environment file yang tidak di-commit atau secret manager untuk lingkungan produksi.
2. **Bind mount membuka akses ke host.** Mount dengan hak tulis dapat memungkinkan container mengubah file pada host. Batasi direktori dan gunakan read-only jika memungkinkan.
3. **Database terekspos ke jaringan.** PostgreSQL sebaiknya tidak memublikasikan port ke jaringan publik jika hanya perlu diakses oleh service internal.
4. **Penghapusan volume menyebabkan kehilangan data.** Perintah `docker compose down -v` dapat menghapus data PostgreSQL pada named volume.
5. **Kegagalan konfigurasi Nginx.** Salah ketik atau kesalahan sintaks dapat membuat reverse proxy gagal memuat konfigurasi dan mengganggu akses aplikasi.
6. **Ketergantungan antarservice.** Container aplikasi dapat berjalan sebelum database siap jika hanya menggunakan urutan startup tanpa healthcheck.
7. **Backup tidak teruji.** File backup yang belum pernah dipulihkan belum membuktikan bahwa data dapat dikembalikan ketika terjadi insiden.

## 11. Rekomendasi untuk Production-like Environment

- Gunakan secret manager atau mekanisme pengelolaan secret dan jangan menyimpan password produksi di repository.
- Terapkan prinsip least privilege pada user database dan proses container; jalankan aplikasi sebagai non-root.
- Pisahkan network frontend dan backend, dan jangan publikasikan port PostgreSQL jika tidak diperlukan dari host.
- Gunakan bind mount read-only untuk konfigurasi dan konten statis yang tidak perlu diubah oleh container.
- Terapkan healthcheck pada service penting dan gunakan `depends_on` dengan `service_healthy` ketika kesiapan dependency diperlukan.
- Validasi konfigurasi Nginx sebelum deployment dan lakukan pengujian endpoint untuk memastikan route dinamis maupun statis berfungsi.
- Buat backup database terjadwal, simpan salinan di lokasi terpisah, dan lakukan restore test secara berkala.
- Dokumentasikan dampak perintah destruktif seperti `docker compose down -v` dan batasi penggunaannya.
- Pantau log, status health, penggunaan disk, dan ketersediaan service agar gangguan dapat diketahui lebih awal.

## 12. Refleksi Keamanan dan Operasional

Praktikum ini menunjukkan bahwa Docker Compose mempermudah pengelolaan beberapa service dalam satu stack, tetapi setiap service tetap perlu divalidasi secara terpisah. Status `Up` pada container tidak selalu berarti seluruh endpoint berjalan dengan benar. Pengujian curl, browser, health endpoint, serta pemeriksaan log diperlukan untuk menemukan masalah seperti salah konfigurasi Nginx dan route statis yang menghasilkan 404.

Dari sisi keamanan, pemisahan network, penggunaan user non-root, pembatasan bind mount, dan perlindungan credential perlu diterapkan sejak awal. Dari sisi operasional, healthcheck, backup, restore test, dan pemahaman dampak `docker compose down -v` penting untuk menjaga ketersediaan serta keamanan data.

## 13. Kesimpulan

Praktikum Bab 3 membangun stack multi-container menggunakan Nginx, Flask, dan PostgreSQL melalui Docker Compose. Konfigurasi mencakup pemisahan network frontend dan backend, named volume untuk data PostgreSQL, healthcheck database, serta reverse proxy Nginx menuju aplikasi Flask. Pengujian menunjukkan endpoint utama dan health endpoint dapat memberikan respons, sedangkan halaman statis masih menghasilkan 404 pada bukti percobaan dan log Nginx memperlihatkan kesalahan penulisan direktif `loaction`. Pemeriksaan ini menegaskan pentingnya validasi konfigurasi, pengujian setiap endpoint, pemeriksaan log, perlindungan credential, dan backup database.

## Referensi

- [Cheatsheet Bab 3 — Docker Compose](https://github.com/ferryas-pens/devsecops/blob/main/cheatsheets/bab-03-cs.md)
- [Repository DevSecOps PENS](https://github.com/ferryas-pens/devsecops)
