# TUGAS PRAKTIKUM WORKSHOP DEVOPS — BAB 7

* **Dosen Pengampu:** Dr. Ferry Astika Saputra, ST, M.Sc
* **Disusun Oleh:** Moch Ridho Nur Mahendra Putra (3126640063)
* **Program Studi:** D4 - LJ Teknik Informatika, Politeknik Elektronika Negeri Surabaya (2026)

![Logo PENS](images/img_01_hal01.png)

---

## Bagian 1: Konfigurasi Stack & Validasi

### Kotak Script 1 — File `.env.example`
![Screenshot .env.example](images/img_02_hal02.png)

**Aktifkan konfigurasi lokal:**
![Screenshot aktivasi .env](images/img_03_hal02.png)

### Kotak Script 2 — File `.gitignore`
![Screenshot .gitignore](images/img_04_hal02.png)

### Kotak Script 3 — File `compose.yaml`
![Screenshot compose.yaml](images/img_05_hal02.png)

### Kotak Script 4 — File `prometheus/prometheus.yml`
![Screenshot prometheus.yml](images/img_06_hal03.png)

### Kotak Script 5 — File `prometheus/rules/recording-rules.yml`
![Screenshot recording-rules.yml](images/img_07_hal03.png)

### Kotak Script 6 — File `prometheus/rules/alert-rules.yml`
![Screenshot alert-rules.yml](images/img_08_hal04.png)

### Kotak Script 7 — File `prometheus/tests/rules.test.yml`
![Screenshot rules.test.yml](images/img_09_hal04.png)

### Kotak Script 8 — File `grafana/provisioning/datasources/datasources.yml`
![Screenshot datasources.yml](images/img_10_hal05.png)

### Kotak Script 9 — File `grafana/provisioning/dashboards/provider.yml`
![Screenshot provider.yml](images/img_11_hal05.png)

### Kotak Script 10 — File `grafana/dashboards/bab-7-overview.json`
![Screenshot bab-7-overview.json](images/img_12_hal06.png)

### Kotak Script 11 — File `scripts/verify-stack.sh`
![Screenshot verify-stack.sh](images/img_13_hal07.png)

### Kotak Script 12 — File `scripts/connect-bab6.sh`
![Screenshot connect-bab6.sh](images/img_14_hal08.png)

### Kotak Perintah B — Memberi Izin dan Memvalidasi Konfigurasi
![Screenshot chmod dan validasi script](images/img_15_hal08.png)

**Validasi JSON dashboard:**
![Screenshot validasi JSON dashboard](images/img_16_hal08.png)

**Validasi konfigurasi dan rule Prometheus sebelum stack dinyalakan:**
![Screenshot validasi promtool](images/img_17_hal09.png)

### Kotak Perintah C — Menjalankan Stack Monitoring
![Screenshot menjalankan stack monitoring](images/img_18_hal09.png)

---

## Bagian 2: Query PromQL & Pengujian Alert

### Kotak Perintah D — Query PromQL Dasar

* **`up`**
  ![Screenshot query up](images/img_19_hal10.png)

* **`instance:node_cpu_utilisation:ratio_rate5m * 100`**
  ![Screenshot query CPU](images/img_20_hal10.png)

* **`instance:node_memory_utilisation:ratio * 100`**
  ![Screenshot query Memory](images/img_21_hal10.jpg)

* **`topk(5, container:cpu_usage_cores:rate1m)`**
  ![Screenshot query topk CPU](images/img_22_hal11.png)

* **`topk(5, container:memory_working_set_bytes:sum)`**
  ![Screenshot query topk Memory](images/img_23_hal11.png)

### Kotak Perintah E — Menguji Beban Container

**Jalankan generator dengan batas setengah core CPU:**
![Screenshot menjalankan load-generator](images/img_24_hal12.png)

**Amati query berikut selama sedikitnya dua menit:**
```promql
container:cpu_usage_cores:rate1m{name=~".*load-generator.*"}
```
![Screenshot monitoring load-generator](images/img_25_hal12.png)

