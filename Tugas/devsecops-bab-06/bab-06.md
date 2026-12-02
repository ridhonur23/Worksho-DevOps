# Laporan Praktikum Workshop DevOps — Bab 6
## Centralized Logging dengan Fluent Bit dan PostgreSQL

**Dosen Pengampu:** Dr. Ferry Astika Saputra, ST, M.Sc  
**Disusun oleh:** Moch Ridho Nur Mahendra Putra (3126640063)  
**Program:** D4 - LJ Teknik Informatika  
**Institusi:** Politeknik Elektronika Negeri Surabaya  
**Tahun:** 2026

![Logo dan sampul PENS](assets/bab-06-01.png)

---

## 1. Tujuan Praktikum

Praktikum Bab 6 membangun sistem centralized logging menggunakan Docker Compose, Fluent Bit, dan PostgreSQL. Log dari beberapa service generator dikumpulkan melalui Docker logging driver, diterima oleh Fluent Bit, kemudian disimpan ke PostgreSQL dalam format JSONB. Praktikum juga menguji monitoring, buffering ketika database tidak tersedia, analisis log menggunakan SQL, redaction data sensitif, serta kebijakan retensi.

## 2. Arsitektur dan Komponen

Stack terdiri dari lima service utama:

- `postgres-db`: menyimpan log pada PostgreSQL.
- `fluent-bit`: menerima, memproses, melakukan buffering, dan meneruskan log ke PostgreSQL.
- `generator-auth`: menghasilkan log simulasi aktivitas autentikasi.
- `generator-api`: menghasilkan log simulasi aktivitas API.
- `generator-worker`: menghasilkan log simulasi aktivitas worker.

PostgreSQL menggunakan volume `pg-data`, sedangkan Fluent Bit menggunakan volume `flb-storage` untuk menyimpan buffer. Service terhubung melalui jaringan Docker `logging-net`. Healthcheck PostgreSQL digunakan agar Fluent Bit menunggu database siap sebelum mengirimkan log.

## 3. Persiapan Direktori dan Konfigurasi

### 3.1 Direktori Kerja dan Environment

Direktori kerja Bab 6 disiapkan untuk menyimpan konfigurasi Compose, file konfigurasi Fluent Bit, script inisialisasi, query analisis, dan script pengujian. File `.env` memuat konfigurasi database serta akun khusus Fluent Bit. File `.gitignore` digunakan untuk mengecualikan `.env`, file log, dan direktori laporan agar credential tidak ikut terunggah ke repository.

![Persiapan direktori Bab 6](assets/bab-06-02.png)

![Konfigurasi environment](assets/bab-06-03.png)

![Konfigurasi gitignore](assets/bab-06-04.png)

### 3.2 Docker Compose

File `compose.yaml` mendefinisikan PostgreSQL, Fluent Bit, dan tiga generator. PostgreSQL menyimpan data secara persisten, Fluent Bit menerima log melalui Forward input pada port 24224, dan endpoint monitoring Fluent Bit tersedia pada port 2020. Port yang dipublikasikan dibatasi ke `127.0.0.1` untuk akses lokal laboratorium.

![Konfigurasi Docker Compose](assets/bab-06-05.png)

### 3.3 Inisialisasi Database

Script `init/01-init-logging.sh` membuat user khusus Fluent Bit, schema `logs`, tabel `logs.fluentbit`, index pada kolom waktu, tag, dan data JSONB, serta view `logs.recent_logs`. Hak akses user Fluent Bit dibatasi sesuai kebutuhan untuk memasukkan dan membaca data log tanpa menggunakan akun utama PostgreSQL.

![Script inisialisasi database](assets/bab-06-06.png)

### 3.4 Konfigurasi Fluent Bit

File `fluent-bit/fluent-bit.conf` mengatur service, buffer storage, Forward input, dan output. Output PostgreSQL menggunakan host `postgres-db`, port `5432`, database yang dikonfigurasi melalui environment variable, dan tabel `fluentbit`. Output `stdout` juga digunakan untuk membantu pemeriksaan log pada terminal.

![Konfigurasi Fluent Bit](assets/bab-06-07.png)

### 3.5 Query Analisis

File `queries/analysis.sql` berisi query untuk menghitung jumlah event, melihat rentang waktu log, distribusi log berdasarkan tag/container, menampilkan log terbaru, mencari severity `ERROR`, serta menghitung jumlah log per menit. Terdapat contoh query retensi untuk menghapus log yang berusia lebih dari tujuh hari, tetapi query tersebut diberi komentar pada file analisis dan tidak dijalankan sebagai bagian dari query pemeriksaan biasa.

