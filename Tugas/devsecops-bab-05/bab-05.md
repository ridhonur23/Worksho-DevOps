# Laporan Praktikum Workshop DevOps — Bab 5
## PostgreSQL, pgAdmin, Volume, Backup, dan Restore

**Dosen Pengampu:** Dr. Ferry Astika Saputra, ST, M.Sc  
**Disusun oleh:** Moch Ridho Nur Mahendra Putra (3126640063)  
**Program:** D4 - LJ Teknik Informatika  
**Institusi:** Politeknik Elektronika Negeri Surabaya  
**Tahun:** 2026

![Logo PENS](assets/bab-05-01.png)

---

## 1. Tujuan Praktikum

Praktikum Bab 5 membangun layanan PostgreSQL dan pgAdmin menggunakan Docker Compose, mengatur persistensi data melalui Docker volume, serta melakukan pencadangan dan pengujian pemulihan database. Pengujian dilakukan untuk memastikan layanan berjalan, data tetap tersedia setelah container dibuat ulang, dan file backup dapat dipulihkan.

## 2. Persiapan Lingkungan

Direktori kerja dibuat pada `~/docker-lab/bab-5` dengan susunan file konfigurasi, SQL inisialisasi, konfigurasi pgAdmin, serta script backup dan restore.

![Persiapan direktori Bab 5](assets/bab-05-02.png)

**Struktur direktori dan file yang digunakan:**

![Struktur direktori Bab 5](assets/bab-05-03.png)

## 3. Konfigurasi

### 3.1 File `.env.example`

File ini menjadi template konfigurasi PostgreSQL dan pgAdmin, meliputi nama database, username, password, serta akun pgAdmin. File `.env` aktif dibuat dari template dan diberi permission terbatas.

![Konfigurasi env example](assets/bab-05-04.png)

### 3.2 File `.gitignore`

File `.gitignore` mencegah file `.env`, hasil dump, checksum, dan log backup ikut masuk ke repository Git.

![Konfigurasi gitignore](assets/bab-05-05.png)

### 3.3 File `compose.yaml`

Docker Compose mendefinisikan dua service, yaitu `postgres-db` dan `pgadmin`. PostgreSQL menggunakan image `postgres:16-alpine`, volume `pg-data`, direktori inisialisasi SQL, healthcheck `pg_isready`, serta jaringan `data-net`. pgAdmin menggunakan volume persisten sendiri dan menunggu PostgreSQL berstatus sehat.

Port host PostgreSQL `5432` dan pgAdmin `5050` dibatasi ke alamat loopback `127.0.0.1`, sehingga tidak dipublikasikan ke seluruh antarmuka jaringan.

![Konfigurasi Docker Compose](assets/bab-05-06.png)

### 3.4 SQL Inisialisasi

File `init/01-schema.sql` membuat tabel `students` dengan kolom `id`, `nrp`, `name`, dan `created_at`. Script juga memasukkan dua data awal serta membuat indeks pada kolom `name`.

![SQL schema dan data awal](assets/bab-05-07.png)

### 3.5 Konfigurasi pgAdmin

File `pgadmin/servers.json` mendaftarkan koneksi PostgreSQL pada pgAdmin. Host menggunakan nama service `postgres-db` dan port `5432`. Nama host tersebut digunakan karena pgAdmin dan PostgreSQL berjalan pada container yang berbeda dalam jaringan Docker yang sama.

![Konfigurasi server pgAdmin](assets/bab-05-08.png)

### 3.6 Script Backup

Script `scripts/backup.sh` menggunakan `pg_dump` dengan format custom untuk membuat logical backup. Setelah file dump terbentuk, script memeriksa bahwa file tidak kosong dan membuat checksum SHA-256.

![Script backup](assets/bab-05-09.png)

### 3.7 Script Restore Test

Script `scripts/restore-test.sh` memverifikasi checksum jika tersedia, membuat database pengujian `labdb_restore_test`, lalu memulihkan dump menggunakan `pg_restore`. Database sumber tidak ditimpa oleh proses pengujian ini.

![Script restore test](assets/bab-05-10.png)

## 4. Eksekusi dan Pengujian

### 4.1 Permission dan Validasi Konfigurasi

Permission eksekusi diberikan pada kedua script. Selanjutnya struktur file diperiksa dan konfigurasi divalidasi menggunakan `docker compose config`. Daftar service diperiksa menggunakan `docker compose config --services`.

![Permission dan validasi file](assets/bab-05-11.png)

### 4.2 Menjalankan Stack

Stack dijalankan menggunakan `docker compose up -d`. Status service diperiksa melalui `docker compose ps` dan log container digunakan untuk memantau proses inisialisasi PostgreSQL.

![Menjalankan Docker Compose](assets/bab-05-12.png)

### 4.3 Menguji Schema dan Data Awal

