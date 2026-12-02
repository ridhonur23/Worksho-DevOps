# TUGAS PRAKTIKUM WORKSHOP DEVOPS - BAB 2

**Dosen Pengampu:** Dr. Ferry Astika Saputra, ST, M.Sc  
**Disusun Oleh:** Moch Ridho Nur Mahendra Putra (3126640063)  
**Kelas:** D4 - LJ Teknik Informatika  
**Program Studi:** D4 Teknik Informatika  
**Institusi:** Politeknik Elektronika Negeri Surabaya (PENS)  
**Tahun:** 2026  

---

![Logo PENS](images/image_p1_1.png)

## Instalasi Docker Engine Ubuntu

1. `sudo apt update`
   Memperbarui daftar direktori paket aplikasi dari server repositori Ubuntu agar mendapatkan versi terbaru.
   ```bash
   sudo apt update
   ```

2. `sudo apt install -y ca-certificates curl gnupg lsb-release`
   Menginstal tools pendukung untuk mengunduh file (`curl`), mengelola kunci enkripsi (`gnupg`), sertifikat keamanan (`ca-certificates`), dan mengecek versi OS (`lsb-release`).
   ```bash
   sudo apt install -y ca-certificates curl gnupg lsb-release
   ```

3. `sudo install -m 0755 -d /etc/apt/keyrings`
   Membuat folder `/etc/apt/keyrings` dengan hak akses `0755` untuk menyimpan kunci keamanan repositori pihak ketiga secara aman.
   ```bash
   sudo install -m 0755 -d /etc/apt/keyrings
   ```

4. `curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg`
   Mengunduh kunci GPG resmi Docker dari internet dan mengubah formatnya menjadi `.gpg` agar Ubuntu mempercayai sumber instalasi Docker.
   ```bash
   curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
   ```

5. `sudo chmod a+r /etc/apt/keyrings/docker.gpg`
   Mengubah hak akses file kunci Docker agar bisa dibaca oleh semua pengguna di sistem.
   ```bash
   sudo chmod a+r /etc/apt/keyrings/docker.gpg
   ```

6. Penambahan Repositori Docker
   Menambahkan alamat repositori resmi Docker ke dalam sistem Ubuntu sesuai dengan arsitektur komputer dan versi Ubuntu yang dipakai.
   ```bash
   echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
   ```

7. `sudo apt update`
   Memperbarui kembali daftar paket Ubuntu agar aplikasi Docker yang baru ditambahkan ke daftar repositori tadi bisa dideteksi.
   ```bash
   sudo apt update
   ```

8. `sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin`
   Menginstal seluruh paket utama Docker, mulai dari engine, aplikasi CLI, container runtime, hingga plugin tambahan (Buildx dan Compose).
   ```bash
   sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
   ```

9. `sudo usermod -aG docker $USER`
   Masukkan akun user kamu ke dalam grup docker agar bisa menjalankan perintah docker tanpa perlu mengetik `sudo` terus-menerus.
   ```bash
   sudo usermod -aG docker $USER
   ```

10. `newgrp docker`
    Menerapkan perubahan grup user baru secara langsung pada sesi terminal saat ini tanpa harus logout atau restart.
    ```bash
    newgrp docker
    ```

11. `docker version`
    Menampilkan informasi versi Docker Engine dan CLI yang baru saja berhasil terinstall untuk mengecek statusnya.
    ```bash
    docker version
    ```

12. `docker run hello-world`
    Menjalankan container uji coba sederhana `hello-world` untuk memastikan instalasi dan sistem Docker sudah bekerja dengan sempurna.
    ```bash
    docker run hello-world
    ```

---

## Container Nginx dan Ubuntu Interaktif

1. `docker pull nginx:1.26`
   Mengunduh (`pull`) image server Nginx versi 1.26 dari Docker Hub ke komputer lokal kamu.
   ```bash
   docker pull nginx:1.26
   ```

2. `docker run -d --name web-public -p 8080:80 nginx:1.26`
   Menjalankan container baru dari image Nginx versi 1.26 dengan konfigurasi:
   * `-d (detached mode)`: Berjalan di latar belakang.
   * `--name web-public`: Memberi nama container `web-public`.
   * `-p 8080:80`: Menghubungkan port 8080 di laptop/host kamu ke port 80 di dalam container.