![Query analisis SQL](assets/bab-06-08.png)

### 3.6 Script Generate Logs

Script `scripts/generate-logs.sh` menjalankan PostgreSQL dan Fluent Bit terlebih dahulu, memeriksa endpoint kesehatan Fluent Bit, kemudian menjalankan tiga container generator. Generator menghasilkan log simulasi dengan severity yang berbeda, sehingga pipeline dapat diuji menggunakan beragam event.

![Script generate logs](assets/bab-06-09.png)

### 3.7 Script Uji Buffering

Script `scripts/test-buffering.sh` menghitung jumlah log awal, menghentikan PostgreSQL sementara, menjalankan generator untuk menghasilkan log tambahan, lalu mengaktifkan kembali PostgreSQL. Setelah database siap, script memeriksa apakah log yang tertahan berhasil dikirimkan oleh Fluent Bit.

![Script test buffering](assets/bab-06-10.png)

## 4. Eksekusi dan Pengujian

### 4.1 Permission dan Validasi Konfigurasi

Permission eksekusi diberikan pada script inisialisasi dan script pengujian. Pada validasi awal, `docker compose config --quiet` menampilkan peringatan bahwa beberapa environment variable belum diisi karena file `.env` belum tersedia. Masalah didiagnosis dengan memeriksa konfigurasi environment, kemudian `.env.example` disalin menjadi `.env` dan nilainya diisi. Validasi dijalankan kembali hingga tidak menampilkan peringatan tersebut.

![Validasi permission dan environment](assets/bab-06-11.png)

Konfigurasi Fluent Bit juga diuji secara terpisah menggunakan container sementara agar kesalahan konfigurasi dapat diketahui sebelum seluruh pipeline dijalankan.

![Validasi konfigurasi Fluent Bit](assets/bab-06-12.png)

### 4.2 Menjalankan Pipeline dan Menghasilkan Log

Script `generate-logs.sh` berhasil menjalankan PostgreSQL, Fluent Bit, serta tiga container generator. Generator selesai dengan status `Exited (0)`, sedangkan PostgreSQL dan Fluent Bit tetap berjalan untuk menerima serta menyimpan log.

![Menjalankan pipeline dan generator](assets/bab-06-13.png)

### 4.3 Monitoring Fluent Bit

Endpoint monitoring Fluent Bit diperiksa melalui port lokal 2020. Pemeriksaan metrics digunakan untuk melihat aktivitas input, jumlah record yang diterima, dan kondisi output pipeline.

![Monitoring Fluent Bit](assets/bab-06-14.png)

### 4.4 Memverifikasi Record PostgreSQL

Data yang masuk diperiksa melalui query SQL pada tabel `logs.fluentbit` dan view `logs.recent_logs`. Query digunakan untuk melihat total event, tag/container pengirim, waktu penerimaan, serta ringkasan pesan log.

![Verifikasi record PostgreSQL](assets/bab-06-15.png)

![Pemeriksaan log dan jumlah per menit](assets/bab-06-16.png)

![Pemeriksaan view recent logs](assets/bab-06-17.png)

### 4.5 Menguji Buffering dan Pemulihan

Pengujian dilakukan dengan menghentikan PostgreSQL sementara ketika generator tetap menghasilkan log. Fluent Bit menahan pengiriman dan melakukan retry. Setelah PostgreSQL dijalankan kembali, log yang tertahan berhasil dikirimkan. Hasil ini menunjukkan mekanisme buffering dan retry bekerja selama gangguan database pada skenario pengujian.

![Hasil uji buffering](assets/bab-06-18.png)

Log Fluent Bit juga diperiksa untuk melihat proses retry dan pengiriman kembali setelah database pulih.

![Log proses buffering dan pemulihan](assets/bab-06-19.png)

### 4.6 Memeriksa Persistensi Buffer dan Tipe Data

Volume Docker diperiksa untuk memastikan volume `flb-storage` dan `pg-data` tersedia. Pemeriksaan tipe data menunjukkan record log tersimpan menggunakan tipe `JSONB` pada PostgreSQL. Hasil yang ditampilkan pada laporan menunjukkan 120 record pada pemeriksaan tersebut.

![Pemeriksaan volume Docker](assets/bab-06-20.png)

![Verifikasi tipe data JSONB](assets/bab-06-21.png)

## 5. Latihan Mandiri dan Pengujian Lanjutan

### 5.1 Menelusuri Transaksi dengan `request_id`

Field `request_id` ditambahkan pada log generator agar event dari beberapa service dapat ditelusuri sebagai satu rangkaian transaksi. Query SQL kemudian digunakan untuk mengambil event berdasarkan satu `request_id` dan mengurutkannya berdasarkan waktu.

