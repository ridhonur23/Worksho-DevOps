# Tugas Praktikum Workshop DevOps — Bab 4

**Dosen Pengampu:** Dr. Ferry Astika Saputra, ST, M.Sc  
**Disusun oleh:** Moch Ridho Nur Mahendra Putra (3126640063)  
**Program:** D4 - LJ Teknik Informatika  
**Program Studi:** D4 Teknik Informatika, Politeknik Elektronika Negeri Surabaya  
**Tahun:** 2026

![Logo PENS](assets/logo-pens.png)

---

## Implementasi Web Service Container, Apache, Nginx, Reverse Proxy, dan TLS

Praktikum Bab 4 membangun layanan web berbasis container dengan Nginx sebagai reverse proxy dan pintu masuk utama. Request halaman web diteruskan ke Apache, sedangkan request API dengan path `/api/` diteruskan ke Flask. Koneksi dari client diamankan menggunakan HTTPS/TLS.


### Direktori Kerja

![Direktori kerja proyek](assets/bab04-evidence-01.png)

### Sertifikat TLS Laboratorium

![Pembuatan sertifikat TLS laboratorium](assets/bab04-evidence-02.png)

### File `compose.yaml`

![Konfigurasi Docker Compose](assets/bab04-evidence-03.png)

### File `nginx/conf/default.conf`

![Konfigurasi Nginx sebagai reverse proxy](assets/bab04-evidence-04.png)

### File `apache/sites/index.html`

![Halaman HTML Apache](assets/bab04-evidence-05.png)

### File `app/requirements.txt`

![Dependency aplikasi Flask](assets/bab04-evidence-06.png)

### File `app/app.py`

![Implementasi endpoint Flask dan health check](assets/bab04-evidence-07.png)

### File `app/Dockerfile`

![Dockerfile untuk Flask](assets/bab04-evidence-08.png)

### Validasi

![Bukti praktikum Bab 4](assets/bab04-evidence-09.png)

![Validasi struktur file dan konfigurasi Compose](assets/bab04-evidence-10.png)

![Validasi struktur file dan konfigurasi Compose](assets/bab04-evidence-11.png)

### Build dan Menjalankan Stack

![Build dan menjalankan seluruh service](assets/bab04-evidence-12.png)

![Bukti praktikum Bab 4](assets/bab04-evidence-13.png)

### Pengujian Cepat

**HTTP harus redirect ke HTTPS**

![Pengujian redirect HTTP ke HTTPS dan tampilan halaman](assets/bab04-evidence-14.png)

![Pengujian redirect HTTP ke HTTPS dan tampilan halaman](assets/bab04-evidence-15.png)

**Halaman Apache melalui Nginx**

![Pengujian halaman Apache melalui Nginx](assets/bab04-evidence-16.png)

**Flask API melalui Nginx**

![Pengujian Flask API melalui Nginx](assets/bab04-evidence-17.png)

**Health endpoint Flask**

![Pengujian health endpoint Flask](assets/bab04-evidence-18.png)

**Informasi TLS**

![Pemeriksaan informasi TLS](assets/bab04-evidence-19.png)

### Pemeriksaan Isolasi

![Pemeriksaan isolasi jaringan dan published port](assets/bab04-evidence-20.png)

![Pemeriksaan detail network Docker](assets/bab04-evidence-21.png)

![Pengujian akses internal ke Apache dan Flask](assets/bab04-evidence-22.png)

### Log

![Pemeriksaan log service](assets/bab04-evidence-23.png)

![Pemeriksaan error log Nginx](assets/bab04-evidence-24.png)

### Checklist PASS

- [x] docker compose config tidak menghasilkan galat.
- [x] flask-app berstatus healthy.
- [x] HTTP port 8080 menghasilkan redirect 301.
- [x] HTTPS port 8443 menampilkan halaman Apache.
- [x] /api/ menghasilkan JSON Flask.
- [x] TLS 1.2 atau TLS 1.3 berhasil dinegosiasikan.
- [x] Apache dan Flask tidak memiliki published port.
- [x] Request tercatat pada access log Nginx.
![Peta konsep praktikum Bab 4](assets/bab04-evidence-25.png)

## Penjelasan Peta Konsep

### Web Service Container

- Sistem menggunakan container untuk menjalankan Apache dan Nginx sebagai web server.

- Container membuat konfigurasi lebih portabel dan mudah dijalankan kembali.

### Web Service sebagai Boundary Aplikasi

- Client berkomunikasi dengan Nginx sebagai reverse proxy.

- Nginx menjadi titik masuk utama sebelum request diteruskan ke service internal.

