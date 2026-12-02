# Tugas Praktikum Workshop DevOps — Bab 2

**Dosen Pengampu:** Dr. Ferry Astika Saputra, ST, M.Sc  
**Disusun oleh:** Moch Ridho Nur Mahendra Putra (3126640063)  
**Program:** D4 - LJ Teknik Informatika  
**Program Studi:** D4 Teknik Informatika, Politeknik Elektronika Negeri Surabaya  
**Tahun:** 2026

![Logo PENS](assets/logo-pens.png)

> Referensi struktur Markdown: [DevSecOps — Bab 2](https://github.com/ferryas-pens/devsecops/blob/main/bab-02.md).

---

## Instalasi Docker Engine Ubuntu

1. sudo apt update Memperbarui daftar direktori paket aplikasi dari server repositori Ubuntu agar mendapatkan versi terbaru.

2. sudo apt install -y ca-certificates curl gnupg lsb-release Menginstal tools pendukung untuk mengunduh file (curl), mengelola kunci enkripsi (gnupg), sertifikat keamanan (ca-certificates), dan mengecek versi OS (lsb- release).

![Bukti instalasi Docker Engine Ubuntu — halaman 2](assets/halaman-02-gambar-01.png)

3. sudo install -m 0755 -d /etc/apt/keyrings Membuat folder /etc/apt/keyrings dengan hak akses 0755 untuk menyimpan kunci keamanan repositori pihak ketiga secara aman.

4. curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg Mengunduh kunci GPG resmi Docker dari internet dan mengubah formatnya menjadi file .gpg agar Ubuntu mempercayai sumber instalasi Docker.

5. sudo chmod a+r /etc/apt/keyrings/docker.gpg Mengubah hak akses file kunci Docker agar bisa dibaca oleh semua pengguna di sistem.

6. echo "deb [arch=$(dpkg --print-architecture) signed- by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null Menambahkan alamat repositori resmi Docker ke dalam sistem Ubuntu sesuai dengan arsitektur komputer dan versi Ubuntu yang dipakai.

7. sudo apt update Memperbarui kembali daftar paket Ubuntu agar aplikasi Docker yang baru ditambahkan ke daftar repositori tadi bisa dideteksi.

![Bukti instalasi Docker Engine Ubuntu — halaman 3](assets/halaman-03-gambar-01.png)

![Bukti instalasi Docker Engine Ubuntu — halaman 3](assets/halaman-03-gambar-02.png)

![Bukti instalasi Docker Engine Ubuntu — halaman 3](assets/halaman-03-gambar-03.png)

![Bukti instalasi Docker Engine Ubuntu — halaman 3](assets/halaman-03-gambar-04.png)

8. sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin Menginstal seluruh paket utama Docker, mulai dari engine, aplikasi CLI, container runtime, hingga plugin tambahan (Buildx dan Compose).

9. sudo usermod -aG docker $USER Masukkan akun user kamu ke dalam grup docker agar bisa menjalankan perintah docker tanpa perlu mengetik sudo terus-menerus.

10. newgrp docker Menerapkan perubahan grup user baru secara langsung pada sesi terminal saat ini tanpa harus logout atau restart.

11. docker version Menampilkan informasi versi Docker Engine dan CLI yang baru saja berhasil terinstall untuk mengecek statusnya.

![Bukti instalasi Docker Engine Ubuntu — halaman 4](assets/halaman-04-gambar-01.png)

![Bukti instalasi Docker Engine Ubuntu — halaman 4](assets/halaman-04-gambar-02.png)

![Bukti instalasi Docker Engine Ubuntu — halaman 4](assets/halaman-04-gambar-03.png)

![Bukti instalasi Docker Engine Ubuntu — halaman 4](assets/halaman-04-gambar-04.png)

![Bukti instalasi Docker Engine Ubuntu — halaman 4](assets/halaman-04-gambar-05.png)

## Container Nginx dan Ubuntu Interaktif

12. docker run hello-world Menjalankan container uji coba sederhana "hello-world" untuk memastikan instalasi dan sistem Docker sudah bekerja dengan sempurna.

1. docker pull nginx:1.26 Mengunduh (pull) image server Nginx versi 1.26 dari Docker Hub ke komputer lokal kamu.

2. docker run -d --name web-public -p 8080:80 nginx:1.26 Menjalankan container baru dari image Nginx versi 1.26 dengan konfigurasi:
- -d (detached mode): Berjalan di latar belakang.
- --name web-public: Memberi nama container web-public.
- -p 8080:80: Menghubungkan port 8080 di laptop/host kamu ke port 80 di dalam container.

![Bukti praktikum container — halaman 5](assets/halaman-05-gambar-01.png)

![Bukti praktikum container — halaman 5](assets/halaman-05-gambar-02.png)

![Bukti praktikum container — halaman 5](assets/halaman-05-gambar-03.png)

3. docker ps Menampilkan daftar container yang sedang aktif/berjalan untuk memverifikasi bahwa web-public sudah menyala beserta status port-nya.

4. docker logs --tail 20 web-public Menampilkan 20 baris catatan log terakhir dari container web-public untuk melihat proses startup atau riwayat akses Nginx.

5. curl http://localhost:8080 Mengirimkan permintaan HTTP ke port 8080 di localhost. Perintah ini digunakan untuk menguji apakah web server Nginx merespons dan menampilkan halaman selamat datang (Welcome to nginx!).

![Bukti praktikum container — halaman 6](assets/halaman-06-gambar-01.png)

![Bukti praktikum container — halaman 6](assets/halaman-06-gambar-02.png)

6. docker run -it --name ubuntu-test ubuntu:22.04 /bin/bash Mengunduh dan langsung menjalankan container berbasis Ubuntu 22.04 secara interaktif (-it) dengan membuka terminal /bin/bash di dalamnya.

7. cat /etc/os-release Mengecek file sistem di dalam container Ubuntu untuk menampilkan informasi rinci mengenai nama OS dan versi distribusi yang sedang berjalan.

![Bukti praktikum container — halaman 7](assets/halaman-07-gambar-01.png)

![Bukti praktikum container — halaman 7](assets/halaman-07-gambar-02.png)

![Bukti praktikum container — halaman 7](assets/halaman-07-gambar-03.png)

8. exit (catatan: di script kamu tertulis menyatu cat /etc/os-releaseexit, seharusnya dipisah) Keluar dari dalam terminal container Ubuntu dan menghentikan container tersebut.

9. docker rm -f web-public ubuntu-test Menghapus secara paksa (-f / force) container web-public dan ubuntu-test dari sistem agar resource kembali bersih.

![Bukti container Ubuntu dan persiapan Dockerfile — halaman 8](assets/halaman-08-gambar-01.png)

![Bukti container Ubuntu dan persiapan Dockerfile — halaman 8](assets/halaman-08-gambar-02.png)

![Bukti container Ubuntu dan persiapan Dockerfile — halaman 8](assets/halaman-08-gambar-03.png)

## Dockerfile Custom Web Statis

1. Persiapan Direktori & File HTML

mkdir -p ~/docker-lab/custom-web && cd ~/docker-lab/custom-web

Membuat direktori kerja baru bernama custom-web di dalam folder docker-lab dan langsung berpindah ke dalamnya.

2. cat > index.html << 'EOF' ... EOF Membuat file halaman web sederhana bernama index.html yang berisi teks judul dan paragraf.

3. Pembuatan Dockerfile - FROM nginx:1.26-alpine Menentukan base image yang digunakan, yaitu Nginx versi 1.26 berbasis Alpine Linux (ukurannya sangat ringan).
- LABEL maintainer=admin@pens.ac.id Menambahkan metadata informasi pembuat atau pengelola image.
- COPY index.html /usr/share/nginx/html/index.html Salin file index.html dari komputer kamu ke dalam folder standar tempat Nginx menyimpan file web.
- EXPOSE 80 Memberi informasi bahwa container ini akan menggunakan port 80 untuk akses web.
- CMD ["nginx", "-g", "daemon off;"] Perintah utama untuk menjalankan Nginx di latar depan (foreground) agar container tetap menyala.

![Bukti build dan menjalankan Dockerfile custom web statis — halaman 9](assets/halaman-09-gambar-01.png)

![Bukti build dan menjalankan Dockerfile custom web statis — halaman 9](assets/halaman-09-gambar-02.png)

![Bukti build dan menjalankan Dockerfile custom web statis — halaman 9](assets/halaman-09-gambar-03.png)

![Bukti build dan menjalankan Dockerfile custom web statis — halaman 9](assets/halaman-09-gambar-04.png)

### Build dan Jalankan Container - docker build -t pens-web:1.0 .
Membangun custom image baru bernama pens-web dengan tag 1.0 berdasarkan instruksi di Dockerfile pada direktori saat ini (.).

- docker run -d --name pens-app -p 9090:80 pens-web:1.0 Menjalankan container baru bernama pens-app di latar belakang (-d) dari image pens-web:1.0, serta menghubungkan port 9090 komputer ke port 80 milik container.

- curl http://localhost:9090 Menguji akses ke web server Nginx via terminal. Hasil pengujian akan menampilkan isi file index.html yang tadi dibu

## Verifikasi dan Skenario Pengujian

1. docker compose ps Menampilkan status seluruh container yang dikelola oleh file docker-compose.yml di folder saat ini (apakah sedang berjalan/running, berhenti/exited, atau restarting).

2. docker compose logs --tail 100 Menampilkan 100 baris catatan log terakhir dari semua service/container yang dijalankan via Docker Compose untuk keperluan debugging.

3. curl -v http://localhost:8080 Mengirimkan permintaan HTTP ke port 8080 dengan mode verbose (-v). Mode ini menampilkan detail proses koneksi, header respons server, hingga isi HTML yang diterima.

![Bukti verifikasi dan skenario pengujian — halaman 10](assets/halaman-10-gambar-01.png)

![Bukti verifikasi dan skenario pengujian — halaman 10](assets/halaman-10-gambar-02.png)

![Bukti verifikasi dan skenario pengujian — halaman 10](assets/halaman-10-gambar-03.png)

4. docker network ls Menampilkan daftar seluruh jaringan (network) Docker yang ada di sistem (seperti bridge, host, none, atau custom network buatan Compose).

5. docker volume ls Menampilkan daftar seluruh penyimpanan persisten (volume) Docker yang terdaftar di host komputer kamu.

6. docker inspect <container-name> Menampilkan informasi konfigurasi dan status internal container secara sangat mendalam format JSON (seperti alokasi IP address, mount storage, environment variables, hingga port mapping)

-

![Bukti verifikasi dan skenario pengujian — halaman 11](assets/halaman-11-gambar-01.png)

![Bukti verifikasi dan skenario pengujian — halaman 11](assets/halaman-11-gambar-02.png)

![Bukti verifikasi dan skenario pengujian — halaman 11](assets/halaman-11-gambar-03.png)

---

## Referensi

- [Repository praktikum DevSecOps — Bab 2](https://github.com/ferryas-pens/devsecops/blob/main/bab-02.md)
