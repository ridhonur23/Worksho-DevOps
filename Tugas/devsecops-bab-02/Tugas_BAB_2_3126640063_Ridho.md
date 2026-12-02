# TUGAS PRAKTIKUM WORKSHOP DEVOPS — BAB 2

![Logo PENS](images/page_1_img_1.png)

- **Dosen Pengampu:** Dr. Ferry Astika Saputra, ST, M.Sc
- **Disusun Oleh:** Moch Ridho Nur Mahendra Putra (3126640063)
- **Kelas / Program Studi:** D4 - LJ Teknik Informatika / Program Studi D4 Teknik Informatika
- **Institusi:** Politeknik Elektronika Negeri Surabaya
- **Tahun:** 2026

---

## Instalasi Docker Engine Ubuntu

### 1. `sudo apt update`
Memperbarui daftar direktori paket aplikasi dari server repositori Ubuntu agar mendapatkan versi terbaru.

![Output sudo apt update](images/page_2_img_2.png)

---

### 2. `sudo apt install -y ca-certificates curl gnupg lsb-release`
Menginstal tools pendukung untuk mengunduh file (`curl`), mengelola kunci enkripsi (`gnupg`), sertifikat keamanan (`ca-certificates`), dan mengecek versi OS (`lsb-release`).

![Output instalasi paket pendukung](images/page_3_img_3.png)

---

### 3. `sudo install -m 0755 -d /etc/apt/keyrings`
Membuat folder `/etc/apt/keyrings` dengan hak akses `0755` untuk menyimpan kunci keamanan repositori pihak ketiga secara aman.

![Output mkdir keyrings](images/page_3_img_4.png)

---

### 4. `curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg`
Mengunduh kunci GPG resmi Docker dari internet dan mengubah formatnya menjadi `file.gpg` agar Ubuntu mempercayai sumber instalasi Docker.

![Output download GPG key](images/page_3_img_5.png)

---

### 5. `sudo chmod a+r /etc/apt/keyrings/docker.gpg`
Mengubah hak akses file kunci Docker agar bisa dibaca oleh semua pengguna di sistem.

---

### 6. `echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null`
Menambahkan alamat repositori resmi Docker ke dalam sistem Ubuntu sesuai dengan arsitektur komputer dan versi Ubuntu yang dipakai.

![Output chmod dan tambah repo Docker](images/page_3_img_6.png)

---

### 7. `sudo apt update`
Memperbarui kembali daftar paket Ubuntu agar aplikasi Docker yang baru ditambahkan ke daftar repositori tadi bisa dideteksi.

![Output apt update setelah tambah repo](images/page_4_img_7.png)

---

### 8. `sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin`
Menginstal seluruh paket utama Docker, mulai dari engine, aplikasi CLI, container runtime, hingga plugin tambahan (Buildx dan Compose).

![Output instalasi Docker Engine](images/page_4_img_8.png)

---

### 9. `sudo usermod -aG docker $USER`
Masukkan akun user kamu ke dalam grup `docker` agar bisa menjalankan perintah docker tanpa perlu mengetik `sudo` terus-menerus.

![Output usermod](images/page_4_img_9.png)

---

### 10. `newgrp docker`
Menerapkan perubahan grup user baru secara langsung pada sesi terminal saat ini tanpa harus logout atau restart.

![Output newgrp docker](images/page_4_img_10.png)

---

### 11. `docker version`
Menampilkan informasi versi Docker Engine dan CLI yang baru saja berhasil terinstall untuk mengecek statusnya.

![Output docker version](images/page_4_img_11.png)

---

### 12. `docker run hello-world`
Menjalankan container uji coba sederhana `hello-world` untuk memastikan instalasi dan sistem Docker sudah bekerja dengan sempurna.

![Output docker run hello-world](images/page_5_img_12.png)

---

## Container Nginx dan Ubuntu Interaktif

### 1. `docker pull nginx:1.26`
Mengunduh (pull) image server Nginx versi `1.26` dari Docker Hub ke komputer lokal kamu.

![Output docker pull nginx](images/page_5_img_13.png)

---

### 2. `docker run -d --name web-public -p 8080:80 nginx:1.26`
Menjalankan container baru dari image Nginx versi `1.26` dengan konfigurasi:
- `-d` (detached mode): Berjalan di latar belakang.
- `--name web-public`: Memberi nama container `web-public`.
- `-p 8080:80`: Menghubungkan port `8080` di laptop/host kamu ke port `80` di dalam container.

![Output docker run web-public](images/page_5_img_14.png)

---

### 3. `docker ps`
Menampilkan daftar container yang sedang aktif/berjalan untuk memverifikasi bahwa `web-public` sudah menyala beserta status port-nya.

![Output docker ps](images/page_6_img_15.png)

---

### 4. `docker logs --tail 20 web-public`
Menampilkan 20 baris catatan log terakhir dari container `web-public` untuk melihat proses startup atau riwayat akses Nginx.

![Output docker logs web-public](images/page_6_img_16.png)

---

### 5. `curl http://localhost:8080`
Mengirimkan permintaan HTTP ke port `8080` di localhost. Perintah ini digunakan untuk menguji apakah web server Nginx merespons dan menampilkan halaman selamat datang (`Welcome to nginx!`).

![Output curl localhost:8080](images/page_7_img_17.png)

---

