# TUGAS PRAKTIKUM WORKSHOP DEVOPS — BAB 7


![Gambar 1](images/gambar_01.png)

Dosen Pengampu :

Dr. Ferry Astika Saputra, ST, M.Sc

Disusun Oleh :

Moch Ridho Nur Mahendra Putra (3126640063)

D4 - LJ TEKNIK INFORMATIKA

PROGRAM STUDI D4 TEKNIK INFORMATIKA

POLITEKNIK ELEKTRONIKA NEGERI SURABAYA

2026


## Kotak Script 1 — File .env.example


![Gambar 2](images/gambar_02.png)

Aktifkan konfigurasi lokal:


![Gambar 3](images/gambar_03.png)


## Kotak Script 2 — File .gitignore


![Gambar 4](images/gambar_04.png)


## Kotak Script 3 — File compose.yaml


![Gambar 5](images/gambar_05.png)


## Kotak Script 4 — File prometheus/prometheus.yml


![Gambar 6](images/gambar_06.png)


## Kotak Script 5 — File prometheus/rules/recording-rules.yml


![Gambar 7](images/gambar_07.png)


## Kotak Script 6 — File prometheus/rules/alert-rules.yml


![Gambar 8](images/gambar_08.png)


## Kotak Script 7 — File prometheus/tests/rules.test.yml


![Gambar 9](images/gambar_09.png)


## Kotak Script 8 — File grafana/provisioning/datasources/datasources.yml


![Gambar 10](images/gambar_10.png)


## Kotak Script 9 — File grafana/provisioning/dashboards/provider.yml


![Gambar 11](images/gambar_11.png)


## Kotak Script 10 — File grafana/dashboards/bab-7-overview.json


![Gambar 12](images/gambar_12.png)


## Kotak Script 11 — File scripts/verify-stack.sh


![Gambar 13](images/gambar_13.png)


## Kotak Script 12 — File scripts/connect-bab6.sh


![Gambar 14](images/gambar_14.png)


## Kotak Perintah B — Memberi Izin dan Memvalidasi Konfigurasi


![Gambar 15](images/gambar_15.png)

Validasi JSON dashboard:


![Gambar 16](images/gambar_16.png)

Validasi konfigurasi dan rule Prometheus sebelum stack dinyalakan:


![Gambar 17](images/gambar_17.png)


## Kotak Perintah C — Menjalankan Stack Monitoring


![Gambar 18](images/gambar_18.png)


## Kotak Perintah D — Query PromQL Dasar


```promql
up
```


![Gambar 19](images/gambar_19.png)


```promql
instance:node_cpu_utilisation:ratio_rate5m * 100
```


![Gambar 20](images/gambar_20.png)


```promql
instance:node_memory_utilisation:ratio * 100
```


![Gambar 21](images/gambar_21.png)


```promql
topk(5, container:cpu_usage_cores:rate1m)
```


![Gambar 22](images/gambar_22.png)


```promql
topk(5, container:memory_working_set_bytes:sum)
```


![Gambar 23](images/gambar_23.png)


## Kotak Perintah E — Menguji Beban Container

Jalankan generator dengan batas setengah core CPU:


![Gambar 24](images/gambar_24.png)

Amati query berikut selama sedikitnya dua menit:


```promql
container:cpu_usage_cores:rate1m{name=~".*load-generator.*"}
```


![Gambar 25](images/gambar_25.png)


```promql
ALERTS{alertname="ContainerHighCPU"}
```


![Gambar 26](images/gambar_26.png)

Hentikan generator setelah evidence diperoleh:


![Gambar 27](images/gambar_27.png)


## Kotak Perintah F — Negative Test Target Down


![Gambar 28](images/gambar_28.png)

Setelah sedikitnya 75 detik, periksa:


```promql
up{job="node-exporter"}
```


![Gambar 29](images/gambar_29.png)


```promql
ALERTS{alertname="TargetDown",alertstate="firing"}
```


![Gambar 30](images/gambar_30.png)

Pulihkan target:


![Gambar 31](images/gambar_31.png)


## Kotak Perintah G — Integrasi Opsional Log Bab 6

Pastikan Bab 6 dan Bab 7 berjalan, lalu jalankan dari direktori Bab 7:


![Gambar 32](images/gambar_32.png)