![Penambahan request_id dan query penelusuran](assets/bab-06-22.png)

### 5.2 Parsing JSON Terstruktur

Parser JSON disiapkan agar isi `data.log` dapat diproses menjadi field terstruktur. Konfigurasi parser dan filter Fluent Bit digunakan untuk membaca field JSON sehingga analisis tidak hanya bergantung pada pencarian teks mentah.

![Konfigurasi parser JSON](assets/bab-06-23.png)

![Konfigurasi filter parser](assets/bab-06-24.png)

![Hasil pengujian parsing](assets/bab-06-25.png)

### 5.3 Redaction Data Sensitif

Nilai canary sintetis `TOKEN_TEST_123456` digunakan untuk menguji mekanisme redaction. Filter Lua mengubah nilai token pada field log menjadi `[REDACTED]` sebelum data diteruskan ke PostgreSQL. Query verifikasi digunakan untuk memastikan token asli tidak ditemukan pada record yang tersimpan.

![Script redaction Lua](assets/bab-06-26.png)

![Konfigurasi filter redaction](assets/bab-06-27.png)

![Verifikasi token tidak tersimpan](assets/bab-06-28.png)

### 5.4 Perbandingan Jumlah Event

Berdasarkan hasil pengujian pada laporan, tiga generator dikonfigurasi menghasilkan masing-masing 20 event, sehingga target total adalah 60 event. Metrics Fluent Bit menunjukkan 57 event diterima oleh input `forward.0`, terdapat selisih 3 event dari target. Jumlah record PostgreSQL bertambah dari 261 menjadi 322, yaitu bertambah 61 record. Dengan demikian, terdapat selisih 4 record lebih banyak pada PostgreSQL dibanding jumlah event yang ditunjukkan metrics input Fluent Bit. Metrics yang dicatat juga menunjukkan tidak ada record yang dibuang, output error, maupun retry pada saat pemeriksaan tersebut. Selisih ini perlu dianalisis dengan memperhatikan waktu pengambilan metrics, baseline database, kemungkinan event dari proses lain, dan konsistensi rentang pengukuran; bukti pada laporan belum menetapkan penyebab tunggal selisih tersebut.

![Perbandingan metrics dan jumlah record](assets/bab-06-29.png)

### 5.5 Kebijakan Retensi Tujuh Hari

Query retensi menggunakan pendekatan batch dengan memilih sejumlah `ctid` berdasarkan waktu, kemudian menghapus record terpilih. Penghapusan bertahap membantu menghindari satu operasi DELETE besar yang berpotensi menahan lock dan membebani database.

Script `scripts/retention.sh` menjalankan query secara berulang hingga tidak ada lagi record yang memenuhi kriteria lebih dari tujuh hari. Index pada kolom `time` dibuat untuk membantu pencarian record berdasarkan rentang waktu, dan jadwal otomatis dikonfigurasi menggunakan `cron`.

![Query penghapusan log lama](assets/bab-06-30.png)

![Script retensi](assets/bab-06-31.png)

![Hasil pengujian retensi](assets/bab-06-32.png)

![Verifikasi log lebih lama dari tujuh hari](assets/bab-06-33.png)

![Pembuatan index waktu](assets/bab-06-34.png)

![Penjadwalan retensi otomatis](assets/bab-06-35.png)

![Pemeriksaan jadwal cron](assets/bab-06-36.png)

## 6. Evaluasi dan Latihan Mandiri

### 1. Apa risiko kehilangan log ketika Fluent Bit tidak tersedia?

Ketika Fluent Bit tidak tersedia, log yang dihasilkan service dapat gagal diteruskan ke penyimpanan terpusat. Risiko kehilangan bergantung pada mekanisme logging sumber, konfigurasi retry, dan buffer yang digunakan. Jika buffer tidak persisten atau kapasitasnya penuh, sebagian log dapat hilang sebelum berhasil dikirim ke PostgreSQL. Karena itu, perlu memantau status Fluent Bit, kapasitas buffer, dan jumlah retry/drop.

### 2. Mengapa structured logging lebih mudah dianalisis dibanding plain text logging?

Structured logging menyimpan informasi dalam field yang konsisten, misalnya `timestamp`, `service`, `severity`, `request_id`, dan `message`. Data dapat difilter, dikelompokkan, dan dicari menggunakan query tanpa harus mengurai format kalimat yang berbeda-beda. Pada praktikum ini, JSON/JSONB memungkinkan pencarian berdasarkan field log.

