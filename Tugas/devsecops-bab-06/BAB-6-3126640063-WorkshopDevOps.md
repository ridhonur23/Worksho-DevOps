# TUGAS PRAKTIKUM WORKSHOP DEVOPS - BAB 6
**Centralized Logging dengan Docker, Fluent Bit, dan PostgreSQL**

* **Dosen Pengampu:** Dr. Ferry Astika Saputra, ST, M.Sc
* **Disusun Oleh:** Moch Ridho Nur Mahendra Putra (3126640063)
* **Kelas/Prodi:** D4 - LJ Teknik Informatika / D4 Teknik Informatika
* **Institusi:** Politeknik Elektronika Negeri Surabaya (PENS)
* **Tahun:** 2026

---

## 1. Menyiapkan Direktori Bab 6

Langkah awal adalah membuat direktori kerja untuk penampung konfigurasi Docker dan skrip pengujian menggunakan perintah `mkdir`.

```bash
mkdir -p ~/docker-lab/bab-6/{init,fluent-bit,queries,scripts}
cd ~/docker-lab/bab-6
ls
```

![Kotak Perintah A - Menyiapkan direktori Bab 6](images/perintah_a.png)

---

## 2. Konfigurasi Berkas Pendukung

### A. File `.env`
Berisi variabel lingkungan untuk konfigurasi database PostgreSQL dan kredensial Fluent Bit.

![Kotak Script 1 - File .env](images/script_env.png)

### B. File `.gitignore`
Mengatur file sensitif dan log lokal agar tidak ikut ter-commit ke Git.

![Kotak Script 2 - File .gitignore](images/script_gitignore.png)

### C. File `compose.yaml`
Digunakan untuk menjalankan beberapa container yang saling terhubung dalam sistem centralized logging (service: `postgres-db`, `fluent-bit`, `generator-auth`, `generator-api`, dan `generator-worker`).

![Kotak Script 3 - File compose.yaml](images/script_compose.png)

File compose.yaml digunakan untuk menjalankan beberapa container 
yang saling terhubung dalam sistem centralized logging. Di dalamnya 
terdapat lima service, yaitu postgres-db, fluent-bit, generator-auth, 
generator-api, dan generator-worker. PostgreSQL digunakan untuk 
menyimpan log yang masuk, sedangkan Fluent Bit bertugas menerima 
dan mengirimkan log ke database. Sementara itu, ketiga container 
generator digunakan untuk membuat log simulasi dari aktivitas 
autentikasi, API, dan worker dengan tingkat severity yang berbeda, yaitu 
INFO, WARN, dan ERROR. 
Selain itu, terdapat volume pg-data untuk menyimpan data PostgreSQL 
dan flb-storage untuk menyimpan buffer Fluent Bit. Kedua service 
tersebut juga dihubungkan melalui jaringan Docker logging-net agar bisa 
saling berkomunikasi. Konfigurasi healthcheck digunakan untuk 
memastikan PostgreSQL sudah siap sebelum Fluent Bit dijalankan.

---

## 3. Inisialisasi Database & Fluent Bit

### A. File `init/01-init-logging.sh`
Skrip inisialisasi database PostgreSQL yang dijalankan otomatis saat container pertama kali dibuat untuk membuat user khusus, schema `logs`, dan tabel `logs.fluentbit`.

![Kotak Script 4 - File init/01-init-logging.sh](images/script_init.png)

File ini merupakan script inisialisasi database PostgreSQL yang 
dijalankan saat pertama kali container database dibuat. Script diawali 
dengan pengecekan beberapa environment variable, seperti username 
database, nama database, serta username dan password untuk Fluent 
Bit. Setelah itu, script membuat user khusus Fluent Bit jika belum 
tersedia. Selanjutnya, dibuat schema logs dan tabel logs.fluentbit yang 
digunakan untuk menyimpan log dalam bentuk JSONB. Tabel tersebut 
memiliki kolom tag, time, dan data yang berisi informasi log yang 
diterima. 
Selain membuat tabel, script ini juga menambahkan index pada kolom 
time, tag, dan data agar proses pencarian log lebih mudah dan cepat. 
Kemudian, dibuat view logs.recent_logs untuk menampilkan 100 log 
terbaru beserta informasi nama container, sumber log, dan ringkasan 
pesan log. Pada bagian akhir, script mengatur hak akses user Fluent Bit 
agar dapat menggunakan schema logs, menambahkan data ke tabel, 
serta membaca data log. Dengan konfigurasi ini, Fluent Bit dapat 
menyimpan log ke PostgreSQL tanpa harus menggunakan akun utama 
database.