- Backend seperti Apache dan Flask berada pada network privat sehingga tidak langsung diakses dari host.

### HTTP, Routing, dan Header

- Nginx menerima request dari client dan menentukan tujuan berdasarkan routing.

- Request website diarahkan ke Apache.

- Request dengan path /api/ diarahkan ke Flask backend.

- Header seperti Host, X-Forwarded-For, dan X-Forwarded-Proto diteruskan ke backend.

### TLS dan Sertifikat

- Jika menggunakan HTTPS, koneksi dari client terlebih dahulu diamankan menggunakan TLS.

- TLS dapat dihentikan pada Nginx (TLS termination).

- Pada praktikum digunakan self-signed certificate, sedangkan produksi menggunakan CA terpercaya.

### Backend Memproses Request

- Setelah routing dilakukan, request diteruskan melalui network internal.

- Apache menangani halaman atau file web.

- Flask menangani endpoint API dan logika backend.

- Setelah diproses, response dikirim kembali ke Nginx.

### Availability dan Failure Mode

- Sistem memeriksa kondisi service menggunakan health check.

- Liveness memastikan service masih hidup.

- Readiness memastikan service sudah siap menerima trafik.

- Timeout dan error backend harus ditangani agar sistem tetap terkendali.

### Logging

- Nginx dan Apache mencatat aktivitas melalui access log dan error log.

- Log disimpan melalui bind mount agar dapat diperiksa dari host.

- Log digunakan untuk troubleshooting, monitoring, dan evidence praktikum.

### Tata Kelola Perubahan

- Konfigurasi Nginx, Apache, TLS, dan routing diperlakukan sebagai kode.

- Setiap perubahan dilakukan melalui review, pengujian, versioning, dan regression test.

- Jika terjadi masalah, konfigurasi dapat dilakukan rollback.

## Troubleshooting dan Analisis Hasil

| **Gejala** | **Penyebab yang mungkin** | **Tindakan korektif** |
| --- | --- | --- |
| Gate berbeda antara lokal dan pipeline | Versi tool, input efektif, atau konfigurasi tidak sama | Pin versi; simpan konfigurasi efektif dan identitas artefak. |
| Service sehat tetapi security gate gagal | Healthcheck hanya memeriksa availability | Tinjau policy, scan, identity, signature, dan evidence secara terpisah. |
| Evidence tidak dapat ditelusuri | Commit, digest, waktu, atau owner tidak dicatat | Gunakan manifest evidence dan metadata yang konsisten. |
| Deployment gagal dipulihkan | Rollback, backup, atau credential rotation belum diuji | Lakukan recovery exercise dan dokumentasikan hasilnya. |

## Evaluasi dan Latihan Mandiri

### 1. Mengapa reverse proxy tidak seharusnya menjalankan semua logic aplikasi?

Reverse proxy sebaiknya bertanggung jawab menerima request dari client, melakukan routing, meneruskan request ke backend, serta menangani kebutuhan komunikasi seperti TLS termination dan HTTP header. Logic aplikasi sebaiknya tetap berada pada backend agar setiap komponen memiliki tanggung jawab yang jelas. Pada praktikum ini, Nginx bertindak sebagai reverse proxy, Apache menangani halaman web, sedangkan Flask menangani layanan API. Pemisahan tersebut membuat sistem lebih mudah dikelola, dikembangkan, diuji, dan dipelihara. Selain itu, perubahan pada logic aplikasi tidak harus selalu diikuti perubahan konfigurasi reverse proxy.

### 2. Apa perbedaan TLS termination dan end-to-end TLS?

TLS termination adalah mekanisme ketika koneksi HTTPS dari client dihentikan pada reverse proxy, yaitu Nginx. Nginx melakukan proses dekripsi request sebelum meneruskannya ke backend melalui jaringan internal Docker. Sementara itu, end-to-end TLS merupakan mekanisme ketika komunikasi tetap dienkripsi menggunakan TLS dari client hingga service tujuan, sehingga komunikasi antar-komponen juga terlindungi menggunakan enkripsi.

Pada praktikum ini digunakan TLS termination pada Nginx dengan sertifikat self-signed untuk mengamankan koneksi dari client. Untuk lingkungan production, end-to-end TLS dapat dipertimbangkan apabila komunikasi antarservice melewati jaringan yang tidak sepenuhnya dipercaya atau membutuhkan perlindungan tambahan.

### 3. Bagaimana cara mengisolasi backend agar tidak langsung diakses dari host?