### 3. Kapan PostgreSQL tidak lagi cocok sebagai log storage utama?

PostgreSQL dapat menjadi kurang sesuai ketika volume telemetry sangat besar, laju ingest tinggi dan terus-menerus, kebutuhan retensi panjang, serta query analitik harus berjalan pada skala besar secara bersamaan. Pada kondisi tersebut, beban penulisan, indexing, penyimpanan, dan query dapat meningkat sehingga perlu mempertimbangkan sistem log/observability yang dirancang untuk ingest dan analisis telemetry berskala besar.

### 4. Apa perbedaan log untuk observability dan log untuk forensik?

Log observability berfokus membantu operator memahami kondisi sistem, mendeteksi gangguan, dan mendiagnosis performa layanan secara cepat. Log forensik digunakan untuk merekonstruksi kejadian dan mendukung investigasi setelah insiden. Log forensik membutuhkan integritas, kontrol akses, sinkronisasi waktu, retensi, dan jejak audit yang lebih ketat agar bukti tidak mudah diubah atau dihapus.

### 5. Buat query SQL untuk menampilkan jumlah log per menit dalam 10 menit terakhir.

```sql
SELECT
    date_trunc('minute', "time") AS minute,
    COUNT(*) AS total_log
FROM logs.fluentbit
WHERE "time" >= NOW() - INTERVAL '10 minutes'
GROUP BY minute
ORDER BY minute;
```

### 6. Jelaskan mengapa PostgreSQL sesuai untuk laboratorium ini, tetapi belum tentu tepat untuk telemetry berukuran sangat besar.

PostgreSQL sesuai untuk laboratorium karena mendukung penyimpanan data log, query SQL, index, dan tipe JSONB sehingga log Fluent Bit dapat disimpan dan dianalisis dengan mudah. PostgreSQL juga relatif mudah dioperasikan untuk kebutuhan pembelajaran. Namun, ketika telemetry masuk dalam volume dan kecepatan sangat tinggi, beban ingest, indexing, penyimpanan, dan query dapat meningkat sehingga performa menurun. Sistem penyimpanan khusus observability atau log analytics dapat lebih sesuai untuk skala tersebut.

## 7. Troubleshooting dan Analisis Hasil

| Gejala | Penyebab yang mungkin | Tindakan korektif |
|---|---|---|
| Peringatan environment variable tidak diset | File `.env` belum dibuat atau variabel belum diisi | Salin `.env.example` menjadi `.env`, isi variabel yang diperlukan, lalu jalankan ulang `docker compose config --quiet` |
| Fluent Bit gagal terhubung ke PostgreSQL | PostgreSQL belum sehat, hostname/credential salah, atau jaringan tidak sesuai | Periksa `docker compose ps`, healthcheck, log Fluent Bit, hostname `postgres-db`, dan environment variable |
| Log tidak muncul di PostgreSQL | Generator belum berjalan, input Forward tidak menerima event, atau output PostgreSQL gagal | Periksa status generator, metrics Fluent Bit pada port 2020, log Fluent Bit, dan query tabel |
| Log tertahan saat PostgreSQL berhenti | Output tidak dapat mengirimkan data saat database tidak tersedia | Periksa retry dan buffer Fluent Bit; aktifkan kembali PostgreSQL dan verifikasi jumlah record setelah pemulihan |
| Token sensitif masih muncul di database | Filter redaction tidak cocok dengan field atau tidak diterapkan sebelum output | Periksa urutan filter, nama field, konfigurasi Lua, lalu lakukan query negatif untuk token canary |
| Retensi tidak menghapus log lama | Script tidak berjalan, query salah, atau jadwal cron tidak aktif | Jalankan script manual, periksa output, index waktu, dan `crontab -l` |

### Analisis Masalah dan Diagnosis

Salah satu masalah yang muncul pada tahap validasi adalah peringatan bahwa environment variable seperti `POSTGRES_DB`, `POSTGRES_USER`, dan credential Fluent Bit belum diset. Diagnosis dilakukan dengan melihat keluaran `docker compose config --quiet` dan menemukan bahwa file `.env` belum tersedia atau belum berisi nilai yang dibutuhkan. Solusinya adalah menyalin `.env.example` menjadi `.env`, mengisi konfigurasi yang sesuai, lalu mengulangi validasi hingga peringatan hilang.

Pada pengujian buffering, PostgreSQL sengaja dihentikan sementara. Kondisi tersebut menyebabkan pengiriman log tertunda dan Fluent Bit melakukan retry. Setelah database aktif kembali, log yang tertahan berhasil dikirim. Hal ini dibuktikan melalui log Fluent Bit dan pertambahan record pada PostgreSQL.

