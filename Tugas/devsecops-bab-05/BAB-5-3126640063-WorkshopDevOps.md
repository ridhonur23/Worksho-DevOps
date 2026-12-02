# TUGAS PRAKTIKUM WORKSHOP DEVOPS - BAB 5
**Administrasi Database PostgreSQL, pgAdmin, Persistensi Volume, Backup, dan Restore dengan Docker**

* **Dosen Pengampu:** Dr. Ferry Astika Saputra, ST, M.Sc
* **Disusun Oleh:** Moch Ridho Nur Mahendra Putra (3126640063)
* **Kelas/Prodi:** D4 - LJ Teknik Informatika / D4 Teknik Informatika
* **Institusi:** Politeknik Elektronika Negeri Surabaya (PENS)
* **Tahun:** 2026

---

## 1. Menyiapkan Direktori Bab 5

Langkah awal adalah menyiapkan struktur direktori kerja `~/docker-lab/bab-5` beserta subdirektori `init`, `backup`, `pgadmin`, dan `scripts`.

```bash
mkdir -p ~/docker-lab/bab-5/{init,backup,pgadmin,scripts}
cd ~/docker-lab/bab-5
find . -maxdepth 3 -type f | sort
```

![Kotak Perintah A - Menyiapkan Direktori Bab 5](images/perintah_a.png)

![Struktur Direktori yang Dibuat](images/struktur_direktori.png)

---

## 2. Konfigurasi Berkas Pendukung

### A. Script 1 — File `.env.example` / `.env`
Berisi variabel lingkungan untuk konfigurasi database PostgreSQL dan kredensial login default pgAdmin.

![Script 1 - File .env.example](images/script_env_example.png)

### B. Script 2 — File `.gitignore`
Mengatur berkas sensitif (`.env`) dan hasil backup (`backup/*.dump`, `backup/*.sha256`, `backup/*.log`) agar tidak masuk ke repository Git.

![Script 2 - File .gitignore](images/script_gitignore.png)

### C. Script 3 — File `compose.yaml`
Mengatur dua service utama yaitu `postgres-db` (image `postgres:16-alpine`) dan `pgadmin` (image `dpage/pgadmin4:latest`) yang saling terhubung melalui jaringan Docker `data-net`, lengkap dengan `healthcheck` dan volume persisten (`pg-data` dan `pgadmin-data`).

![Script 3 - File compose.yaml](images/script_compose.png)

### D. Script 4 — File `init/01-schema.sql`
Skrip SQL untuk inisialisasi tabel `students`, pengisian data awal, dan pembuatan indeks `idx_students_name` saat database pertama kali dibuat.

![Script 4 - File init/01-schema.sql](images/script_init_schema.png)

### E. Script 5 — File `pgadmin/servers.json`
Konfigurasi registrasi server otomatis pada pgAdmin agar langsung terhubung ke host `postgres-db` pada port `5432`.

![Script 5 - File pgadmin/servers.json](images/script_pgadmin_servers.png)

---

## 3. Skrip Backup dan Restore

### A. Script 6 — File `scripts/backup.sh`
Skrip Bash untuk melakukan *logical backup* menggunakan `pg_dump` dengan format *custom* (`.dump`) dan menghasilkan checksum integritas SHA-256 (`.sha256`).

![Script 6 - File scripts/backup.sh](images/script_backup.png)

### B. Script 7 — File `scripts/restore-test.sh`
Skrip Bash untuk memverifikasi checksum SHA-256 berkas dump lalu memulihkan isinya ke database pengujian terpisah (`labdb_restore_test`) menggunakan `pg_restore`.

![Script 7 - File scripts/restore-test.sh](images/script_restore_test.png)

---

## 4. Validasi, Eksekusi Stack, dan Pengujian Persistensi

### A. Perintah B — Permission dan Validasi File
Memberikan izin eksekusi pada skrip (`chmod +x`) dan memvalidasi konfigurasi Docker Compose (`docker compose config`).

![Perintah B - Permission dan Struktur File](images/perintah_b_permission.png)

![Validasi Konfigurasi Docker Compose](images/perintah_b_config.png)

![Daftar Layanan Docker Compose](images/perintah_b_services.png)

### B. Perintah C — Menjalankan Stack
Menjalankan container `postgres-db` dan `pgadmin` menggunakan `docker compose up -d` serta memeriksa status dan log container.

![Perintah C - Menjalankan Stack](images/perintah_c_stack.png)

### C. Perintah D — Menguji Schema dan Data Awal
Memverifikasi tabel `students` dan data awal yang dibuat oleh skrip inisialisasi.

![Perintah D - Menguji Schema dan Data Awal](images/perintah_d_schema.png)

### D. Perintah E — Menguji Persistensi Volume
Menambahkan data baru ke tabel `students`, membuat ulang container tanpa menghapus volume, dan membuktikan data tetap tersimpan.

![Perintah E - Insert Data Uji](images/perintah_e_insert.png)

![Perintah E - Verifikasi Persistensi Setelah Recreate Container](images/perintah_e_persistensi.png)

---

## 5. Pengujian Backup, Restore, dan Monitoring

### A. Perintah F — Backup
Menjalankan `./scripts/backup.sh` dan memverifikasi integritas checksum SHA-256.

