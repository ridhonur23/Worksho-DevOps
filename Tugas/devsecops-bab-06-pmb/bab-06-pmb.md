# TUGAS PRAKTIKUM WORKSHOP DEVOPS — BAB 6 PMB PENS


![Gambar 1](images/gambar_01.png)

Dosen Pengampu :

Dr. Ferry Astika Saputra, ST, M.Sc

Disusun Oleh :

Moch Ridho Nur Mahendra Putra (3126640063)

D4 - LJ TEKNIK INFORMATIKA

PROGRAM STUDI D4 TEKNIK INFORMATIKA

POLITEKNIK ELEKTRONIKA NEGERI SURABAYA

2026


## Build dan jalankan aplikasi PMB


![Gambar 2](images/gambar_02.png)


## Periksa kesehatan aplikasi


![Gambar 3](images/gambar_03.png)


## Pengujian skenario aplikasi PMB


### Jalankan skenario normal


![Gambar 4](images/gambar_04.png)

Hasil pada browser


![Gambar 5](images/gambar_05.jpeg)

Pada pengujian normal, sistem berhasil menjalankan proses pendaftaran dan verifikasi tanpa mengalami gangguan. Berdasarkan hasil terminal setelah menjalankan script demo-normal.sh, data pendaftaran dengan ID 941a0b00 berhasil mencapai status VERIFIED dengan jumlah percobaan sebanyak satu kali dan tanpa kode kegagalan.


### Jalankan skenario timeout


![Gambar 6](images/gambar_06.png)

Hasil pada browser


![Gambar 7](images/gambar_07.jpeg)

Pada pengujian simulasi insiden, aplikasi PMB berhasil menunjukkan kondisi kegagalan verifikasi akibat dependency_timeout. Berdasarkan hasil yang ditampilkan pada halaman Status Verifikasi, pendaftaran dengan ID bcb741af mengalami tiga kali percobaan verifikasi. Karena layanan dependensi mengalami timeout, proses verifikasi tidak dapat diselesaikan dan sistem menetapkan status akhir menjadi FAILED dengan kode kegagalan VERIFY-TIMEOUT.

Hasil tersebut juga terlihat pada terminal setelah menjalankan script demo-incident.sh, yang menampilkan status FAILED, jumlah percobaan sebanyak 3 kali, serta kode kegagalan VERIFY-TIMEOUT


### Jalankan skenario recovery


![Gambar 8](images/gambar_08.png)

Tampilan pada browser


![Gambar 9](images/gambar_09.jpeg)

Pada tahap pengujian pemulihan (recovery), mode insiden diatur kembali menjadi none menggunakan perintah ./scripts/set-incident.sh none. Berdasarkan hasil terminal, perubahan mode insiden berhasil dilakukan dan sistem menampilkan pesan [PASS] Mode insiden: none.

Setelah mode insiden dinonaktifkan, dilakukan pendaftaran baru melalui aplikasi PMB. Hasil pada halaman Status Verifikasi menunjukkan bahwa pendaftaran dengan ID 3bde5d4c berhasil mencapai status VERIFIED dengan satu kali percobaan dan tanpa kode kegagalan.


## Analisis centralized logging


### Periksa log Fluent Bit


![Gambar 10](images/gambar_10.png)

og menunjukkan bahwa Fluent Bit berhasil menerima log dari layanan registration-api dan auth-service


### periksa endpoint kesehatan


![Gambar 11](images/gambar_11.png)

Endpoint http://127.0.0.1:2020/api/v1/health berhasil diakses dengan respons HTTP 200, menandakan Fluent Bit berjalan dengan baik


### Periksa metric


![Gambar 12](images/gambar_12.png)

Hasil metrics menunjukkan sebanyak 1.633 record berhasil diproses dan dikirim ke output PostgreSQL tanpa error maupun retry


### Ambil request ID transaksi Dan Jalankan query investigasi log


![Gambar 13](images/gambar_13.jpeg)


![Gambar 14](images/gambar_14.jpeg)


![Gambar 15](images/gambar_15.png)

Berdasarkan hasil analisis log, sistem berhasil menelusuri aktivitas pendaftaran menggunakan request_id terkait. Hasil menunjukkan bahwa layanan verification-worker mengalami tiga kali percobaan ulang hingga terjadi dependency_timeout dengan kode kegagalan VERIFY-TIMEOUT. Data log dari ketiga layanan, yaitu registration-api, auth-service, dan verification-worker, juga berhasil terkumpul di database log terpusat


## Pengujian buffering


### Lihat jumlah log sebelum pengujian


![Gambar 16](images/gambar_16.png)


### Stop Database Log Sementara


![Gambar 17](images/gambar_17.png)


### Buat transaksi baru


![Gambar 18](images/gambar_18.png)


### Start Database log Kembali


![Gambar 19](images/gambar_19.png)


### Periksa jumlah log Kembali


![Gambar 20](images/gambar_20.png)

Pada pengujian buffering, jumlah log sebelum database dihentikan tercatat sebanyak 1.798 record. Setelah layanan log-db dihentikan sementara, dilakukan transaksi pendaftaran baru melalui aplikasi PMB. Selanjutnya, database log dijalankan kembali menggunakan perintah docker compose start log-db.

