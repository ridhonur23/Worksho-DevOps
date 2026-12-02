# Laporan Praktikum Workshop DevOps — Bab 7
## Monitoring Resource dengan Prometheus, cAdvisor, Node Exporter, dan Grafana

**Dosen Pengampu:** Dr. Ferry Astika Saputra, ST, M.Sc  
**Disusun oleh:** Moch Ridho Nur Mahendra Putra (3126640063)  
**Program:** D4 - LJ Teknik Informatika  
**Institusi:** Politeknik Elektronika Negeri Surabaya  
**Tahun:** 2026

## 1. Tujuan Praktikum

Praktikum Bab 7 bertujuan membangun stack monitoring resource menggunakan Prometheus, Node Exporter, cAdvisor, dan Grafana. Pengujian mencakup validasi konfigurasi dan rules, query PromQL, recording rule, alert, negative test target down, serta integrasi opsional dengan log Bab 6.

## 2. Konfigurasi Stack Monitoring

Konfigurasi awal mencakup file `.env.example`, `.gitignore`, `compose.yaml`, konfigurasi Prometheus, recording rules, alert rules, unit test, datasource Grafana, dashboard provider, dan dashboard overview. File `.env` digunakan untuk konfigurasi lokal dan tidak disertakan ke repository. Direktori `reports/` dan file log juga diabaikan melalui `.gitignore`.

![File .env.example untuk kredensial dan konfigurasi lokal](assets/bab-07-01.png)

![Perintah menyalin .env.example menjadi .env dan membatasi permission](assets/bab-07-02.png)

![Konfigurasi .gitignore](assets/bab-07-03.png)

![Konfigurasi compose.yaml untuk service monitoring](assets/bab-07-04.png)

![Konfigurasi prometheus.yml](assets/bab-07-05.png)

![Konfigurasi recording-rules.yml](assets/bab-07-06.png)

![Konfigurasi alert-rules.yml](assets/bab-07-07.png)

![Konfigurasi unit test rules Prometheus](assets/bab-07-08.png)

![Konfigurasi datasource Grafana](assets/bab-07-09.png)

![Konfigurasi dashboard provider](assets/bab-07-10.png)

![Konfigurasi dashboard overview Grafana](assets/bab-07-11.png)

![Script verify-stack.sh](assets/bab-07-12.png)

![Script connect-bab6.sh](assets/bab-07-13.png)

![Perintah validasi permission dan konfigurasi](assets/bab-07-14.png)

![Validasi JSON dashboard](assets/bab-07-15.png)

![Validasi konfigurasi Prometheus dan rules dengan promtool](assets/bab-07-16.png)

![Menjalankan stack monitoring dan memeriksa container](assets/bab-07-17.png)

## 3. Menjalankan Stack dan Memeriksa Service

Sebelum stack dijalankan, konfigurasi Docker Compose, file Prometheus, recording rules, alert rules, dan unit test divalidasi. Hasil validasi pada terminal menunjukkan konfigurasi Prometheus valid, lima recording rules ditemukan, lima alert rules ditemukan, dan pengujian rules berhasil. Setelah itu stack monitoring dijalankan dan status container diperiksa menggunakan `docker compose ps`.

## 4. Query PromQL Dasar

Query `up` digunakan untuk melihat status target. Recording rule `instance:node_cpu_utilisation:ratio_rate5m` digunakan untuk memantau utilisasi CPU host, sedangkan `instance:node_memory_utilisation:ratio` digunakan untuk utilisasi memori. Untuk melihat container dengan penggunaan CPU dan memori tertinggi digunakan query `topk()`.

![Query up untuk memeriksa status target Prometheus](assets/bab-07-18.png)

![Query utilisasi CPU host berbasis recording rule](assets/bab-07-19.png)

![Query utilisasi memori host](assets/bab-07-20.png)

![Top lima container berdasarkan penggunaan CPU](assets/bab-07-21.png)

![Top lima container berdasarkan penggunaan memory working set](assets/bab-07-22.png)

## 5. Pengujian Beban dan Alert

### 5.1 Pengujian Beban Container

Load generator dijalankan dengan batas penggunaan setengah core CPU. Penggunaan CPU diamati melalui query:

```promql
container:cpu_usage_cores:rate1m{name=~".*load-generator.*"}
```

Alert `ContainerHighCPU` kemudian diperiksa melalui:

```promql
ALERTS{alertname="ContainerHighCPU"}
```

Setelah evidence diperoleh, load generator dihentikan dan profile dihapus agar resource kembali normal.

![Menjalankan load generator dengan batas CPU](assets/bab-07-23.png)

![Grafik penggunaan CPU load generator](assets/bab-07-24.png)

![Status alert ContainerHighCPU](assets/bab-07-25.png)