Backend dapat diisolasi dengan menggunakan Docker network dan tidak memberikan konfigurasi `ports` atau published port pada container backend. Pada praktikum ini, Apache dan Flask ditempatkan dalam jaringan Docker `web-net`, sedangkan Nginx menjadi satu-satunya service yang memiliki published port ke host, yaitu port 8080 untuk HTTP dan 8443 untuk HTTPS.

Dengan konfigurasi tersebut, client hanya dapat mengakses aplikasi melalui Nginx. Request selanjutnya diteruskan ke Apache atau Flask menggunakan nama service Docker melalui jaringan internal. Cara ini mengurangi permukaan serangan karena backend tidak diekspos secara langsung melalui port host.

### 4. Apa konsekuensi menyimpan private key TLS di bind mount?

Menyimpan private key TLS melalui bind mount memiliki risiko keamanan apabila file tersebut dapat dibaca atau diakses oleh pengguna maupun proses yang tidak berwenang. Jika private key bocor, pihak lain berpotensi menggunakannya untuk menyamar sebagai server atau menyalahgunakan identitas sertifikat tersebut.

Bind mount menghubungkan file pada host secara langsung dengan container, sehingga kesalahan pengaturan permission dapat meningkatkan risiko kebocoran. Oleh karena itu, private key perlu dilindungi menggunakan permission yang ketat, tidak dimasukkan ke repository GitHub publik, serta disimpan menggunakan mekanisme pengelolaan secret yang lebih aman untuk lingkungan production.

### 5. Bandingkan log Nginx dan log Apache dari sisi format dan kegunaan debugging.

Log Nginx umumnya terdiri dari access log dan error log. Access log mencatat aktivitas request yang diterima, seperti alamat client, waktu akses, HTTP method, URI, status code, dan informasi respons. Error log mencatat kesalahan atau peringatan yang terjadi pada Nginx, misalnya kegagalan koneksi ke backend atau kesalahan konfigurasi.

Apache juga memiliki access log dan error log. Access log digunakan untuk mencatat permintaan yang diterima oleh web server Apache, sedangkan error log digunakan untuk mengetahui kesalahan saat memproses request, menjalankan konfigurasi, atau mengakses resource web.

Dalam praktikum ini, log Nginx berguna untuk memeriksa request yang masuk melalui reverse proxy, sedangkan log Apache membantu menganalisis proses pelayanan halaman web di backend. Dengan membandingkan kedua log tersebut, administrator dapat menelusuri alur request dan mengidentifikasi apakah masalah terjadi pada reverse proxy atau pada web server backend.

---

## Format Laporan Praktikum

Laporan Bab 4 dikumpulkan dalam format PDF dengan ketentuan maksimal 5 halaman. Isi laporan harus menunjukkan bukti eksekusi, analisis hasil pengujian, serta refleksi keamanan dan operasional.

### Bukti minimum

- Screenshot `docker compose ps` atau `docker ps` yang menunjukkan service berjalan.
- Screenshot hasil `curl` atau browser yang membuktikan redirect HTTP ke HTTPS dan halaman Apache dapat diakses.
- Screenshot hasil pengujian endpoint API Flask dan health endpoint melalui Nginx.
- Screenshot informasi TLS menggunakan `openssl s_client`.
- Cuplikan log Nginx atau Apache yang membuktikan aktivitas layanan dan membantu proses diagnosis.

### Analisis masalah dan cara diagnosis

Salah satu masalah yang ditemukan pada saat menjalankan praktikum adalah munculnya peringatan Apache `AH00558: Could not reliably determine the server's fully qualified domain name`. Peringatan tersebut menunjukkan bahwa Apache belum memiliki konfigurasi `ServerName` secara eksplisit sehingga menggunakan hostname atau alamat IP container sebagai identitas server.

Diagnosis dilakukan dengan memeriksa log menggunakan perintah `docker compose logs apache-web`. Dari hasil pemeriksaan ditemukan pesan peringatan tersebut. Untuk mengatasinya, konfigurasi Apache dapat ditambahkan dengan direktif `ServerName localhost`, kemudian container dijalankan kembali dan log diperiksa untuk memastikan peringatan sudah tidak muncul.

Masalah tersebut merupakan peringatan konfigurasi, bukan bukti bahwa Apache gagal berjalan. Pada hasil praktikum, halaman Apache tetap berhasil diakses melalui Nginx dengan respons HTTP `200 OK`.

### Risiko keamanan dan operasional