Pada Grafana Explore, pilih datasource PostgreSQL Logs Bab 6 dan gunakan query:


![Gambar 33](images/gambar_33.png)


## Latihan Mandiri


### 1. Hitung estimasi penggunaan CPU host tanpa recording rule, lalu bandingkan hasil dan biaya query dengan recording rule.


![Gambar 34](images/gambar_34.png)


![Gambar 35](images/gambar_35.png)


![Gambar 36](images/gambar_36.png)

Berdasarkan pengujian, estimasi penggunaan CPU host tanpa Recording Rule sebesar 1,1938%, sedangkan dengan Recording Rule sebesar 1,2404%. Kedua hasil menunjukkan nilai yang relatif sama dengan sedikit perbedaan akibat waktu pengambilan sampel.

Penggunaan Recording Rule membuat query lebih sederhana karena Prometheus menyimpan hasil perhitungan CPU secara berkala. Metode ini berpotensi mengurangi beban komputasi ketika query digunakan berulang kali pada dashboard. Namun, Recording Rule juga membutuhkan penyimpanan time series tambahan.


### 2. Ubah interval scrape menjadi 5 detik dan 30 detik. Ukur dampak terhadap jumlah sampel serta kemampuan melihat spike singkat.


![Gambar 37](images/gambar_37.png)

5 detik


![Gambar 38](images/gambar_38.png)


![Gambar 39](images/gambar_39.png)


![Gambar 40](images/gambar_40.png)


![Gambar 41](images/gambar_41.png)


![Gambar 42](images/gambar_42.png)


![Gambar 43](images/gambar_43.png)


### 3. Buat alert filesystem tersisa di bawah 10 persen dan unit test menggunakan promtool.


![Gambar 44](images/gambar_44.png)


![Gambar 45](images/gambar_45.png)


![Gambar 46](images/gambar_46.png)


### 4. Identifikasi label cAdvisor dengan cardinality tertinggi. Jelaskan label mana yang layak dipertahankan atau dipindahkan ke log.


![Gambar 47](images/gambar_47.png)


![Gambar 48](images/gambar_48.png)


![Gambar 49](images/gambar_49.png)


![Gambar 50](images/gambar_50.png)

Berdasarkan hasil pengukuran menggunakan PromQL pada metrik `container_cpu_usage_seconds_total`, label `id` memiliki cardinality tertinggi dengan 38 nilai unik. Sementara itu, label `name`, `image`, dan `container_label_com_docker_compose_service` masing-masing memiliki 7 nilai unik. Label `id` memiliki cardinality lebih tinggi karena setiap container dapat memiliki identitas yang berbeda dan berubah ketika container dibuat ulang. Oleh karena itu, label `id` perlu dipertimbangkan untuk tidak digunakan pada metrik dengan retensi jangka panjang dan informasi detailnya dapat disimpan melalui sistem logging. Label `name`, `image`, dan `container_label_com_docker_compose_service` layak dipertahankan karena membantu proses identifikasi, pengelompokan, dan pemantauan penggunaan resource container.


### 5. Tambahkan panel network receive/transmit menggunakan rate(node_network_receive_bytes_total[5m]) dan rate(node_network_transmit_bytes_total[5m]).


### 6. Hubungkan kenaikan CPU container dengan log Bab 6 pada rentang waktu yang sama dan jelaskan apakah korelasi tersebut cukup untuk menyatakan sebab-akibat.


![Gambar 51](images/gambar_51.png)


![Gambar 52](images/gambar_52.png)

Berdasarkan hasil pengamatan, penggunaan CPU container dipantau melalui Grafana pada Bab 7, sedangkan aktivitas aplikasi diperoleh dari log Fluent Bit yang tersimpan pada PostgreSQL Bab 6. Hasil pengolahan log menunjukkan adanya 100 aktivitas retry pada service worker dengan severity ERROR. Aktivitas tersebut tercatat dalam beberapa periode waktu dengan jumlah tertinggi sebanyak 20 log per menit.

Penggunaan CPU container worker kemudian dibandingkan dengan aktivitas log pada rentang waktu yang sama untuk mengetahui apakah terdapat hubungan antara keduanya. Apabila kenaikan CPU terjadi bersamaan dengan aktivitas retry, hal tersebut menunjukkan adanya indikasi korelasi. Namun, korelasi belum cukup untuk menyatakan sebab-akibat karena penggunaan CPU juga dapat dipengaruhi oleh proses lain. Untuk membuktikan hubungan sebab-akibat, diperlukan pengujian terkontrol dengan membandingkan penggunaan CPU ketika aktivitas retry dijalankan dan ketika aktivitas tersebut tidak dijalankan.


