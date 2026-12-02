# Laporan Praktikum Workshop DevOps — Bab 6 PMB PENS
## Pengujian Aplikasi PMB dan Centralized Logging

**Dosen Pengampu:** Dr. Ferry Astika Saputra, ST, M.Sc  
**Disusun oleh:** Moch Ridho Nur Mahendra Putra (3126640063)  
**Program:** D4 - LJ Teknik Informatika  
**Institusi:** Politeknik Elektronika Negeri Surabaya  
**Tahun:** 2026

![Logo PENS](assets/pmb-06-01.png)

---

## 1. Tujuan Praktikum

Praktikum ini menguji aplikasi Penerimaan Mahasiswa Baru (PMB) melalui beberapa skenario, yaitu kondisi normal, simulasi timeout, dan pemulihan layanan. Selain itu, praktikum memeriksa penerapan centralized logging menggunakan Fluent Bit dan PostgreSQL untuk mengumpulkan, memantau, serta menelusuri log aktivitas aplikasi berdasarkan `request_id`.

## 2. Build dan Menjalankan Aplikasi PMB

Aplikasi PMB dijalankan menggunakan Docker Compose. Setelah proses build dan startup, status container diperiksa untuk memastikan service utama berjalan. Pemeriksaan kesehatan dilakukan melalui endpoint aplikasi dan endpoint health masing-masing service.

![Build dan status container aplikasi PMB](assets/pmb-06-02.png)

![Pemeriksaan endpoint kesehatan aplikasi](assets/pmb-06-03.png)

## 3. Pengujian Skenario Aplikasi PMB

### 3.1 Skenario Normal

Skenario normal dijalankan menggunakan script `demo-normal.sh`. Hasil pengujian menunjukkan proses pendaftaran dan verifikasi berjalan tanpa gangguan. Pendaftaran dengan ID `941a0b00` berhasil mencapai status `VERIFIED`, dengan satu kali percobaan dan tanpa kode kegagalan.

![Eksekusi skenario normal](assets/pmb-06-04.png)

![Hasil skenario normal pada browser](assets/pmb-06-05.jpeg)

### 3.2 Skenario Timeout

Skenario insiden dijalankan menggunakan script `demo-incident.sh` dengan simulasi `dependency_timeout`. Pendaftaran dengan ID `bcb741af` mengalami tiga kali percobaan verifikasi. Karena layanan dependensi mengalami timeout, verifikasi tidak dapat diselesaikan dan status akhir menjadi `FAILED` dengan kode `VERIFY-TIMEOUT`.

![Eksekusi skenario timeout](assets/pmb-06-06.png)

![Hasil skenario timeout pada browser](assets/pmb-06-07.png)

### 3.3 Skenario Recovery

Mode insiden dikembalikan menjadi `none` menggunakan perintah:

```bash
./scripts/set-incident.sh none
```

Terminal menampilkan `[PASS] Mode insiden: none`. Setelah itu, pendaftaran baru dilakukan melalui aplikasi PMB. Pendaftaran dengan ID `3bde5d4c` berhasil mencapai status `VERIFIED` dengan satu kali percobaan dan tanpa kode kegagalan.

![Perintah recovery dan perubahan mode insiden](assets/pmb-06-08.jpeg)

![Hasil recovery pada browser](assets/pmb-06-09.png)

## 4. Analisis Centralized Logging

### 4.1 Pemeriksaan Log Fluent Bit

Log Fluent Bit diperiksa untuk memastikan event dari service aplikasi diterima. Hasil pemeriksaan menunjukkan Fluent Bit menerima log dari `registration-api` dan `auth-service`.

![Log Fluent Bit](assets/pmb-06-10.png)

### 4.2 Pemeriksaan Health Endpoint

Endpoint kesehatan Fluent Bit diperiksa melalui:

```bash
curl -i http://127.0.0.1:2020/api/v1/health
```

Endpoint memberikan respons HTTP `200`, yang menunjukkan layanan Fluent Bit berjalan dan endpoint kesehatannya dapat diakses.

![Pemeriksaan endpoint health Fluent Bit](assets/pmb-06-11.png)

### 4.3 Pemeriksaan Metrics

Metrics Fluent Bit menunjukkan sebanyak **1.633 record** berhasil diproses dan dikirim ke output PostgreSQL tanpa error maupun retry pada saat pemeriksaan.

![Metrics Fluent Bit](assets/pmb-06-12.jpeg)

### 4.4 Investigasi Berdasarkan `request_id`

`request_id` transaksi digunakan untuk menelusuri rangkaian event pada log terpusat. Hasil analisis menunjukkan `verification-worker` mengalami tiga kali percobaan ulang sebelum terjadi `dependency_timeout` dengan kode `VERIFY-TIMEOUT`. Log dari `registration-api`, `auth-service`, dan `verification-worker` berhasil dikumpulkan pada database log terpusat.

![Request ID dan query investigasi](assets/pmb-06-13.jpeg)

![Hasil query kronologi log](assets/pmb-06-14.png)

## 5. Pengujian Buffering