3. `docker ps`
   Menampilkan daftar container yang sedang aktif/berjalan untuk memverifikasi bahwa `web-public` sudah menyala beserta status port-nya.
   ```bash
   docker ps
   ```

4. `docker logs --tail 20 web-public`
   Menampilkan 20 baris catatan log terakhir dari container `web-public` untuk melihat proses startup atau riwayat akses Nginx.
   ```bash
   docker logs --tail 20 web-public
   ```

5. `curl http://localhost:8080`
   Mengirimkan permintaan HTTP ke port 8080 di localhost untuk menguji apakah web server Nginx merespons dan menampilkan halaman selamat datang (`Welcome to nginx!`).
   ```bash
   curl http://localhost:8080
   ```

6. `docker run -it --name ubuntu-test ubuntu:22.04 /bin/bash`
   Mengunduh dan langsung menjalankan container berbasis Ubuntu 22.04 secara interaktif (`-it`) dengan membuka terminal `/bin/bash` di dalamnya.
   ```bash
   docker run -it --name ubuntu-test ubuntu:22.04 /bin/bash
   ```

7. `cat /etc/os-release`
   Mengecek file sistem di dalam container Ubuntu untuk menampilkan informasi rinci mengenai nama OS dan versi distribusi yang sedang berjalan.
   ```bash
   cat /etc/os-release
   ```

8. `exit`
   Keluar dari dalam terminal container Ubuntu dan menghentikan container tersebut.
   ```bash
   exit
   ```

9. `docker rm -f web-public ubuntu-test`
   Menghapus secara paksa (`-f` / force) container `web-public` dan `ubuntu-test` dari sistem agar resource kembali bersih.
   ```bash
   docker rm -f web-public ubuntu-test
   ```

---

## Dockerfile Custom Web Statis

1. **Persiapan Direktori & File HTML**
   Membuat direktori kerja baru bernama `custom-web` di dalam folder `docker-lab` dan langsung berpindah ke dalamnya.
   ```bash
   mkdir -p ~/docker-lab/custom-web && cd ~/docker-lab/custom-web
   ```

2. **Pembuatan File `index.html`**
   Membuat file halaman web sederhana bernama `index.html` yang berisi teks judul dan paragraf.

3. **Pembuatan Dockerfile**
   Isi `Dockerfile`:
   ```dockerfile
   FROM nginx:1.26-alpine
   LABEL maintainer="admin@pens.ac.id"
   COPY index.html /usr/share/nginx/html/index.html
   EXPOSE 80
   CMD ["nginx", "-g", "daemon off;"]
   ```

4. **Build & Jalankan Container**
   Membangun custom image baru bernama `pens-web` dengan tag `1.0` berdasarkan instruksi di Dockerfile pada direktori saat ini.
   ```bash
   docker build -t pens-web:1.0 .
   docker run -d --name pens-app -p 9090:80 pens-web:1.0
   curl http://localhost:9090
   ```

---

## Verifikasi dan Skenario Pengujian

1. `docker ps`
   Menampilkan status seluruh container yang sedang berjalan di sistem.
   ```bash
   docker ps
   ```

2. `docker logs --tail 100 pens-app`
   Menampilkan 100 baris catatan log terakhir dari service/container `pens-app`.
   ```bash
   docker logs --tail 100 pens-app
   ```

3. `curl -v http://localhost:8080`
   Mengirimkan permintaan HTTP ke port 8080 dengan mode verbose (`-v`) untuk melihat detail proses koneksi.
   ```bash
   curl -v http://localhost:8080
   ```

4. `docker network ls`
   Menampilkan daftar seluruh jaringan (`network`) Docker yang ada di sistem (bridge, host, none).
   ```bash
   docker network ls
   ```

5. `docker volume ls`
   Menampilkan daftar seluruh penyimpanan persisten (`volume`) Docker yang terdaftar di host komputer kamu.
   ```bash
   docker volume ls
   ```

6. `docker inspect pens-app`
   Menampilkan informasi konfigurasi dan status internal container secara sangat mendalam dalam format JSON.
   ```bash
   docker inspect pens-app
   ```