### 6. `docker run -it --name ubuntu-test ubuntu:22.04 /bin/bash`
Mengunduh dan langsung menjalankan container berbasis Ubuntu `22.04` secara interaktif (`-it`) dengan membuka terminal `/bin/bash` di dalamnya.

![Output docker run ubuntu-test](images/page_7_img_18.png)

---

### 7. `cat /etc/os-release`
Mengecek file sistem di dalam container Ubuntu untuk menampilkan informasi rinci mengenai nama OS dan versi distribusi yang sedang berjalan.

![Output cat /etc/os-release](images/page_7_img_19.png)

---

### 8. `exit`
*(Catatan: di script tertulis menyatu `cat /etc/os-releaseexit`, seharusnya dipisah)*

Keluar dari dalam terminal container Ubuntu dan menghentikan container tersebut.

![Output exit container](images/page_8_img_20.png)

---

### 9. `docker rm -f web-public ubuntu-test`
Menghapus secara paksa (`-f` / force) container `web-public` dan `ubuntu-test` dari sistem agar resource kembali bersih.

![Output docker rm -f](images/page_8_img_21.png)

---

## Dockerfile Custom Web Statis

### 1. Persiapan Direktori & File HTML
```bash
mkdir -p ~/docker-lab/custom-web && cd ~/docker-lab/custom-web
```
Membuat direktori kerja baru bernama `custom-web` di dalam folder `docker-lab` dan langsung berpindah ke dalamnya.

![Output persiapan direktori](images/page_8_img_22.png)

---

### 2. Membuat `index.html`
```bash
cat > index.html << 'EOF' ... EOF
```
Membuat file halaman web sederhana bernama `index.html` yang berisi teks judul dan paragraf.

![Output pembuatan index.html](images/page_9_img_23.png)

---

### 3. Pembuatan `Dockerfile`
```dockerfile
FROM nginx:1.26-alpine
LABEL maintainer="admin@pens.ac.id"
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

- **`FROM nginx:1.26-alpine`**: Menentukan base image yang digunakan, yaitu Nginx versi `1.26` berbasis Alpine Linux (ukurannya sangat ringan).
- **`LABEL maintainer=admin@pens.ac.id`**: Menambahkan metadata informasi pembuat atau pengelola image.
- **`COPY index.html /usr/share/nginx/html/index.html`**: Salin file `index.html` dari komputer kamu ke dalam folder standar tempat Nginx menyimpan file web.
- **`EXPOSE 80`**: Memberi informasi bahwa container ini akan menggunakan port `80` untuk akses web.
- **`CMD ["nginx", "-g", "daemon off;"]`**: Perintah utama untuk menjalankan Nginx di latar depan (foreground) agar container tetap menyala.

![Output pembuatan Dockerfile](images/page_9_img_24.png)

---

### 4. Build & Jalankan Container

#### Build Image
```bash
docker build -t pens-web:1.0 .
```
Membangun custom image baru bernama `pens-web` dengan tag `1.0` berdasarkan instruksi di `Dockerfile` pada direktori saat ini (`.`).

![Output docker build](images/page_9_img_25.png)

#### Jalankan Container
```bash
docker run -d --name pens-app -p 9090:80 pens-web:1.0
```
Menjalankan container baru bernama `pens-app` di latar belakang (`-d`) dari image `pens-web:1.0`, serta menghubungkan port `9090` komputer ke port `80` milik container.

![Output docker run pens-app](images/page_9_img_26.png)

#### Uji Akses Web Server
```bash
curl http://localhost:9090
```
Menguji akses ke web server Nginx via terminal. Hasil pengujian akan menampilkan isi file `index.html` yang tadi dibuat.

![Output curl localhost:9090](images/page_10_img_27.png)

---

## Verifikasi dan Skenario Pengujian

### 1. `docker compose ps` (atau `docker ps`)
Menampilkan status seluruh container yang dikelola oleh file `docker-compose.yml` di folder saat ini (apakah sedang berjalan/running, berhenti/exited, atau restarting).

![Output docker ps](images/page_10_img_28.png)

---

### 2. `docker compose logs --tail 100` (atau `docker logs --tail 100 pens-app`)
Menampilkan 100 baris catatan log terakhir dari semua service/container yang dijalankan via Docker Compose untuk keperluan debugging.

![Output docker logs pens-app](images/page_10_img_29.png)

---

### 3. `curl -v http://localhost:8080`
Mengirimkan permintaan HTTP ke port `8080` dengan mode verbose (`-v`). Mode ini menampilkan detail proses koneksi, header respons server, hingga isi HTML yang diterima.

![Output curl -v localhost:8080](images/page_11_img_30.png)

---

### 4. `docker network ls`
Menampilkan daftar seluruh jaringan (network) Docker yang ada di sistem (seperti `bridge`, `host`, `none`, atau custom network buatan Compose).

![Output docker network ls](images/page_11_img_31.png)

---

### 5. `docker volume ls`
Menampilkan daftar seluruh penyimpanan persisten (volume) Docker yang terdaftar di host komputer kamu.

![Output docker volume ls](images/page_11_img_32.png)

---

### 6. `docker inspect <container-name>`
Menampilkan informasi konfigurasi dan status internal container secara sangat mendalam dalam format JSON (seperti alokasi IP address, mount storage, environment variables, hingga port mapping).