### B. File `fluent-bit/fluent-bit.conf`
Mengatur layanan Fluent Bit, input (forward port 24224), serta output (pgsql dan stdout).

![Kotak Script 5 - File fluent-bit/fluent-bit.conf](images/script_fluent_bit.png)

Pada file fluent-bit.conf, terdapat beberapa bagian konfigurasi yang 
mengatur cara kerja Fluent Bit. Bagian [SERVICE] digunakan untuk 
mengatur layanan Fluent Bit, seperti interval pengiriman log, lokasi 
penyimpanan buffer, dan port monitoring 2020. Bagian [INPUT] 
menggunakan plugin forward dengan port 24224 untuk menerima log 
dari container lain. Selanjutnya, bagian [OUTPUT] pertama 
menggunakan plugin pgsql untuk mengirimkan log ke database 
PostgreSQL dengan host postgres-db, port 5432, serta username dan 
password yang diambil dari environment variable. Data log disimpan ke 
tabel fluentbit. Bagian [OUTPUT] kedua menggunakan plugin stdout 
untuk menampilkan log ke terminal. Dengan konfigurasi ini, Fluent Bit 
dapat menerima log dari container, menyimpannya ke PostgreSQL, 
sekaligus menampilkan log sebagai output untuk memudahkan 
pemeriksaan.

---

## 4. Skrip Analisis & Pengujian

### A. File `queries/analysis.sql`
Berisi kumpulan query SQL untuk memeriksa jumlah event, distribusi tag, metadata terstruktur, pencarian severity, dan ringkasan per menit.

![Kotak Script 6 - File queries/analysis.sql](images/script_analysis.png)

File analysis.sql berisi beberapa query SQL yang digunakan untuk 
memeriksa dan menganalisis log yang tersimpan di database 
PostgreSQL. Pada bagian awal terdapat perintah \pset pager off untuk 
menampilkan hasil query langsung di terminal dan \timing on untuk 
melihat waktu yang dibutuhkan dalam menjalankan query. Query 
pertama digunakan untuk menghitung jumlah seluruh event serta 
mengetahui waktu log pertama dan terakhir yang tersimpan. Query 
kedua digunakan untuk melihat jumlah log berdasarkan tag Docker 
sehingga dapat diketahui container mana yang paling banyak 
menghasilkan log. Query ketiga digunakan untuk menampilkan 15 log 
terbaru beserta waktu, nama container, sumber log, dan ringkasan 
pesan yang diterima. 
Selanjutnya, query keempat digunakan untuk mencari log yang memiliki 
severity ERROR agar pesan kesalahan lebih mudah ditemukan. Query 
kelima digunakan untuk menghitung jumlah log yang masuk setiap menit 
sehingga aktivitas penerimaan log dapat dipantau. Pada bagian terakhir 
terdapat contoh query retensi untuk menghapus log yang usianya lebih 
dari tujuh hari, tetapi perintah tersebut masih diberi tanda komentar 
sehingga tidak dijalankan

### B. File `scripts/generate-logs.sh`
Skrip Bash untuk menjalankan infrastruktur database dan Fluent Bit, memeriksa kesiapan endpoint, lalu menjalankan container generator.

![Kotak Script 7 - File scripts/generate-logs.sh](images/script_generate_logs.png)

File ini merupakan script Bash yang digunakan untuk menjalankan 
service PostgreSQL dan Fluent Bit terlebih dahulu, kemudian memeriksa 
kesiapan Fluent Bit melalui health endpoint. Setelah Fluent Bit siap, 
script akan menjalankan tiga container generator, yaitu generator-auth, 
generator-api, dan generator-worker untuk menghasilkan log simulasi. 
Script juga menampilkan pesan status agar proses menjalankan layanan 
dan pengumpulan log lebih mudah dipantau.

### C. File `scripts/test-buffering.sh`
Skrip pengujian fitur buffering ketika PostgreSQL dihentikan sementara, lalu dipulihkan kembali untuk memastikan tidak ada log yang hilang.

![Kotak Script 8 - File scripts/test-buffering.sh](images/script_test_buffering.png)