Pengujian buffering dilakukan dengan membandingkan jumlah record sebelum dan sesudah service `log-db` dihentikan sementara. Jumlah awal tercatat sebanyak **1.798 record**. Ketika database log dihentikan, transaksi baru dilakukan melalui aplikasi PMB. Setelah itu, service `log-db` dijalankan kembali menggunakan:

```bash
docker compose start log-db
```

Hasil pemeriksaan menunjukkan jumlah log meningkat menjadi **1.819 record**, atau bertambah **21 record**. Berdasarkan hasil tersebut, Fluent Bit berhasil menampung log sementara dan mengirimkannya kembali setelah database aktif.

![Jumlah log sebelum pengujian buffering](assets/pmb-06-15.png)

![Menghentikan service database log](assets/pmb-06-16.png)

![Transaksi baru ketika database log berhenti](assets/pmb-06-17.png)

![Menjalankan kembali database log](assets/pmb-06-18.png)

![Jumlah log setelah database aktif kembali](assets/pmb-06-19.png)

## 6. Verifikasi dan Pengumpulan Evidence

Script `verify.sh` menunjukkan seluruh layanan PMB berjalan dengan status sehat. Portal PMB dapat diakses, terdapat **9 data pendaftaran** dan **1.835 record log** yang tersimpan. Pemeriksaan juga menunjukkan tidak ditemukan kebocoran secret.

Script `collect-evidence.sh` berhasil mengumpulkan bukti pengujian ke direktori `reports/`, meliputi status container, checksum konfigurasi, metrics Fluent Bit, dan hasil analisis insiden. File `.env` dipastikan tidak disertakan dalam evidence.

![Hasil verifikasi dan pengumpulan evidence](assets/pmb-06-20.png)

## 7. Evaluasi dan Latihan Mandiri

### 1. Apa risiko kehilangan log ketika Fluent Bit tidak tersedia?

Ketika Fluent Bit tidak tersedia, log aplikasi berisiko tidak terkumpul dan tidak terkirim ke database log. Jika mekanisme buffering aktif, log dapat disimpan sementara dan dikirim kembali setelah Fluent Bit atau layanan tujuan berjalan normal. Namun, jika kapasitas buffer penuh atau penyimpanan mengalami kerusakan, sebagian log berpotensi hilang. Akibatnya, proses pemantauan dan investigasi gangguan menjadi kurang lengkap.

### 2. Mengapa structured logging lebih mudah dianalisis dibanding plain text logging?

Structured logging menggunakan format terstruktur seperti JSON yang memiliki pasangan key-value, misalnya `timestamp`, `service`, `severity`, `event`, dan `request_id`. Data tersebut lebih mudah difilter, dikelompokkan, dan dicari menggunakan query SQL. Sementara itu, plain text logging berupa teks biasa sehingga membutuhkan proses parsing tambahan untuk mengambil informasi tertentu.

### 3. Kapan PostgreSQL tidak lagi cocok sebagai log storage utama?

PostgreSQL mulai kurang cocok digunakan sebagai penyimpanan log utama ketika volume log semakin besar, kecepatan penulisan sangat tinggi, kebutuhan pencarian dan analisis semakin kompleks, serta kebutuhan penyimpanan jangka panjang meningkat. Dalam kondisi tersebut, sistem khusus log seperti Elasticsearch atau OpenSearch dapat menjadi alternatif yang lebih sesuai.

### 4. Apa perbedaan log untuk observability dan log untuk forensik?

Log untuk observability digunakan untuk memantau kondisi aplikasi, mendeteksi gangguan, dan mengetahui performa layanan secara real-time. Sementara itu, log untuk forensik digunakan untuk menyelidiki kejadian atau insiden secara mendalam dengan melihat kronologi aktivitas, sumber kejadian, dan bukti yang berkaitan. Log forensik membutuhkan integritas, kelengkapan, serta perlindungan data agar bukti tidak mudah diubah.

### 5. Buat query SQL untuk menampilkan jumlah log per menit dalam 10 menit terakhir.

```sql
SELECT
    date_trunc('minute', time) AS minute,
    COUNT(*) AS total_log
FROM logs.fluentbit
WHERE time >= NOW() - INTERVAL '10 minutes'
GROUP BY date_trunc('minute', time)
ORDER BY minute DESC;
```

## 8. Troubleshooting dan Analisis Hasil

| Gejala | Kemungkinan penyebab | Tindakan pemeriksaan |
|---|---|---|
| Container berjalan tetapi portal tidak dapat diakses | Service aplikasi belum siap atau port tidak sesuai | Periksa `docker compose ps`, log service, dan port yang dipublikasikan |
| Endpoint health tidak memberikan HTTP 200 | Fluent Bit belum berjalan atau endpoint monitoring tidak aktif | Periksa log Fluent Bit dan konfigurasi HTTP monitoring |
| Log dari service tertentu tidak ditemukan | Logging driver, tag, atau input Forward tidak sesuai | Periksa log container, tag log, konfigurasi input, dan metrics Fluent Bit |
| Status pendaftaran `FAILED` | Dependency mengalami timeout atau batas retry tercapai | Telusuri `request_id`, event retry, `dependency_timeout`, dan kode kegagalan |
| Log tidak bertambah setelah database aktif | Fluent Bit belum mengirim ulang buffer atau output mengalami error | Periksa log Fluent Bit, status `log-db`, metrics output, dan jumlah record PostgreSQL |