![Menghentikan dan menghapus load generator](assets/bab-07-26.png)

### 5.2 Negative Test Target Down

Negative test dilakukan dengan menghentikan Node Exporter. Setelah menunggu sedikitnya 75 detik, query `up{job="node-exporter"}` menunjukkan nilai `0` dan alert `TargetDown` berada pada status firing. Node Exporter kemudian dijalankan kembali untuk memulihkan target.

![Menghentikan service node-exporter](assets/bab-07-27.png)

![Query up menunjukkan node-exporter tidak tersedia](assets/bab-07-28.png)

![Alert TargetDown dalam kondisi firing](assets/bab-07-29.png)

![Menjalankan kembali node-exporter](assets/bab-07-30.png)

## 6. Integrasi Opsional Log Bab 6

Integrasi dilakukan ketika stack Bab 6 dan Bab 7 sama-sama berjalan. Script `connect-bab6.sh` menghubungkan PostgreSQL log Bab 6 ke Grafana menggunakan role read-only. Pada Grafana Explore dipilih datasource **PostgreSQL Logs Bab 6**, kemudian log ditampilkan berdasarkan waktu, tag, nama container, source, dan pesan log.

![Menjalankan script integrasi Bab 6](assets/bab-07-31.png)

![Query log Bab 6 melalui Grafana Explore](assets/bab-07-32.png)

## 7. Evaluasi dan Latihan Mandiri

### 1. Estimasi CPU host tanpa dan dengan Recording Rule

Berdasarkan pengujian, estimasi penggunaan CPU host tanpa Recording Rule sebesar **1,1938%**, sedangkan dengan Recording Rule sebesar **1,2404%**. Kedua hasil relatif sama dengan sedikit perbedaan akibat waktu pengambilan sampel. Recording Rule membuat query lebih sederhana karena Prometheus menyimpan hasil perhitungan secara berkala dan berpotensi mengurangi beban komputasi saat query digunakan berulang kali. Namun, Recording Rule membutuhkan penyimpanan time series tambahan.

![Query estimasi CPU host tanpa recording rule](assets/bab-07-33.png)

![Konfigurasi recording rule untuk CPU host](assets/bab-07-34.png)

![Perbandingan hasil query CPU host dengan recording rule](assets/bab-07-35.png)

### 2. Dampak scrape interval 5 detik dan 30 detik

Pada konfigurasi 5 detik, Prometheus mengambil sampel lebih sering sehingga spike singkat lebih mungkin tertangkap, tetapi jumlah sampel, penggunaan storage, dan aktivitas jaringan meningkat. Pada konfigurasi 30 detik, jumlah sampel lebih sedikit sehingga beban storage dan network lebih rendah, tetapi spike yang berlangsung singkat berisiko tidak teramati. Pemilihan interval perlu disesuaikan dengan kebutuhan monitoring dan kapasitas sistem.

![Konfigurasi scrape interval 5 detik](assets/bab-07-36.png)

![Jumlah sampel pada pengujian scrape interval 5 detik](assets/bab-07-37.png)

![Konfigurasi scrape interval 30 detik](assets/bab-07-38.png)

![Jumlah sampel pada pengujian scrape interval 30 detik](assets/bab-07-39.png)

![Perbandingan grafik hasil pengamatan interval scrape](assets/bab-07-40.png)

### 3. Alert filesystem tersisa di bawah 10 persen dan unit test

Alert `FilesystemSpaceLow` dibuat untuk mendeteksi kapasitas filesystem yang tersisa di bawah 10%. Validasi rule dilakukan menggunakan `promtool`, sedangkan unit test menggunakan file `alert_rules_test.yml` untuk memastikan kondisi alert sesuai dengan nilai input yang diuji. Hasil terminal menunjukkan enam rules berhasil ditemukan dan pengujian selesai dengan status `SUCCESS`.

![Validasi alert filesystem dan unit test menggunakan promtool](assets/bab-07-41.png)

### 4. Cardinality label cAdvisor

Berdasarkan pengukuran pada metrik `container_cpu_usage_seconds_total`, label `id` memiliki cardinality tertinggi dengan **38 nilai unik**. Sementara itu, label `name`, `image`, dan `container_label_com_docker_compose_service` masing-masing memiliki **7 nilai unik**. Label `id` dapat berubah ketika container dibuat ulang sehingga perlu dipertimbangkan untuk tidak digunakan pada metrik dengan retensi jangka panjang. Informasi detailnya dapat disimpan melalui logging. Label `name`, `image`, dan `container_label_com_docker_compose_service` layak dipertahankan karena membantu identifikasi dan pengelompokan container.

![Pengukuran cardinality label id](assets/bab-07-42.png)

