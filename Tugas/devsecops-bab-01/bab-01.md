# Tugas Praktikum Workshop DevOps — Bab 1

**Dosen Pengampu:** Dr. Ferry Astika Saputra, ST, M.Sc  
**Disusun oleh:** Moch Ridho Nur Mahendra Putra (3126640063)  
**Program:** D4 - LJ Teknik Informatika  
**Program Studi:** D4 Teknik Informatika, Politeknik Elektronika Negeri Surabaya  
**Tahun:** 2026

![Logo PENS](assets/logo-pens.png)

---

## Praktikum 1 - Menetapkan Baseline Laboratorium

```bash
mkdir -p ~/devsecops-lab/{app,policy,reports,sbom,keys}
```
Membuat direktori utama devsecops-lab beserta 5 sub-direktori sekaligus (app, policy, reports, sbom, dan keys) untuk mengorganisasi file aplikasi, kebijakan keamanan, laporan scanning, SBOM, dan kunci enkripsi.

![Bukti praktikum: 01 mkdir](assets/01-mkdir.png)

```bash
cd ~/devsecops-lab
```
Berpindah lokasi terminal ke direktori kerja devsecops-lab.

![Bukti praktikum: 02 cd](assets/02-cd.png)

```bash
Ls
```
Menampilkan isi direktori saat ini untuk memverifikasi bahwa kelima folder (app, keys, policy, reports, sbom) telah berhasil dibuat.

![Bukti praktikum: 03 ls](assets/03-ls.png)

```bash
docker version
```
Memeriksa versi spesifik dari Docker Client dan Docker Engine (Server) yang terpasang (versi 29.8.0), beserta runtime pendukungnya seperti containerd dan runc.

![Bukti praktikum: 04 docker version](assets/04-docker-version.png)

```bash
docker compose version
```
Memeriksa versi dari perkakas orkestrasi Docker Compose yang terpasang (v5.5.1).

![Bukti praktikum: 05 docker compose version](assets/05-docker-compose-version.png)

```bash
git --version
```
Memeriksa versi sistem pengontrol versi Git yang terpasang pada host (version 2.53.0).

![Bukti praktikum: 06 git version](assets/06-git-version.png)

```bash
openssl version
```
Memeriksa versi OpenSSL (OpenSSL 3.5.5) yang siap digunakan untuk kebutuhan kriptografi, pembuatan sertifikat, atau kunci enkripsi pada pipeline DevSecOps.

![Bukti praktikum: 07 openssl version](assets/07-openssl-version.png)

```bash
curl --version
```
Memeriksa versi command-line tool curl (8.18.0) beserta protokol yang didukung (seperti HTTP, HTTPS, SFTP) untuk pengujian API atau pengunduhan artefak.

![Bukti praktikum: 08 curl version](assets/08-curl-version.png)

```bash
docker info --format '{{json .SecurityOptions}}'
```
Menampilkan fitur keamanan aktif pada Docker Engine dalam format JSON. Hasilnya menunjukkan bahwa modul keamanan seccomp (menggunakan profil standar) dan cgroupns (cgroup namespace) telah aktif untuk mengisolasi container.

![Bukti praktikum: 09 docker security options](assets/09-docker-security-options.png)

## Evaluasi dan Latihan Mandiri

### 1. **Mengapa DevSecOps tidak dapat direduksi menjadi penambahan scanner pada pipeline?**

DevSecOps adalah budaya, alur kerja, dan komitmen operasional—bukan sekadar otomatisasi alat (tools). Mengurangi DevSecOps hanya menjadi penambahan security scanner (seperti SAST, DAST, atau SCA) pada pipeline CI/CD menimbulkan beberapa masalah fundamental:

Budaya dan Kolaborasi DevSecOps menuntut pergeseran budaya (shift left) di mana pengembang (developer), tim keamanan (security), dan operasional (operations) berbagi tanggung jawab. Alat scanner tidak bisa menggantikan komunikasi dan proses mitigasi.

Trik "False Sense of Security" Memasang scanner hanya memberikan visibilitas terhadap kerentanan yang diketahui (known vulnerabilities), bukan jaminan sistem aman. Tanpa penyesuaian ruleset dan triase temuan, scanner hanya memicu alert fatigue akibat tingginya false positive.

Keamanan Desain Scanner bekerja pada tahap pengodean atau build, sedangkan banyak kerentanan fatal bersumber dari kesalahan arsitektur, threat modeling, atau tata kelola akses yang tidak bisa dideteksi oleh code scanner.

### 2. **Evidence apa yang membedakan klaim kontrol dari kontrol yang benar-benar terverifikasi?**

Klaim kontrol (claimed control) hanyalah pernyataan dokumentasi bahwa suatu prosedur keamanan telah diterapkan, sedangkan kontrol terverifikasi (verified control) didukung oleh bukti matematis atau kriptografis yang tidak dapat dimanipulasi (tamper-proof evidence).

### Perbandingan Klaim Kontrol dan Kontrol Terverifikasi

| Indikator | Klaim Kontrol (Unverified) | Kontrol Terverifikasi (Verified Evidence) |
| --- | --- | --- |
| Bentuk Bukti | Pernyataan tim, dokumen SOP, atau checklist manual. | Log terenkripsi, cryptographic signature, dan manifest metadata. |
| Pelacakan (Traceability) | Tidak pasti; commit ID atau owner sering kali tidak dicatat. | Terikat pada commit hash, image digest (SHA-256), timestamp, dan identitas kunci (Cosign/Sigstore). |
| Validasi Pipeline | Security gate dianggap lulus hanya karena analisis healthcheck / keterkaitan alat. | Adanya bukti attestation (misal: format SLSA/in-toto) dan laporan hasil security scan yang ditandatangani digital. |

3. **Bagaimana shared responsibility memengaruhi ownership risiko dan tindak lanjut temuan?**

Model shared responsibility (tanggung jawab bersama) mengubah paradigma keamanan tradisional yang terisolasi (siloed) menjadi alur kerja yang kolaboratif:

Kejelasan Ownership Risiko. Security team berfungsi sebagai enabler yang menyediakan kebijakan, guardrails, dan infrastruktur analisis, sedangkan development team memegang kepemilikan (ownership) langsung terhadap kode yang mereka tulis, termasuk risiko kerentanan di dalamnya.

Tindak Lanjut Temuan yang Lebih Cepat. Karena ownership berada di tangan pengembang, remedi (patching atau refaktorisasi) dilakukan sejak dini dalam siklus pengembangan (shift-left), bukan menunggu laporan audit di akhir fase rilis.

Akuntabilitas Terukur. Setiap kerentanan diprioritaskan berdasarkan dampak riil pada bisnis/infrastruktur (bukan hanya skor CVSS), sehingga penanganan temuan (remediation SLA) menjadi tanggung jawab bersama antara tim dev dan operasi.