## 8. Risiko Keamanan dan Operasional

1. **Kebocoran credential:** file `.env` berisi password database. Jika masuk repository publik, pihak yang tidak berwenang dapat mengakses database.
2. **Log mengandung data sensitif:** token, password, atau informasi pribadi dapat ikut tersimpan apabila redaction tidak diterapkan sebelum output ke database.
3. **Kehilangan log:** Fluent Bit dapat mengalami gangguan, buffer dapat penuh, atau penyimpanan buffer tidak persisten sehingga event berisiko hilang.
4. **Akses database berlebihan:** penggunaan akun database utama oleh Fluent Bit memperbesar dampak jika credential bocor. Praktikum telah menggunakan user khusus Fluent Bit dengan hak akses terbatas.
5. **Pertumbuhan storage:** volume log yang terus bertambah dapat memenuhi disk apabila retensi dan monitoring kapasitas tidak dijalankan.
6. **Integritas bukti:** log untuk investigasi perlu perlindungan dari perubahan atau penghapusan tanpa otorisasi, termasuk pembatasan akses dan audit.
7. **Ketidaksesuaian jumlah event:** perbedaan antara event target, metrics input, dan record database dapat menyulitkan audit jika rentang waktu serta baseline pengukuran tidak dicatat secara konsisten.

## 9. Rekomendasi untuk Production-like Environment

- Simpan credential menggunakan secret manager atau mekanisme secret yang aman; jangan mengunggah `.env` ke repository.
- Terapkan least privilege untuk akun Fluent Bit dan pisahkan akun ingest dari akun administrator database.
- Aktifkan buffer filesystem persisten, tentukan batas kapasitas, dan monitor retry, dropped records, serta output errors.
- Terapkan parsing dan redaction sebelum log dikirim ke penyimpanan agar data sensitif tidak tersimpan dalam bentuk asli.
- Terapkan TLS dan kontrol akses pada jalur pengiriman log serta koneksi database.
- Gunakan retensi terjadwal, index yang sesuai, partitioning berdasarkan waktu bila volume meningkat, dan pantau kapasitas disk.
- Catat timestamp, `request_id`, nama service, versi konfigurasi, serta identitas deployment agar event dapat ditelusuri lintas service.
- Untuk kebutuhan forensik, batasi hak penghapusan/perubahan log, gunakan penyimpanan terproteksi atau immutable, dan dokumentasikan audit akses.
- Uji skenario database down, Fluent Bit restart, buffer penuh, dan pemulihan secara berkala.
- Jika volume telemetry meningkat jauh melampaui kapasitas PostgreSQL, evaluasi penyimpanan khusus log/observability yang sesuai dengan pola ingest dan query.

## 10. Refleksi Keamanan dan Operasional

Praktikum ini menunjukkan bahwa centralized logging bukan hanya mengirimkan pesan ke database. Pipeline perlu diuji dari sisi penerimaan event, buffering, retry, penyimpanan, parsing, redaction, dan retensi. Status container yang berjalan belum cukup untuk membuktikan semua log berhasil tersimpan; metrics Fluent Bit dan query PostgreSQL perlu dibandingkan dengan rentang pengukuran yang sama.

Dari sisi keamanan, credential harus dilindungi dan data sensitif perlu disaring sebelum masuk ke database. Dari sisi operasional, buffer persisten, monitoring, retensi, dan pengujian pemulihan membantu menjaga ketersediaan serta kelengkapan log. Perbedaan jumlah event pada pengujian juga menjadi pengingat bahwa setiap metrik perlu memiliki baseline dan waktu pengambilan yang jelas.

## 11. Kesimpulan

Praktikum Bab 6 berhasil membangun centralized logging menggunakan Fluent Bit dan PostgreSQL. Log dari tiga service generator dapat diterima dan disimpan dalam format JSONB. Pengujian menunjukkan mekanisme buffering dan retry dapat membantu pengiriman log ketika PostgreSQL berhenti sementara. Praktikum juga mencakup penelusuran transaksi dengan `request_id`, parsing JSON, redaction token sintetis, analisis jumlah event, dan kebijakan retensi tujuh hari. Untuk penerapan production-like, pengamanan credential, pembatasan hak akses, perlindungan data sensitif, monitoring buffer, dan pengujian pemulihan perlu diterapkan secara konsisten.

---

## Referensi

- [Cheatsheet Bab 6 — Centralized Logging](https://github.com/ferryas-pens/devsecops/blob/main/cheatsheets/bab-06-cs.md)
- [Repository DevSecOps PENS](https://github.com/ferryas-pens/devsecops)