**Cek status alert:**
```promql
ALERTS{alertname="ContainerHighCPU"}
```
![Screenshot alert ContainerHighCPU](images/img_26_hal13.png)

**Hentikan generator setelah evidence diperoleh:**
![Screenshot menghentikan load-generator](images/img_27_hal13.png)

### Kotak Perintah F — Negative Test Target Down

![Screenshot stop node-exporter](images/img_28_hal13.png)

**Setelah sedikitnya 75 detik, periksa:**
```promql
up{job="node-exporter"}
```
![Screenshot up node-exporter](images/img_29_hal14.png)

```promql
ALERTS{alertname="TargetDown",alertstate="firing"}
```
![Screenshot alert TargetDown](images/img_30_hal14.png)

**Pulihkan target:**
![Screenshot start node-exporter](images/img_31_hal15.png)

### Kotak Perintah G — Integrasi Opsional Log Bab 6

**Pastikan Bab 6 dan Bab 7 berjalan, lalu jalankan dari direktori Bab 7:**
![Screenshot menjalankan connect-bab6.sh](images/img_32_hal15.png)

**Pada Grafana Explore, pilih datasource `PostgreSQL Logs Bab 6` dan gunakan query:**
![Screenshot query PostgreSQL Logs Bab 6](images/img_33_hal15.png)

---

## Bagian 3: Latihan Mandiri

### 1. Perbandingan Estimasi Penggunaan CPU Host Tanpa dan Dengan Recording Rule
* **Tanpa Recording Rule:**
  ![Screenshot tanpa recording rule](images/img_34_hal16.png)
* **Dengan Recording Rule:**
  ![Screenshot definisi recording rule](images/img_35_hal16.png)
  ![Screenshot hasil recording rule](images/img_36_hal17.png)

**Analisis:**
Berdasarkan pengujian, estimasi penggunaan CPU host tanpa *Recording Rule* sebesar **1,1938%**, sedangkan dengan *Recording Rule* sebesar **1,2404%**. Kedua hasil menunjukkan nilai yang relatif sama dengan sedikit perbedaan akibat waktu pengambilan sampel.

Penggunaan *Recording Rule* membuat query lebih sederhana karena Prometheus menyimpan hasil perhitungan CPU secara berkala. Metode ini berpotensi mengurangi beban komputasi ketika query digunakan berulang kali pada dashboard. Namun, *Recording Rule* juga membutuhkan penyimpanan *time series* tambahan.

---

### 2. Dampak Perubahan Interval Scrape (5 Detik vs 30 Detik)
* **Interval 5 detik:**
  ![Screenshot config 5s](images/img_37_hal17.png)
  ![Screenshot hasil 5s](images/img_38_hal18.png)
* **Interval 30 detik:**
  ![Screenshot config 30s](images/img_39_hal19.png)
  ![Screenshot hasil 30s](images/img_40_hal19.png)
* **Perbandingan Spike:**
  ![Screenshot perbandingan 1](images/img_41_hal20.png)
  ![Screenshot perbandingan 2](images/img_42_hal20.png)
  ![Screenshot perbandingan 3](images/img_43_hal20.png)

---

### 3. Alert Filesystem Tersisa di Bawah 10 Persen dan Unit Test `promtool`
![Screenshot alert filesystem](images/img_44_hal21.png)
![Screenshot unit test file](images/img_45_hal21.png)
![Screenshot hasil promtool test](images/img_46_hal21.png)

---

### 4. Identifikasi Label cAdvisor dengan Cardinality Tertinggi
* **Label `id`:**
  ![Screenshot cardinality id](images/img_47_hal22.png)
* **Label `name`:**
  ![Screenshot cardinality name](images/img_48_hal22.png)
* **Label `image`:**
  ![Screenshot cardinality image](images/img_49_hal23.png)
* **Label `container_label_com_docker_compose_service`:**
  ![Screenshot cardinality service](images/img_50_hal23.png)