![Pengukuran cardinality label name](assets/bab-07-43.png)

![Pengukuran cardinality label image](assets/bab-07-44.png)

![Pengukuran cardinality label container_label_com_docker_compose_service](assets/bab-07-45.png)

### 5. Panel network receive/transmit

Panel network dapat ditambahkan menggunakan dua query berikut. Keduanya mengukur laju perubahan counter byte per detik selama rentang lima menit.

```promql
rate(node_network_receive_bytes_total[5m])
```

```promql
rate(node_network_transmit_bytes_total[5m])
```

![Panel query network receive/transmit](assets/bab-07-46.png)

### 6. Korelasi kenaikan CPU container dengan log Bab 6

Penggunaan CPU container dipantau melalui Grafana Bab 7, sedangkan aktivitas aplikasi diperoleh dari log Fluent Bit pada PostgreSQL Bab 6. Hasil pengolahan log menunjukkan **100 aktivitas retry** pada service worker dengan severity `ERROR`, dengan jumlah tertinggi **20 log per menit**. Penggunaan CPU worker dibandingkan dengan aktivitas log pada rentang waktu yang sama. Jika kenaikan CPU terjadi bersamaan dengan aktivitas retry, hal tersebut menunjukkan indikasi korelasi. Namun, korelasi belum cukup untuk menyatakan sebab-akibat karena CPU juga dapat dipengaruhi proses lain. Pembuktian sebab-akibat memerlukan pengujian terkontrol dengan membandingkan penggunaan CPU ketika retry dijalankan dan ketika tidak dijalankan.

![Hasil query log retry worker dari PostgreSQL Bab 6](assets/bab-07-47.png)

### 7. Rancangan SLI dan SLO

SLI (*Service Level Indicator*) merupakan indikator untuk mengukur kualitas layanan, sedangkan SLO (*Service Level Objective*) merupakan target yang ingin dicapai. Rancangan sederhana pada praktikum ini:

| Indikator (SLI) | Target (SLO) |
|---|---:|
| Availability | Minimal 99% per bulan |
| Request success rate | Minimal 99% |
| Response time | 95% request di bawah 500 ms |
| Error rate | Maksimal 1% |

CPU tidak dapat menjadi pengganti langsung availability pengguna karena CPU hanya menunjukkan penggunaan sumber daya prosesor, bukan apakah aplikasi dapat diakses dan digunakan. CPU rendah tidak menjamin aplikasi normal karena service atau database bisa mengalami error. Sebaliknya, CPU tinggi belum tentu membuat aplikasi tidak tersedia. Availability lebih tepat diukur dari keberhasilan aplikasi memberikan layanan kepada pengguna, dengan memperhatikan response time dan error rate.

## 8. Troubleshooting dan Analisis Hasil

| Gejala | Penyebab yang mungkin | Tindakan korektif |
|---|---|---|
| Target Prometheus berstatus down | Exporter berhenti, port tidak sesuai, atau jaringan antar-container bermasalah | Periksa `docker compose ps`, log exporter, konfigurasi target, dan konektivitas jaringan |
| Dashboard Grafana tidak menampilkan data | Datasource salah, Prometheus belum scrape target, atau query tidak sesuai | Uji datasource, periksa halaman Targets Prometheus, lalu validasi query PromQL |
| Recording rule tidak tersedia | File rule tidak dimuat atau ekspresi salah | Periksa `rule_files`, jalankan `promtool check rules`, dan periksa log Prometheus |
| Alert tidak firing | Kondisi belum terpenuhi, durasi `for` belum tercapai, atau rule gagal dievaluasi | Periksa ekspresi, label, nilai metrik, dan halaman Alerts |
| Jumlah time series meningkat tajam | Cardinality label terlalu tinggi atau label dinamis digunakan | Kurangi label ber-cardinality tinggi dan pindahkan detail dinamis ke log |
| Data spike singkat tidak terlihat | Scrape interval terlalu panjang dibanding durasi spike | Sesuaikan scrape interval dan evaluasi biaya storage serta network |

### Analisis Masalah dan Diagnosis

Salah satu masalah yang diuji adalah target Node Exporter tidak tersedia. Diagnosis dilakukan dengan menghentikan service `node-exporter`, kemudian memeriksa query `up{job="node-exporter"}`. Hasil menunjukkan nilai `0`, yang berarti Prometheus tidak berhasil melakukan scrape target. Setelah menunggu sedikitnya 75 detik, alert `TargetDown` berubah menjadi firing. Node Exporter kemudian dijalankan kembali untuk memulihkan target. Pengujian ini membuktikan bahwa status target dan alert dapat digunakan untuk mendeteksi exporter yang tidak tersedia.

## 9. Risiko Keamanan dan Operasional