Perintah `psql` digunakan untuk memeriksa tabel melalui `\dt` dan membaca isi tabel `students`. Hasil pengujian menunjukkan tabel tersedia dan dua record awal berhasil dimasukkan.

![Pengujian schema dan data awal](assets/bab-05-13.png)

### 4.4 Menguji Persistensi Volume

Satu record tambahan dimasukkan ke tabel `students`. Container kemudian dihentikan dan dijalankan kembali tanpa menghapus volume. Setelah stack aktif kembali, record tersebut masih tersedia. Hasil ini menunjukkan data tersimpan pada volume persisten, bukan hanya pada filesystem container.

![Pengujian persistensi volume](assets/bab-05-14.png)

### 4.5 Backup

Script backup dijalankan untuk menghasilkan file dump pada direktori `backup/`. File hasil backup diperiksa ukuran dan checksum SHA-256-nya. Hasil percobaan menunjukkan file dump terbentuk dan pemeriksaan checksum berhasil.

![Hasil backup dan checksum](assets/bab-05-15.png)

### 4.6 Restore Test

Restore dilakukan ke database terpisah bernama `labdb_restore_test`. Setelah proses pemulihan, isi tabel `students` diperiksa. Hasilnya menunjukkan data berhasil dipulihkan dan record yang diperiksa sesuai dengan database sumber.

![Hasil restore test](assets/bab-05-16.png)

### 4.7 Monitoring Dasar

Pemeriksaan dilakukan menggunakan `docker compose ps`, log PostgreSQL, `pg_isready`, query versi PostgreSQL, daftar volume, dan `docker system df -v`. Pemeriksaan ini membantu melihat status layanan, kesiapan database, volume yang digunakan, serta penggunaan resource Docker.

![Monitoring dasar](assets/bab-05-17.png)

![Informasi resource dan volume Docker](assets/bab-05-18.png)

Bukti tambahan hasil pemeriksaan monitoring dan checklist akhir praktikum:

![Bukti monitoring tambahan 1](assets/bab-05-19.png)

![Bukti monitoring tambahan 2](assets/bab-05-20.png)

![Bukti monitoring tambahan 3](assets/bab-05-21.png)

![Bukti monitoring tambahan 4](assets/bab-05-22.png)

## 5. Checklist Hasil Praktikum

- [x] `docker compose config` tidak menghasilkan galat.
- [x] PostgreSQL berstatus `healthy`.
- [x] Tabel `students` dan data awal tersedia.
- [x] pgAdmin dapat terhubung menggunakan hostname `postgres-db`.
- [x] Data tetap tersedia setelah `docker compose down` dan `docker compose up`.
- [x] File backup dump berukuran lebih dari nol.
- [x] Checksum backup valid.
- [x] Restore berhasil pada database `labdb_restore_test`.
- [x] Jumlah dan isi record hasil restore sesuai dengan database sumber.
- [x] Credential dan dump tidak dimasukkan ke repository Git.

## 6. Evaluasi dan Latihan Mandiri

### 1. Mengapa init script tidak dijalankan ulang saat volume lama masih ada?

Karena data database sudah tersimpan di volume, sehingga saat container dijalankan kembali PostgreSQL menggunakan data yang sudah ada. Init script biasanya hanya dijalankan ketika database pertama kali dibuat dan direktori data masih kosong.

### 2. Apa risiko menaruh password database pada `docker-compose.yml`?

Password dapat diketahui orang lain jika file dibagikan atau diunggah ke repository Git. Pihak yang tidak berhak dapat menggunakan password tersebut untuk mengakses database. Konfigurasi dapat dipisahkan ke file `.env` yang tidak diunggah ke repository, sedangkan lingkungan produksi sebaiknya menggunakan secret manager.

### 3. Bagaimana cara membuktikan backup dapat dipulihkan?

Pulihkan file backup ke database baru atau database pengujian, kemudian periksa tabel dan datanya. Jika struktur dan data dapat dibaca kembali serta sesuai dengan database sumber, proses backup dan restore telah teruji.

### 4. Apa bedanya logical backup `pg_dump` dan backup filesystem volume mentah?

`pg_dump` mencadangkan isi database secara logis, seperti struktur tabel dan data, sehingga dapat dipulihkan ke instance PostgreSQL lain yang sesuai. Backup filesystem volume mentah menyalin file fisik database secara langsung. Penyalinan file fisik harus memperhatikan konsistensi database; menyalin file saat database aktif tanpa mekanisme yang tepat dapat menghasilkan backup yang tidak konsisten.

### 5. Apa dampak `docker compose down -v` terhadap database?

Perintah tersebut menghentikan dan menghapus container serta volume yang dikelola Compose. Jika data PostgreSQL disimpan pada volume tersebut, data dapat ikut terhapus. Karena itu, pastikan backup tersedia dan telah diuji sebelum menjalankan perintah tersebut.

