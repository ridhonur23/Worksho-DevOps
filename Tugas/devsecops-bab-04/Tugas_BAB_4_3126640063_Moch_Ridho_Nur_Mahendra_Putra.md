# TUGAS PRAKTIKUM WORKSHOP DEVOPS — BAB 4
**Web Service Container: Apache, Nginx, Reverse Proxy, dan TLS**

![Logo PENS](images/gambar_01.png)

* **Dosen Pengampu:** Dr. Ferry Astika Saputra, ST, M.Sc
* **Disusun Oleh:** Moch Ridho Nur Mahendra Putra (`3126640063`)
* **Program Studi:** D4 - LJ Teknik Informatika, Politeknik Elektronika Negeri Surabaya (2026)

---

## 1. Direktori Kerja & Sertifikat TLS Laboratorium

Menyiapkan struktur direktori kerja untuk proyek Bab 4 (`apache/sites`, `nginx/conf`, `certs`, `logs/nginx`, dan `app`) serta membuat sertifikat TLS *self-signed* menggunakan OpenSSL untuk simulasi HTTPS pada `localhost`.

![Direktori Kerja](images/gambar_02.png)

![Sertifikat TLS Laboratorium](images/gambar_03.png)

---

## 2. Konfigurasi Stack & Layanan

### File `compose.yaml`
Konfigurasi orkestrasi tiga layanan utama (`proxy`, `apache-web`, dan `flask-app`) yang terhubung dalam jaringan internal `web-net`. Port publik hanya dibuka pada layanan `proxy` (`127.0.0.1:8080:80` dan `127.0.0.1:8443:443`).

![File compose.yaml](images/gambar_04.png)

### File `nginx/conf/default.conf`
Konfigurasi Nginx sebagai *reverse proxy* yang mengalihkan lalu lintas HTTP (port 80) ke HTTPS (port 443) dengan kode status `301`, melakukan terminasi TLS (TLSv1.2 & TLSv1.3), menyisipkan header keamanan (`X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`), serta meneruskan permintaan `/` ke `apache_backend` dan `/api/` ke `flask_backend`.

![File nginx/conf/default.conf](images/gambar_05.png)

### File `apache/sites/index.html` & `app/requirements.txt`
Halaman statis HTML yang dilayani oleh container Apache serta daftar dependensi Python (`Flask==3.1.2` dan `gunicorn==23.0.0`) untuk layanan API.

![File apache/sites/index.html](images/gambar_06.png)

![File app/requirements.txt](images/gambar_07.png)

### File `app/app.py` & `app/Dockerfile`
Aplikasi web Flask dengan endpoint utama `/` dan `/health`, serta `Dockerfile` berbasis `python:3.12-slim` yang menjalankan Gunicorn sebagai pengguna non-root (`appuser`).

![File app/app.py](images/gambar_08.png)

![File app/Dockerfile](images/gambar_09.png)

---

## 3. Validasi, Build, dan Menjalankan Stack

Memeriksa struktur berkas proyek dan memvalidasi sintaks konfigurasi `compose.yaml` sebelum membangun image dan menjalankan seluruh container.

![Validasi Struktur Berkas](images/gambar_10.png)

![Validasi Docker Compose Config](images/gambar_11.png)

![Daftar Layanan Docker Compose](images/gambar_12.png)

Membangun image `bab-4-flask-app` dan menjalankan stack menggunakan `docker compose up -d --build`, lalu memeriksa status container serta log awal masing-masing layanan.

![Build dan Menjalankan Stack](images/gambar_13.png)

![Status Container dan Log Awal](images/gambar_14.png)

---

## 4. Pengujian Fungsional & Keamanan TLS

1. **Redirect HTTP ke HTTPS:** Memastikan akses ke `http://localhost:8080/` mengembalikan respons `301 Moved Permanently` menuju `https://localhost:8443/`.

![Pengujian Redirect HTTP](images/gambar_15.png)

2. **Akses Web Apache via Reverse Proxy (Browser & CLI):** Memastikan halaman utama dilayani melalui HTTPS pada port `8443` dengan header keamanan aktif.

![Tampilan Browser HTTPS](images/gambar_16.png)

![Pengujian Curl Halaman Apache](images/gambar_17.png)

3. **Akses Endpoint Flask API & Health Check:** Memastikan rute `/api/` dan `/api/health` diteruskan dengan benar ke backend Flask beserta header `X-Forwarded-Proto: https`.

![Pengujian Endpoint Flask API](images/gambar_18.png)

![Pengujian Health Endpoint Flask](images/gambar_19.png)

4. **Verifikasi Koneksi TLS:** Memeriksa negosiasi protokol TLSv1.3 dan informasi sertifikat menggunakan `openssl s_client`.

![Verifikasi TLS dengan OpenSSL](images/gambar_20.png)

---

## 5. Pemeriksaan Isolasi Jaringan & Log

Memastikan container backend (`apache-web` dan `flask-app`) berada di jaringan privat `bab-4_web-net` tanpa port yang dipublikasikan langsung ke host, serta hanya dapat diakses secara internal melalui container `proxy`.

![Status Port Container](images/gambar_21.png)

![Inspeksi Jaringan Docker](images/gambar_22.png)

![Uji Koneksi Internal dari Proxy](images/gambar_23.png)

Memeriksa catatan log pada setiap container serta file `access.log` dan `error.log` Nginx yang tersimpan melalui *bind mount* di direktori host `logs/nginx/`.

![Log Container dan Nginx Access Log](images/gambar_24.png)

![Nginx Error Log](images/gambar_25.png)

---

## 6. Checklist Verifikasi & Peta Konsep

### Checklist Hasil Pengujian (`PASS`)
* `docker compose config` tidak menghasilkan galat. ✅
* `flask-app` berstatus `healthy`. ✅
* HTTP port `8080` menghasilkan redirect `301`. ✅
* HTTPS port `8443` menampilkan halaman Apache. ✅
* `/api/` menghasilkan respons JSON Flask. ✅
* TLS 1.2 atau TLS 1.3 berhasil dinegosiasikan. ✅
* Apache dan Flask tidak memiliki *published port* ke host. ✅
* Request tercatat pada *access log* Nginx. ✅

### Peta Konsep Bab 4
![Peta Konsep Bab 4](images/gambar_26.jpg)

---

## 7. Kesimpulan

Berdasarkan praktikum Bab 4 yang telah dilaksanakan, arsitektur *web service container* menggunakan Nginx sebagai *reverse proxy* yang meneruskan permintaan ke layanan internal Apache (`httpd`) dan Flask API di dalam jaringan privat Docker (`web-net`) berhasil dibangun serta diverifikasi. Pengujian fungsional dan keamanan menunjukkan bahwa akses HTTP melalui port `8080` berhasil diarahkan (*redirect* 301) ke HTTPS port `8443` dengan negosiasi protokol TLSv1.3 menggunakan *self-signed certificate*, pengiriman header keamanan serta `X-Forwarded-*` berjalan sesuai konfigurasi, dan layanan *backend* tetap terisolasi tanpa *published port* langsung ke *host*. Selain itu, penerapan *health check* pada container aplikasi, pencatatan *access log* maupun *error log* melalui *bind mount*, serta pengelolaan konfigurasi infrastruktur sebagai kode menegaskan pentingnya pemisahan batas akses (*boundary*), pengamanan sertifikat, dan tata kelola perubahan dalam operasional layanan web berbasis container.