Hasil pemeriksaan menunjukkan jumlah log meningkat menjadi 1.819 record, atau bertambah sebanyak 21 record. Hal ini menunjukkan bahwa Fluent Bit berhasil menyimpan log sementara dan mengirimkannya kembali ke database setelah layanan database aktif


## Verifikasi dan pengumpulan bukti


![Gambar 21](images/gambar_21.png)

Berdasarkan hasil pengujian verify.sh, seluruh layanan PMB berhasil berjalan dengan status sehat. Portal PMB dapat diakses, terdapat 9 data pendaftaran dan 1.835 record log yang tersimpan. Pemeriksaan juga menunjukkan bahwa konfigurasi layanan berjalan baik dan tidak ditemukan kebocoran secret. Selanjutnya, script collect-evidence.sh berhasil mengumpulkan bukti pengujian ke direktori reports/, berupa status container, checksum konfigurasi, metrics Fluent Bit, dan hasil analisis insiden. File .env juga dipastikan tidak disertakan dalam bukti tersebut


## Evaluasi dan Latihan Mandiri


### 1. Apa risiko kehilangan log ketika Fluent Bit tidak tersedia?

Ketika Fluent Bit tidak tersedia, log dari aplikasi berisiko tidak terkumpul dan tidak terkirim ke database log. Jika mekanisme buffering aktif, log dapat disimpan sementara dan dikirim kembali setelah Fluent Bit atau layanan tujuan berjalan normal. Namun, jika kapasitas buffer penuh atau terjadi kerusakan penyimpanan, sebagian log berpotensi hilang. Akibatnya, proses pemantauan dan investigasi gangguan menjadi kurang lengkap


### 2. Mengapa structured logging lebih mudah dianalisis dibanding plain text logging?

Structured logging menggunakan format terstruktur seperti JSON yang memiliki pasangan key-value, misalnya timestamp, service, severity, event, dan request_id. Data tersebut lebih mudah difilter, dikelompokkan, dan dicari menggunakan query SQL. Sementara itu, plain text logging berupa teks biasa sehingga membutuhkan proses parsing tambahan untuk mengambil informasi tertentu


### 3. Kapan PostgreSQL tidak lagi cocok sebagai log storage utama?

PostgreSQL mulai kurang cocok digunakan sebagai penyimpanan log utama ketika volume log semakin besar, kecepatan penulisan sangat tinggi, kebutuhan pencarian dan analisis semakin kompleks, serta kebutuhan penyimpanan jangka panjang meningkat. Dalam kondisi tersebut, sistem khusus log seperti Elasticsearch atau OpenSearch dapat menjadi alternatif yang lebih sesuai


### 4. Apa perbedaan log untuk observability dan log untuk forensik?

Log untuk observability digunakan untuk memantau kondisi aplikasi, mendeteksi gangguan, dan mengetahui performa layanan secara real-time. Sementara itu, log untuk forensik digunakan untuk menyelidiki kejadian atau insiden secara mendalam dengan melihat kronologi aktivitas, sumber kejadian, dan bukti yang berkaitan. Log forensik membutuhkan integritas, kelengkapan, serta perlindungan data agar bukti tidak mudah diubah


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

### Kesimpulan
Berdasarkan praktikum Workshop DevOps Bab 6, dapat disimpulkan bahwa penerapan Centralized Logging menggunakan Fluent Bit dan PostgreSQL dapat membantu mengumpulkan, menyimpan, serta menganalisis log dari berbagai layanan aplikasi secara terpusat. Melalui simulasi aplikasi PMB, berhasil dilakukan pengujian terhadap beberapa kondisi, mulai dari proses pendaftaran normal, simulasi kegagalan akibat dependency timeout, hingga pemulihan layanan (recovery). Hasil pengujian menunjukkan bahwa sistem mampu membedakan kondisi berhasil dan gagal berdasarkan status verifikasi serta kode kegagalan yang dihasilkan.

Penerapan Fluent Bit juga berhasil mengumpulkan log dari beberapa layanan, yaitu registration-api, auth-service, dan verification-worker, kemudian menyimpannya ke dalam database PostgreSQL. Penggunaan request_id memudahkan proses penelusuran aktivitas transaksi sehingga kronologi kejadian dan sumber permasalahan dapat diketahui dengan lebih terstruktur. Selain itu, pengujian buffering membuktikan bahwa Fluent Bit mampu menyimpan log sementara ketika database log tidak tersedia dan mengirimkannya kembali setelah layanan database aktif. Hal ini ditunjukkan dengan peningkatan jumlah log dari 1.798 menjadi 1.819 record.

Dari praktikum ini juga diperoleh pemahaman mengenai pentingnya structured logging dalam proses pemantauan dan investigasi insiden. Format log yang terstruktur memudahkan pencarian, pengelompokan, dan analisis menggunakan query SQL. Pengelolaan log juga perlu memperhatikan kapasitas penyimpanan, mekanisme buffering, keamanan informasi, serta pemisahan data transaksi dengan data logging agar proses investigasi tidak mengganggu operasional aplikasi.

Secara keseluruhan, praktikum ini memberikan pemahaman bahwa centralized logging merupakan salah satu komponen penting dalam penerapan DevOps karena membantu meningkatkan visibilitas aktivitas aplikasi, mempercepat identifikasi gangguan, dan mempermudah proses analisis insiden. Dengan adanya sistem logging terpusat, pengelolaan aplikasi dapat dilakukan secara lebih terstruktur, terukur, dan mudah dievaluasi.