## 7. Analisis Masalah dan Diagnosis

Pada proses menjalankan stack, status PostgreSQL sempat terlihat `Restarting` pada pemeriksaan awal. Kondisi tersebut perlu dibedakan dari kegagalan permanen karena PostgreSQL masih dapat berada dalam proses inisialisasi database. Diagnosis dilakukan dengan memeriksa `docker compose ps` dan membaca log melalui `docker compose logs postgres-db`. Setelah proses inisialisasi selesai, healthcheck `pg_isready` menjadi indikator bahwa PostgreSQL sudah siap menerima koneksi dan status service berubah menjadi `healthy`.

Pemeriksaan juga dilakukan pada konfigurasi Compose, environment variable, volume data, dan koneksi pgAdmin. Untuk koneksi antarkontainer, hostname yang benar adalah `postgres-db`, bukan `localhost`, karena `localhost` dari dalam container pgAdmin menunjuk ke container pgAdmin itu sendiri.

## 8. Risiko Keamanan dan Operasional

1. **Kebocoran credential.** File `.env` berisi password PostgreSQL dan pgAdmin. Jika ikut terunggah ke repository atau dibagikan, pihak lain dapat memperoleh akses ke layanan.
2. **Eksposur port.** Port database dan pgAdmin yang dipublikasikan ke host dapat memperluas permukaan serangan. Pembatasan ke `127.0.0.1` mengurangi akses dari jaringan luar, tetapi tidak menggantikan autentikasi dan kontrol akses.
3. **Kehilangan data.** Penggunaan `docker compose down -v` dapat menghapus volume yang menyimpan data database.
4. **Backup tidak dapat dipulihkan.** File dump yang hanya tersimpan tanpa pemeriksaan checksum dan restore test belum membuktikan bahwa backup dapat digunakan.
5. **Kapasitas penyimpanan dan retensi.** File dump dan log yang terus bertambah dapat memenuhi disk jika tidak ada kebijakan retensi dan pemantauan kapasitas.
6. **Risiko konsistensi backup fisik.** Penyalinan langsung file volume ketika database aktif tanpa prosedur yang tepat dapat menghasilkan salinan yang tidak konsisten.

## 9. Rekomendasi untuk Production-like Environment

- Gunakan secret manager atau mekanisme pengelolaan secret yang sesuai; jangan menyimpan password produksi di repository.
- Batasi akses database hanya dari service yang membutuhkan. Jangan mempublikasikan port PostgreSQL ke jaringan publik.
- Terapkan autentikasi kuat, prinsip least privilege, dan akun database terpisah sesuai kebutuhan aplikasi.
- Jadwalkan backup otomatis, simpan salinan di lokasi terpisah, tetapkan retensi, dan pantau hasil backup.
- Lakukan restore test secara berkala agar prosedur pemulihan benar-benar teruji.
- Pantau healthcheck, log, kapasitas disk, penggunaan volume, dan ketersediaan layanan.
- Gunakan prosedur perubahan skema seperti migration untuk perubahan database setelah inisialisasi awal.
- Dokumentasikan prosedur pemulihan dan hindari penghapusan volume sebelum backup diverifikasi.

## 10. Refleksi Keamanan dan Operasional

Praktikum ini menunjukkan bahwa menjalankan container saja belum cukup untuk memastikan layanan database siap digunakan. Status healthcheck, koneksi pgAdmin, persistensi volume, isi database, dan log perlu diperiksa secara terpisah. Pengujian backup juga harus dilanjutkan dengan restore test karena keberadaan file dump belum menjamin data dapat dipulihkan.

Dari sisi keamanan, pengelolaan credential dan pembatasan port perlu menjadi bagian dari konfigurasi sejak awal. Dari sisi operasional, volume persisten, backup berkala, checksum, monitoring, dan dokumentasi pemulihan membantu mengurangi risiko kehilangan data serta mempercepat penanganan gangguan.

## 11. Kesimpulan

Praktikum Bab 5 berhasil membangun PostgreSQL dan pgAdmin menggunakan Docker Compose, menerapkan volume untuk menjaga persistensi data, serta menguji backup dan restore database. Data tetap tersedia setelah container dibuat ulang, file backup berhasil dibuat dan diverifikasi menggunakan checksum, serta proses restore berhasil dilakukan pada database pengujian. Praktikum ini menegaskan pentingnya pengamanan credential, pembatasan akses jaringan, pemantauan layanan, dan pengujian pemulihan data sebagai bagian dari pengelolaan database yang andal.

---

## Referensi

- [Cheatsheet Bab 5 — PostgreSQL, pgAdmin, Volume, Backup, dan Restore](https://github.com/ferryas-pens/devsecops/blob/main/cheatsheets/bab-05-cs.md)
- [Repository DevSecOps PENS](https://github.com/ferryas-pens/devsecops)