File ini merupakan script Bash untuk menguji fitur buffering Fluent Bit 
ketika PostgreSQL dihentikan sementara. Script menghitung jumlah log 
sebelum pengujian, menghentikan PostgreSQL, lalu menjalankan tiga 
container generator untuk menghasilkan log baru. Setelah 25 detik, 
PostgreSQL dijalankan kembali dan script memeriksa apakah Fluent Bit 
berhasil mengirimkan log yang sebelumnya tertahan. Jika jumlah log 
bertambah, pengujian dinyatakan berhasil (PASS). Tujuannya adalah 
memastikan log tidak langsung hilang ketika database sementara tidak 
tersedia dan dapat dikirim kembali setelah PostgreSQL aktif.

---

## 5. Validasi, Eksekusi Pipeline, dan Monitoring

* **Pemberian Izin Eksekusi & Validasi:** Menggunakan `chmod +x` dan perintah `docker compose config --quiet`.

![Kotak Perintah B - Validasi berkas konfigurasi](images/perintah_b.png)

Munculnya peringatan variable is not set terjadi karena file .env belum 
tersedia atau variabel yang dibutuhkan belum diisi. File .env.example 
disalin menjadi .env dan diedit menggunakan Nano untuk mengisi 
konfigurasi database. Perintah docker compose config --quiet kemudian 
dijalankan kembali untuk memastikan konfigurasi sudah benar dan tidak 
peringatan error lagi.

## Validasi konfigurasi Fluent Bit tanpa menjalankan seluruh stack:

![Validasi konfigurasi Fluent Bit dry-run](images/perintah_b_dryrun.png)

* **Menjalankan Pipeline:** Menjalankan skrip `generate-logs.sh`.

![Kotak Perintah C - Menjalankan pipeline dan generator](images/perintah_c.png)

Pada tahap ini, script generate-logs.sh berhasil menjalankan 
PostgreSQL dan Fluent Bit, serta tiga container generator untuk 
menghasilkan log simulasi. Setelah sekitar 20–25 detik, ketiga generator 
berstatus Exited (0) yang berarti proses selesai secara normal. 
Sementara itu, PostgreSQL dan Fluent Bit tetap berstatus Up untuk 
menerima dan menyimpan log yang dihasilkan. 

* **Monitoring Fluent Bit:** Memeriksa kesehatan via endpoint HTTP port 2020.

![Kotak Perintah D - Monitoring Fluent Bit](images/perintah_d.png)

* **Verifikasi Record PostgreSQL:** Eksekusi query analisis log menggunakan `psql`.

![Verifikasi 1 - Cek rentang waktu dan total event](images/perintah_e_1.png)

![Verifikasi 2 - Distribusi tag docker](images/perintah_e_2.png)

![Verifikasi 3 - Metadata terstruktur](images/perintah_e_3.png)

![Verifikasi 4 - Ringkasan per menit](images/perintah_e_4.png)

* **Uji Coba Buffering & Pemulihan:** Menguji ketahanan sistem log saat database dimatikan sementara.

![Buffering 1 - Hasil eksekusi test-buffering.sh](images/perintah_f_1.png)

![Buffering 2 - Log aktivitas retry Fluent Bit](images/perintah_f_2.png)

Hasil uji coba log menunjukkan bahwa Fluent Bit berhasil menerima log 
dari ketiga container dan mengirimkannya ke PostgreSQL. Ketika 
database dihentikan sementara, log mengalami kegagalan pengiriman 
dan masuk ke proses retry. Setelah PostgreSQL kembali aktif, log 
berhasil dikirim kembali. Hal ini menunjukkan bahwa fitur buffering dan 
retry Fluent Bit berjalan dengan baik sehingga log tetap dapat 
dikumpulkan meskipun database sempat tidak tersedia.

![Buffering 3 - Daftar Docker Volume](images/perintah_f_3.png)

Verifikasi tipe data dapat dilakukan dengan: 
![Buffering 4 - Verifikasi tipe data JSONB](images/perintah_f_4.png)

Hasil pengujian menunjukkan bahwa seluruh 120 record log berhasil 
tersimpan menggunakan tipe data JSONB pada PostgreSQL. Hal ini 
membuktikan bahwa penyimpanan log telah berjalan sesuai dengan 
konfigurasi yang ditentukan. 

---

## 6. Latihan Mandiri

1. **Penambahan `request_id`:** Memodifikasi generator untuk melacak transaksi lintas service.

![Latihan 1 - Tracking request_id](images/latihan_mandiri_1.png)

2. **Parsing JSON & Parser Config:** Mengonfigurasi `parsers.conf` dan filter parser pada Fluent Bit.

![Parser 1 - File parsers.conf](images/latihan_mandiri_2.png)

![Parser 2 - Filter parsers di fluent-bit.conf](images/latihan_mandiri_3.png)