### Rancang SLI dan SLO sederhana untuk service aplikasi; jelaskan mengapa CPU tidak dapat menjadi pengganti langsung untuk availability pengguna.

SLI (Service Level Indicator) merupakan indikator yang digunakan untuk mengukur kualitas layanan aplikasi, sedangkan SLO (Service Level Objective) merupakan target yang ingin dicapai dari indikator tersebut. Pada praktikum ini, rancangan SLI dan SLO untuk service aplikasi meliputi availability minimal 99% per bulan, request success rate minimal 99%, response time dengan 95% request dapat diselesaikan di bawah 500 ms, serta error rate maksimal 1%.

Penggunaan CPU tidak dapat dijadikan pengganti langsung untuk mengukur availability pengguna karena CPU hanya menunjukkan tingkat penggunaan sumber daya prosesor pada server atau container, bukan menunjukkan apakah aplikasi dapat diakses dan digunakan oleh pengguna. Sebagai contoh, penggunaan CPU yang rendah belum tentu berarti aplikasi berjalan normal karena service bisa mengalami error atau database tidak dapat diakses. Sebaliknya, penggunaan CPU yang tinggi belum tentu menyebabkan aplikasi tidak tersedia karena aplikasi masih dapat memberikan respons kepada pengguna.

Dengan demikian, CPU lebih tepat digunakan untuk memantau penggunaan resource server, sedangkan availability perlu diukur berdasarkan keberhasilan aplikasi dalam memberikan layanan kepada pengguna. Oleh karena itu, pengukuran kualitas layanan perlu memperhatikan beberapa indikator, seperti availability, response time, dan error rate, bukan hanya penggunaan CPU.

### Kesimpulan

Berdasarkan praktikum Workshop DevOps Bab 7, dapat disimpulkan bahwa penggunaan Prometheus dan Grafana dapat membantu melakukan monitoring resource serta kondisi layanan aplikasi secara terpusat. Melalui praktikum ini, berhasil dilakukan konfigurasi monitoring menggunakan Prometheus, Node Exporter, cAdvisor, dan Grafana, mulai dari validasi konfigurasi, pengumpulan metrik, pembuatan dashboard, hingga pengujian alert berdasarkan kondisi tertentu.

Pengujian menunjukkan bahwa Recording Rule dapat menyederhanakan proses query dan berpotensi mengurangi beban komputasi ketika metrik digunakan secara berulang. Perubahan scrape interval juga menunjukkan bahwa frekuensi pengambilan data memengaruhi jumlah sampel dan kemampuan sistem dalam menangkap lonjakan penggunaan resource. Selain itu, pembuatan alert FilesystemSpaceLow dan pengujian menggunakan promtool membantu memastikan aturan monitoring dapat berjalan sesuai kondisi yang ditentukan.

Praktikum ini juga memberikan pemahaman mengenai pentingnya pengelolaan cardinality pada metrik cAdvisor, khususnya penggunaan label id yang memiliki cardinality tertinggi sebanyak 38 nilai unik. Integrasi monitoring Bab 7 dengan centralized logging Bab 6 memungkinkan penggunaan resource container dibandingkan dengan aktivitas aplikasi pada rentang waktu yang sama. Hasil pengamatan menunjukkan adanya indikasi korelasi antara aktivitas retry pada worker dan penggunaan CPU, tetapi belum cukup untuk membuktikan hubungan sebab-akibat.

Dengan demikian, monitoring aplikasi tidak cukup hanya mengandalkan penggunaan CPU, tetapi juga perlu memperhatikan indikator kualitas layanan seperti availability, request success rate, response time, dan error rate. Penerapan SLI dan SLO memberikan acuan untuk mengevaluasi kualitas layanan berdasarkan pengalaman pengguna. Secara keseluruhan, praktikum ini memberikan pemahaman mengenai penerapan observability melalui kombinasi metrics, logging, alerting, dan dashboard untuk membantu mendeteksi permasalahan serta menjaga keandalan layanan aplikasi