### Analisis Masalah dan Diagnosis

Masalah yang diuji pada aplikasi PMB adalah kegagalan verifikasi akibat `dependency_timeout`. Diagnosis dilakukan dengan mengambil `request_id` transaksi, kemudian menelusuri event pada centralized logging. Hasil query menunjukkan `verification-worker` melakukan tiga kali percobaan ulang sebelum proses berakhir dengan `VERIFY-TIMEOUT` dan status transaksi `FAILED`. Dengan korelasi `request_id`, kronologi kegagalan dapat diketahui tanpa hanya mengandalkan tampilan status akhir pada portal.

Pada pengujian buffering, service `log-db` dihentikan sementara. Setelah database dijalankan kembali, jumlah record meningkat dari 1.798 menjadi 1.819. Pertambahan 21 record menjadi bukti pada percobaan ini bahwa log yang tertahan berhasil dikirim setelah layanan tujuan pulih.

## 9. Risiko Keamanan dan Operasional

1. **Kehilangan log saat collector atau database terganggu.** Jika Fluent Bit tidak aktif, buffer penuh, atau penyimpanan sementara rusak, sebagian event dapat hilang dan kronologi insiden menjadi tidak lengkap.
2. **Kebocoran data sensitif.** Log yang berisi credential, token, atau data pribadi dapat menjadi sumber kebocoran apabila tidak disaring sebelum disimpan.
3. **Penyalahgunaan akses database log.** Akun dengan hak akses berlebihan dapat mengubah atau menghapus bukti log.
4. **Kegagalan dependency aplikasi.** Timeout pada layanan dependensi dapat menyebabkan transaksi gagal walaupun container aplikasi masih berjalan.
5. **Pertumbuhan volume log.** Log yang tidak memiliki retensi dan pemantauan kapasitas dapat memenuhi disk.
6. **Keterbatasan bukti pengujian.** Metrics dan jumlah record perlu dibandingkan pada rentang waktu yang sama agar hasil pengukuran tidak salah ditafsirkan.

## 10. Rekomendasi untuk Production-like Environment

- Terapkan timeout, retry terkontrol, dan exponential backoff untuk komunikasi antarlayanan.
- Sediakan mekanisme penanganan transaksi gagal, misalnya dead-letter queue dan proses re-verifikasi terkontrol oleh administrator.
- Aktifkan buffering persisten Fluent Bit, tentukan batas kapasitas, serta pantau retry, dropped records, dan output errors.
- Gunakan `request_id` yang tervalidasi dan konsisten untuk menghubungkan event lintas service.
- Terapkan structured logging dan redaction agar credential, token, serta data pribadi tidak masuk ke log.
- Batasi hak akses database log menggunakan prinsip least privilege dan lindungi jalur pengiriman log dengan enkripsi.
- Terapkan kebijakan retensi, backup, dan pemantauan kapasitas penyimpanan.
- Pertimbangkan partisi tabel berdasarkan waktu dan sistem penyimpanan log khusus jika volume ingest dan kebutuhan analisis meningkat.
- Lakukan pengujian berkala untuk skenario dependency timeout, database log tidak tersedia, pemulihan buffer, dan pengumpulan evidence.

## 11. Refleksi Keamanan dan Operasional

Praktikum ini menunjukkan bahwa status container `Up` tidak cukup untuk memastikan fungsi bisnis aplikasi berjalan dengan benar. Skenario normal, timeout, dan recovery perlu diuji melalui transaksi nyata serta diverifikasi menggunakan status pendaftaran dan log. Penggunaan `request_id` membantu menghubungkan aktivitas dari beberapa service sehingga penyebab kegagalan dapat ditelusuri berdasarkan kronologi.

Pengujian buffering juga memperlihatkan pentingnya memeriksa jumlah record sebelum dan sesudah gangguan database log. Pada sisi keamanan, credential perlu dipisahkan dari repository dan evidence, sementara log harus dijaga agar tidak memuat data sensitif. Untuk operasional produksi, monitoring, retensi, retry terkontrol, dan pengujian pemulihan perlu menjadi bagian dari prosedur rutin.

## 12. Kesimpulan

Praktikum Bab 6 PMB PENS berhasil menguji alur pendaftaran dalam kondisi normal, simulasi dependency timeout, dan recovery. Sistem dapat menunjukkan status `VERIFIED` pada kondisi normal dan setelah recovery, serta `FAILED` dengan kode `VERIFY-TIMEOUT` ketika dependensi mengalami timeout. Centralized logging menggunakan Fluent Bit dan PostgreSQL berhasil mengumpulkan log dari beberapa service dan menelusuri insiden berdasarkan `request_id`. Pengujian buffering menunjukkan pertambahan 21 record setelah database log aktif kembali. Hasil ini menegaskan pentingnya observability, korelasi log, perlindungan data sensitif, dan mekanisme pemulihan untuk menjaga keandalan aplikasi PMB.

---