1. **Kebocoran kredensial.** Password Grafana dan PostgreSQL yang disimpan langsung dalam file konfigurasi atau repository dapat disalahgunakan. File `.env` perlu dikecualikan dari version control.
2. **Akses dashboard dan metrics tanpa otorisasi.** Endpoint Prometheus, exporter, dan Grafana dapat mengekspos informasi internal apabila akses jaringan tidak dibatasi.
3. **Cardinality tinggi.** Label yang terlalu dinamis meningkatkan jumlah time series, konsumsi memori, storage, dan beban query Prometheus.
4. **Scrape interval tidak tepat.** Interval terlalu kecil meningkatkan beban storage dan network, sedangkan interval terlalu besar dapat melewatkan spike singkat.
5. **Alert tidak efektif.** Rule yang salah atau ambang yang tidak sesuai dapat menghasilkan false positive maupun keterlambatan deteksi.
6. **Ketergantungan pada satu sistem monitoring.** Jika Prometheus atau Grafana gagal, visibilitas operasional dapat berkurang. Monitoring juga perlu memiliki pemantauan kesehatan dan prosedur pemulihan.

## 10. Rekomendasi untuk Production-like Environment

- Simpan kredensial melalui secret manager atau mekanisme secret yang sesuai, bukan hardcode di repository.
- Batasi akses Grafana, Prometheus, dan endpoint exporter melalui autentikasi, firewall, serta jaringan internal.
- Gunakan role read-only untuk integrasi datasource log Bab 6.
- Terapkan retensi data, persistent storage, backup konfigurasi, dan pemantauan kapasitas disk.
- Evaluasi scrape interval berdasarkan kebutuhan deteksi dan kemampuan infrastruktur.
- Hindari label dinamis ber-cardinality tinggi seperti container ID pada metrik ber-retensi panjang.
- Uji recording rules dan alert rules menggunakan `promtool` sebelum deployment.
- Buat prosedur penanganan alert, eskalasi, dan pemulihan ketika exporter atau server monitoring gagal.
- Pantau kualitas layanan menggunakan availability, request success rate, response time, dan error rate; jangan hanya mengandalkan metrik CPU.

## 11. Refleksi Keamanan dan Operasional

Praktikum ini menunjukkan bahwa monitoring tidak cukup hanya menampilkan grafik resource. Prometheus perlu memiliki target scrape yang sehat, recording rules yang valid, alert yang teruji, dan dashboard yang menampilkan informasi relevan. Negative test terhadap Node Exporter memperlihatkan bahwa gangguan target dapat dideteksi melalui metrik `up` dan alert `TargetDown`.

Pengujian juga memperlihatkan trade-off antara frekuensi scrape, jumlah time series, dan beban infrastruktur. Label ber-cardinality tinggi perlu dikendalikan agar Prometheus tetap efisien. Dari sisi keamanan, kredensial harus dipisahkan dari repository dan akses ke dashboard maupun endpoint metrics perlu dibatasi. Integrasi log Bab 6 membantu investigasi, tetapi korelasi metrik dan log tidak otomatis membuktikan hubungan sebab-akibat.

## Catatan Penggunaan AI dalam Praktikum

Dalam praktikum ini, Generative AI (Gemini) digunakan sebagai teman diskusi untuk membantu penulisan analisis, merapikan kalimat agar lebih ringkas dan mudah dipahami, serta mencari solusi saat menghadapi kendala teknis selama praktikum.

## 12. Kesimpulan

Praktikum Bab 7 berhasil membangun dan memvalidasi stack monitoring menggunakan Prometheus, Node Exporter, cAdvisor, dan Grafana. Query PromQL dan recording rules digunakan untuk memantau CPU, memori, serta penggunaan resource container. Pengujian load generator menghasilkan alert `ContainerHighCPU`, sedangkan negative test Node Exporter menghasilkan alert `TargetDown` yang pulih setelah service dijalankan kembali. Praktikum juga membahas dampak scrape interval, pengujian alert filesystem, cardinality label cAdvisor, integrasi log Bab 6, serta rancangan SLI dan SLO. Hasil ini menegaskan pentingnya monitoring yang terukur, pengendalian cardinality, pengamanan kredensial, dan pengujian alert untuk mendukung keandalan layanan.

## Referensi

- [Repository DevSecOps PENS](https://github.com/ferryas-pens/devsecops)
![Bukti tambahan praktikum Bab 7 (48)](assets/bab-07-48.png)

![Bukti tambahan praktikum Bab 7 (49)](assets/bab-07-49.png)

![Bukti tambahan praktikum Bab 7 (50)](assets/bab-07-50.png)

![Bukti tambahan praktikum Bab 7 (51)](assets/bab-07-51.png)