- **Sertifikat TLS self-signed:** Browser tidak dapat memverifikasi sertifikat melalui CA terpercaya sehingga menampilkan peringatan keamanan. Sertifikat ini sesuai untuk lingkungan laboratorium, tetapi tidak ideal untuk layanan produksi.
- **Kebocoran private key:** File `lab.key` yang disimpan melalui bind mount berisiko diakses pihak yang tidak berwenang apabila permission tidak dibatasi.
- **Kesalahan konfigurasi reverse proxy:** Kesalahan routing atau HTTP header dapat menyebabkan request diteruskan ke backend yang tidak sesuai atau informasi client tidak tercatat dengan benar.
- **Kegagalan backend:** Apabila Apache atau Flask berhenti, Nginx dapat mengembalikan respons `502 Bad Gateway` atau gagal melayani request.
- **Ketergantungan pada Nginx:** Nginx menjadi satu-satunya pintu masuk aplikasi sehingga apabila container tersebut mengalami gangguan, layanan web dan API tidak dapat diakses melalui jalur tersebut.
- **Pengelolaan log:** Log yang tidak dipantau atau tidak memiliki kebijakan rotasi dapat menyulitkan troubleshooting dan menghabiskan kapasitas penyimpanan.

### Rekomendasi perbaikan untuk production-like environment

1. Menggunakan sertifikat TLS dari Certificate Authority (CA) terpercaya agar identitas server dapat diverifikasi oleh client.
2. Menyimpan private key menggunakan secret management dan membatasi hak akses file berdasarkan prinsip least privilege.
3. Mempertahankan isolasi backend menggunakan Docker Network serta memastikan hanya reverse proxy yang memiliki published port.
4. Menambahkan health check pada setiap service yang membutuhkan pemeriksaan kesiapan, bukan hanya pemeriksaan bahwa container sedang berjalan.
5. Menerapkan monitoring, log rotation, dan pengumpulan log terpusat agar aktivitas serta kesalahan service dapat ditelusuri.
6. Melakukan backup konfigurasi, version control, pengujian sebelum deployment, dan menyiapkan prosedur rollback apabila terjadi kegagalan.
7. Mempertimbangkan penggunaan lebih dari satu instance reverse proxy apabila kebutuhan availability meningkat.

### Refleksi keamanan dan operasional

Melalui praktikum ini, saya memahami bahwa menjalankan aplikasi menggunakan Docker tidak hanya berfokus pada keberhasilan container berjalan, tetapi juga harus memperhatikan keamanan komunikasi, pembatasan akses, pengelolaan konfigurasi, dan ketersediaan layanan.

Penggunaan Nginx sebagai reverse proxy memberikan batas akses yang lebih terstruktur karena client tidak berkomunikasi langsung dengan Apache dan Flask. Penerapan HTTPS juga membantu melindungi komunikasi antara client dan server. Namun, penggunaan sertifikat self-signed dan penyimpanan private key melalui bind mount masih memiliki keterbatasan keamanan sehingga perlu diperbaiki apabila sistem diterapkan pada lingkungan produksi.

Dari sisi operasional, pemeriksaan status container, health check, serta analisis access log dan error log sangat membantu dalam mengetahui kondisi layanan dan menemukan sumber masalah. Saya juga memahami bahwa status container yang berjalan belum tentu menjamin seluruh fungsi aplikasi berjalan dengan baik. Oleh karena itu, pengujian perlu mencakup konektivitas, routing, endpoint API, TLS, dan isolasi jaringan.

Secara keseluruhan, praktikum ini memberikan pemahaman bahwa aspek keamanan dan operasional harus diterapkan sejak tahap perancangan hingga deployment agar sistem lebih mudah dikelola, dapat ditelusuri ketika terjadi gangguan, dan lebih siap dikembangkan menuju lingkungan production-like.

## Kesimpulan

Praktikum Bab 4 menunjukkan bahwa Nginx dapat digunakan sebagai reverse proxy dan satu-satunya pintu masuk dari host menuju layanan internal. Request halaman web diteruskan ke Apache, sedangkan request API diteruskan ke Flask melalui jaringan Docker internal. Pengujian HTTP ke port 8080 membuktikan redirect menuju HTTPS pada port 8443, sementara pengujian endpoint API dan health check menunjukkan Flask dapat diakses melalui Nginx. Negosiasi TLS 1.2 atau TLS 1.3 serta pemeriksaan network membuktikan bahwa komunikasi client diamankan dan backend tidak perlu memiliki published port sendiri. Log Nginx dan service backend juga menjadi bukti penting untuk penelusuran aktivitas dan troubleshooting. Untuk penerapan production-like, sertifikat self-signed perlu diganti dengan sertifikat dari CA terpercaya, private key harus dilindungi dengan pengelolaan secret yang lebih aman, dan konfigurasi perlu diuji serta dikelola melalui versioning, review, monitoring, dan prosedur rollback.

---

---