![Parser 3 - Volume mapping parsers](images/latihan_mandiri_4.png)

![Parser 4 - Hasil query parse terstruktur](images/latihan_mandiri_5.png)

3. **Redaction Filter (Lua):** Menyisipkan nilai canary untuk memastikan data sensitif / token tersaring sebelum masuk ke database.

![Lua 1 - File redact.lua](images/latihan_mandiri_6.png)

![Lua 2 - Mapping volume redact.lua](images/latihan_mandiri_7.png)

![Lua 3 - Konfigurasi filter Lua](images/latihan_mandiri_8.png)

![Lua 4 - Pembuktian token canary ter-redact](images/latihan_mandiri_9.png)

4. **Analisis Metrik & Perbandingan Event:** Membandingkan jumlah event yang dihasilkan generator, diterima input Fluent Bit, dan tersimpan di PostgreSQL.

![Metrik - Perbandingan metrik Prometheus & PostgreSQL](images/latihan_mandiri_10.png)

---

## 7. Kebijakan Retensi Data & Penjadwalan Otomatis (Cron)

* **Query Hapus Log Lama (> 7 Hari):** Menggunakan teknik `ctid` agar tidak mengunci tabel secara berlebihan.

![Retention Query - Query retensi dengan ctid](images/retention_query.png)

* **Skrip Retensi (`scripts/retention.sh`):**

![Retention Script - Skrip retensi otomatis](images/retention_script.png)

* **Pengujian & Verifikasi Retensi:**

![Test - Uji coba skrip retensi](images/retention_test.png)

![Check - Memastikan tidak ada log > 7 hari](images/retention_check.png)

![Index - Penambahan index waktu](images/retention_index.png)

* **Menjadwalkan Crontab:** Mengatur cronjob untuk menjalankan skrip retensi secara otomatis setiap pukul 02.00 pagi.

![Crontab 1 - Pemilihan editor crontab](images/crontab_select.png)

![Crontab 2 - Konfigurasi jadwal crontab -l](images/crontab_list.png)

---

## 8. Kesimpulan & Analisis PostgreSQL untuk Logging

Berdasarkan praktikum Workshop DevOps Bab 6, dapat disimpulkan bahwa penerapan Centralized Logging menggunakan Fluent Bit dan PostgreSQL berhasil dilakukan untuk mengumpulkan, menyimpan, dan menganalisis log dari beberapa container secara terpusat. Melalui konfigurasi Docker Compose, PostgreSQL berfungsi sebagai media penyimpanan log, sedangkan Fluent Bit bertugas menerima dan meneruskan log dari container generator-auth, generator-api, dan generator-worker ke database.

Hasil pengujian menunjukkan bahwa pipeline logging berhasil berjalan dengan baik. Fluent Bit mampu menerima log dengan berbagai tingkat severity, yaitu INFO, WARN, dan ERROR, kemudian menyimpannya ke PostgreSQL menggunakan format JSONB. Pengujian buffering juga membuktikan bahwa log tetap dapat diproses ketika database dihentikan sementara. Setelah PostgreSQL kembali aktif, log yang sebelumnya tertahan berhasil dikirim melalui mekanisme retry dan buffering. Selain itu, penggunaan request_id membantu proses penelusuran aktivitas antarservice, sedangkan filter redaction digunakan untuk mencegah informasi sensitif tersimpan di dalam database log.

Praktikum ini juga memberikan pemahaman mengenai pengelolaan log melalui query SQL, pengaturan retensi data selama tujuh hari, serta pentingnya penggunaan index untuk membantu mempercepat pencarian log. Hasil pengujian menunjukkan bahwa PostgreSQL cukup efektif digunakan sebagai media penyimpanan log pada lingkungan laboratorium karena mendukung penyimpanan data terstruktur maupun JSONB. Namun, untuk kebutuhan telemetry dengan volume data yang sangat besar, diperlukan sistem penyimpanan khusus yang lebih sesuai dengan beban pengolahan data.

Secara keseluruhan, praktikum ini memberikan pemahaman mengenai pentingnya Centralized Logging dalam penerapan DevOps, khususnya untuk meningkatkan visibilitas aktivitas aplikasi, mempermudah proses investigasi kesalahan, serta menjaga agar data log tetap tersedia ketika terjadi gangguan pada layanan penyimpanan. Dengan penerapan mekanisme buffering, retry, redaction, dan retensi, sistem logging menjadi lebih terstruktur, aman, dan dapat diandalkan