**Analisis:**
Berdasarkan hasil pengukuran menggunakan PromQL pada metrik `container_cpu_usage_seconds_total`, label `id` memiliki *cardinality* tertinggi dengan **38 nilai unik**. Sementara itu, label `name`, `image`, dan `container_label_com_docker_compose_service` masing-masing memiliki **7 nilai unik**.

Label `id` memiliki *cardinality* lebih tinggi karena setiap container dapat memiliki identitas yang berbeda dan berubah ketika container dibuat ulang. Oleh karena itu, label `id` perlu dipertimbangkan untuk tidak digunakan pada metrik dengan retensi jangka panjang dan informasi detailnya dapat disimpan melalui sistem *logging*. Sebaliknya, label `name`, `image`, dan `container_label_com_docker_compose_service` layak dipertahankan karena membantu proses identifikasi, pengelompokan, dan pemantauan penggunaan *resource* container.

---

### 5. Panel Network Receive/Transmit
Menggunakan query:
```promql
rate(node_network_receive_bytes_total[5m])
rate(node_network_transmit_bytes_total[5m])
```
![Screenshot panel network](images/img_51_hal24.png)

---

### 6. Korelasi Kenaikan CPU Container dengan Log Bab 6
![Screenshot korelasi CPU dan Log](images/img_52_hal25.png)

**Analisis:**
Berdasarkan hasil pengamatan, penggunaan CPU container dipantau melalui Grafana pada Bab 7, sedangkan aktivitas aplikasi diperoleh dari log Fluent Bit yang tersimpan pada PostgreSQL Bab 6. Hasil pengolahan log menunjukkan adanya **100 aktivitas retry** pada service `worker` dengan severity `ERROR`. Aktivitas tersebut tercatat dalam beberapa periode waktu dengan jumlah tertinggi sebanyak **20 log per menit**.

Penggunaan CPU container worker kemudian dibandingkan dengan aktivitas log pada rentang waktu yang sama untuk mengetahui apakah terdapat hubungan antara keduanya. Apabila kenaikan CPU terjadi bersamaan dengan aktivitas retry, hal tersebut menunjukkan adanya indikasi **korelasi**. Namun, korelasi belum cukup untuk menyatakan **sebab-akibat** karena penggunaan CPU juga dapat dipengaruhi oleh proses lain. Untuk membuktikan hubungan sebab-akibat, diperlukan pengujian terkontrol dengan membandingkan penggunaan CPU ketika aktivitas retry dijalankan dan ketika aktivitas tersebut tidak dijalankan.

---

### 7. Rancangan SLI & SLO Serta Alasan CPU Tidak Menggantikan Availability
* **SLI (Service Level Indicator):** Indikator yang digunakan untuk mengukur kualitas layanan aplikasi.
* **SLO (Service Level Objective):** Target yang ingin dicapai dari indikator tersebut.

Pada praktikum ini, rancangan SLI dan SLO untuk service aplikasi meliputi:
* **Availability:** Minimal **99%** per bulan.
* **Request Success Rate:** Minimal **99%**.
* **Response Time:** **95%** request dapat diselesaikan di bawah **500 ms**.
* **Error Rate:** Maksimal **1%**.

**Mengapa CPU tidak dapat menjadi pengganti langsung untuk availability pengguna?**
Penggunaan CPU hanya menunjukkan tingkat penggunaan sumber daya prosesor pada server atau container, bukan menunjukkan apakah aplikasi dapat diakses dan digunakan oleh pengguna. Sebagai contoh, penggunaan CPU yang rendah belum tentu berarti aplikasi berjalan normal karena service bisa mengalami *error* atau database tidak dapat diakses. Sebaliknya, penggunaan CPU yang tinggi belum tentu menyebabkan aplikasi tidak tersedia karena aplikasi masih dapat memberikan respons kepada pengguna.

Dengan demikian, CPU lebih tepat digunakan untuk memantau penggunaan *resource* server, sedangkan *availability* perlu diukur berdasarkan keberhasilan aplikasi dalam memberikan layanan kepada pengguna dengan memperhatikan indikator seperti *availability*, *response time*, dan *error rate*.