![Perintah F - Backup dan Verifikasi Checksum](images/perintah_f_backup.png)

### B. Perintah G — Restore Test
Menjalankan `./scripts/restore-test.sh` pada berkas dump terbaru dan memeriksa hasil pemulihan data pada database `labdb_restore_test`.

![Perintah G - Proses Restore Test](images/perintah_g_restore.png)

![Perintah G - Verifikasi Data Hasil Restore](images/perintah_g_verify.png)

### C. Perintah H — Monitoring Dasar
Memantau status container (`docker compose ps`), log PostgreSQL, kesiapan koneksi (`pg_isready`), versi PostgreSQL, daftar volume, serta penggunaan ruang disk (`docker system df -v`).

![Perintah H - Monitoring Status, Log, Kesiapan, dan Volume](images/perintah_h_monitoring_1.png)

![Perintah H - Monitoring Penggunaan Disk Docker](images/perintah_h_monitoring_2.png)

---

## 6. Checklist PASS

* `docker compose config` tidak menghasilkan galat. ✅
* PostgreSQL berstatus `healthy`. ✅
* Tabel `students` dan data awal tersedia. ✅
* pgAdmin dapat terhubung menggunakan hostname `postgres-db`. ✅
* Data tetap tersedia setelah `docker compose down` dan `up`. ✅
* Backup dump berukuran lebih dari nol. ✅
* Checksum backup valid. ✅
* Restore berhasil pada database `labdb_restore_test`. ✅
* Jumlah dan isi record hasil restore sesuai database sumber. ✅
* Credential dan dump tidak masuk repository Git. ✅

---

## 7. Evaluasi dan Latihan Mandiri

1. **Mengapa init script tidak dijalankan ulang saat volume lama masih ada?**
   Karena data database sudah tersimpan di volume, jadi saat container dijalankan kembali, PostgreSQL akan menggunakan data yang sudah ada. Init script biasanya hanya dijalankan saat database pertama kali dibuat dan masih kosong.

2. **Apa risiko menaruh password database pada `docker-compose.yml`?**
   Password bisa diketahui orang lain jika file tersebut dibagikan atau diunggah ke GitHub. Akibatnya, orang yang tidak berhak bisa mengakses database. Sebaiknya password disimpan di file `.env` dan file tersebut tidak diunggah ke repository publik.

3. **Bagaimana cara membuktikan backup dapat dipulihkan?**
   Dengan mencoba memulihkan file backup ke database baru atau database pengujian. Setelah itu, periksa apakah tabel dan datanya berhasil dikembalikan. Jika data bisa dibaca dan digunakan kembali, berarti proses backup dan pemulihan berjalan dengan baik.

4. **Apa bedanya logical backup `pg_dump` dan backup filesystem volume mentah?**
   `pg_dump` mencadangkan isi database, seperti tabel dan data, sehingga bisa dipulihkan ke database PostgreSQL lain yang sesuai. Sementara itu, backup filesystem volume mentah menyalin file fisik database secara langsung. Cara kedua perlu lebih memperhatikan konsistensi file saat proses pencadangan, karena file yang disalin ketika database sedang aktif belum tentu aman untuk dipulihkan.

5. **Apa dampak `docker compose down -v` terhadap database?**
   Perintah tersebut menghentikan dan menghapus container sekaligus menghapus volume yang dikelola oleh Compose. Jika database menggunakan volume tersebut, data database bisa ikut terhapus. Jadi, sebelum menjalankan perintah ini, pastikan data penting sudah memiliki backup.

   
### Kesimpulan
Berdasarkan praktikum Workshop DevOps Bab 5, dapat disimpulkan bahwa pengelolaan database PostgreSQL menggunakan Docker Compose berhasil diterapkan, mulai dari proses konfigurasi, inisialisasi database, pengelolaan data, hingga pencadangan dan pemulihan database (backup and restore).

Melalui praktikum ini, berhasil dibuat lingkungan database PostgreSQL dan pgAdmin menggunakan container Docker yang saling terhubung melalui jaringan internal. Proses inisialisasi berhasil membuat tabel students beserta data awal. Penggunaan Docker Volume juga membuktikan bahwa data database tetap tersimpan meskipun container dihentikan dan dibuat ulang menggunakan perintah docker compose down dan docker compose up.

Pengujian backup menggunakan pg_dump berhasil menghasilkan file dump dengan ukuran lebih dari nol dan checksum SHA-256 yang valid. Selanjutnya, proses restore berhasil dilakukan pada database terpisah, yaitu labdb_restore_test. Hasil pemeriksaan menunjukkan bahwa jumlah dan isi record pada database hasil restore sesuai dengan database sumber. Selain itu, penggunaan file .env dan .gitignore diterapkan untuk membantu menjaga keamanan credential serta mencegah file backup masuk ke repository Git.

Secara keseluruhan, praktikum ini memberikan pemahaman mengenai pentingnya pengelolaan database menggunakan container, persistensi data melalui volume, serta penerapan mekanisme backup dan restore untuk menjaga ketersediaan dan keamanan data. Dengan demikian, database tidak hanya perlu dipastikan berjalan dengan baik, tetapi juga harus memiliki mekanisme pencadangan dan pemulihan yang telah diuji agar data tetap dapat digunakan ketika terjadi gangguan atau kehilangan data.
