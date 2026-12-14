# Bab 9 — IAM, OIDC, PKCE, dan RBAC dengan Keycloak

> **Tugas Praktikum Workshop DevOps.** Laporan ini berisi bukti eksekusi praktikum, analisis, latihan mandiri, tabel verifikasi, dan evaluasi untuk Bab 9.

<p align="center"><img src="images/00-logo-pens.png" alt="Logo PENS" width="200"></p>

| Keterangan | Isi |
| --- | --- |
| Disusun oleh | Moch Ridho Nur Mahendra Putra (3126640063) |
| Program studi | D4 LJ Teknik Informatika |
| Kampus | Politeknik Elektronika Negeri Surabaya |
| Dosen pengampu | Dr. Ferry Astika Saputra, ST, M.Sc |
| Tahun | 2026 |

> **Batas penggunaan.** Konfigurasi ini hanya untuk laboratorium lokal. Keycloak dijalankan dengan `start-dev` dan HTTP pada antarmuka loopback. Deployment produksi memerlukan mode `start`, TLS, secret manager, backup, high availability, dan monitoring.

## Daftar Isi

- [Hasil Belajar](#hasil-belajar)
- [Landasan Teori](#landasan-teori)
- [Arsitektur Laboratorium](#arsitektur-laboratorium)
- [Daftar Berkas Praktikum](#daftar-berkas-praktikum)
- [Kotak Perintah dan Script](#kotak-perintah-dan-script)
- [Latihan Mandiri](#latihan-mandiri)
  - [Latihan 1](#latihan-1)
  - [Latihan 2](#latihan-2)
  - [Latihan 3](#latihan-3)
  - [Latihan 4](#latihan-4)
  - [Latihan 5](#latihan-5)
  - [Latihan 6](#latihan-6)
  - [Latihan 7](#latihan-7)
  - [Latihan 8](#latihan-8)
- [Tabel Verifikasi PASS/FAIL](#tabel-verifikasi-passfail)
- [Evaluasi dan Latihan Mandiri](#evaluasi-dan-latihan-mandiri)
- [Analisis](#analisis)
- [Troubleshooting](#troubleshooting)
- [Kesimpulan](#kesimpulan)

---

## Hasil Belajar

Setelah menyelesaikan praktikum, mahasiswa mampu:

1. menjelaskan perbedaan autentikasi, otorisasi, OAuth 2.0, dan OpenID Connect;
2. menjalankan Keycloak 26.7.2 dengan PostgreSQL 17.11 dalam Docker Compose;
3. mengelola realm, confidential client, pengguna, realm role, dan scope mapping sebagai kode;
4. menerapkan Authorization Code Flow dengan PKCE S256 pada aplikasi Flask;
5. membuktikan penerapan RBAC melalui pengujian positif dan negatif;
6. mengumpulkan evidence yang tidak membocorkan password, client secret, atau token utuh.

## Landasan Teori

### Empat konsep utama

| Konsep | Fungsi utama | Penerapan pada lab |
| --- | --- | --- |
| IAM | Mengelola identitas dan hak akses secara terpusat | Keycloak menyimpan user, role, dan sesi SSO |
| OIDC | Protokol autentikasi di atas OAuth 2.0 | Aplikasi menerima ID Token dan Access Token |
| PKCE | Melindungi pertukaran authorization code | `code_challenge` S256 pada client `flask-app` |
| RBAC | Mengatur akses berdasarkan peran | Role `viewer`, `admin`, dan `auditor` |

### Token

| Token | Ditujukan untuk | Aturan penanganan |
| --- | --- | --- |
| ID Token | Aplikasi (client) | Divalidasi lalu dibuatkan sesi; tidak dikirim ke API |
| Access Token | API (resource server) | Berumur pendek; tidak ditulis ke log |
| Refresh Token | Authorization server | Paling sensitif; disimpan di server dan dicabut saat logout |

Validasi JWT meliputi signature (kunci JWKS), algoritma, `iss`, `aud`, `exp`, dan `nonce`. Role baru boleh dipakai setelah semua pemeriksaan lolos.

### Ancaman dan kontrol

| Ancaman | Kontrol pada lab |
| --- | --- |
| Authorization code dicegat | PKCE S256 |
| Code dikirim ke domain penyerang | Redirect URI eksak |
| CSRF pada callback | Parameter `state` |
| Replay ID Token | `nonce` |
| Aplikasi memegang password pengguna | Direct Access Grant dimatikan |
| Tebakan password berulang | Brute force protection |

## Arsitektur Laboratorium

```mermaid
flowchart LR
    B["Browser<br/>host 127.0.0.1"]
    subgraph NET["Jaringan Docker"]
        F["Flask relying party<br/>localhost:5000"]
        K["Keycloak IdP<br/>keycloak.localhost:8080"]
        D[("PostgreSQL 17<br/>db:5432, tanpa port host")]
    end
    B -->|"HTTP :5000"| F
    B -->|"Login :8080"| K
    F <-->|"code ⇄ token"| K
    K -->|"JDBC"| D
```

| Komponen | Alamat | Fungsi keamanan |
| --- | --- | --- |
| Flask | `http://localhost:5000` | OIDC relying party dan penegakan RBAC |
| Keycloak | `http://keycloak.localhost:8080` | Autentikasi, sesi SSO, penerbit token |
| Management | `http://localhost:9000/health/ready` | Readiness lokal |
| PostgreSQL | `db:5432` | Penyimpanan state tanpa port host |
| Realm | `devsecops-lab` | Batas administrasi identitas |

### Alur login Authorization Code Flow dengan PKCE

```mermaid
sequenceDiagram
    autonumber
    actor U as Browser
    participant F as Flask (flask-app)
    participant K as Keycloak
    U->>F: GET /login
    F-->>U: Redirect + code_challenge (S256) + state
    U->>K: Login (password hanya ke Keycloak)
    K-->>U: Redirect /callback?code&state
    U->>F: GET /callback
    F->>K: POST /token (code + code_verifier + client secret)
    K-->>F: ID Token + Access Token
    F-->>U: Sesi berisi profil minimum dan role
```

### Versi komponen

| Komponen | Versi |
| --- | --- |
| Keycloak | 26.7.2 |
| PostgreSQL | 17.11-alpine3.24 |
| Python | 3.11.16-slim |
| Flask | 3.1.3 |
| Authlib | 1.7.2 |
| Gunicorn | 26.1.0 |

*Bagian awal ini diringkas dari [Modul Bab 9](https://github.com/ridhonur23/Worksho-DevOps/blob/main/cheatsheets/Bab-09-Modul-Praktikum-IAM-OIDC-PKCE-RBAC-Keycloak.md).*

---

## Daftar Berkas Praktikum

| Kotak | Nama file | Fungsi |
| --- | --- | --- |
| 1 | .env.example | Template variabel dan credential contoh untuk lab |
| 2 | .gitignore | Mencegah secret dan laporan lokal masuk Git |
| 3 | .dockerignore | Mencegah data sensitif masuk build context dan image |
| 4 | realm/devsecops-lab-realm.json | Realm, client OIDC, role, dan user sebagai kode |
| 5 | app/requirements.txt | Dependency Python yang dipin |
| 6 | app/app.py | Aplikasi Flask sebagai OIDC relying party dengan RBAC |
| 7 | app/Dockerfile | Multi-stage build dan user non-root |
| 8 | compose.yaml | PostgreSQL, Keycloak, Flask, dan hardening runtime |
| 9 | scripts/generate-env.sh | Membuat .env dengan nilai acak |
| 10 | scripts/validate-lab.sh | Validasi statis konfigurasi |
| 11 | scripts/negative-tests.sh | Pengujian negatif kontrol akses |
| 12 | scripts/collect-evidence.sh | Mengumpulkan evidence tanpa token dan secret |

## Kotak Perintah dan Script

### Kotak Perintah A — Menyiapkan Direktori Bab 9

<p align="center">
  <img src="images/01-kotak-perintah-a-menyiapkan-direktori-ba.png" alt="Kotak Perintah A Menyiapkan Direktori Bab 9" width="800">
</p>

**Analisa :** dilakukan pembuatan struktur direktori awal praktikum Bab 9 melalui Ubuntu pada WSL. Perintah mkdir -p membuat folder bab-09 beserta subfolder app, realm, scripts, dan reports. Perintah pwd menunjukkan bahwa direktori kerja berada di /home/ridhonurmp/docker-lab/bab-09.

### Kotak Script 1 — File .env.example

<p align="center">
  <img src="images/02-kotak-script-1-env-example.png" alt="Kotak Script 1 .env.example" width="800">
</p>

**Analisa :** File .env.example berisi contoh variabel untuk database, admin Keycloak, client Flask, dan password user. Seluruh nilai rahasia masih berupa placeholder GANTI_DENGAN_NILAI_ACAK, sehingga file ini aman sebagai dokumentasi dan tidak dipakai langsung sebagai kredensial.

### Kotak Script 2 — File .gitignore

<p align="center">
  <img src="images/03-kotak-script-2-gitignore.png" alt="Kotak Script 2 .gitignore" width="800">
</p>

**Analisa :** File .gitignore mengecualikan .env, isi folder reports, dan file cache Python dari repositori. File reports/.gitkeep tetap diizinkan agar struktur folder dapat dilacak tanpa menyertakan evidence yang sensitif.

### Kotak Script 3 — File .dockerignore

<p align="center">
  <img src="images/04-kotak-script-3-dockerignore.png" alt="Kotak Script 3 .dockerignore" width="800">
</p>

**Analisa :** File .dockerignore mengeluarkan .env, data Git, folder reports, realm, dan scripts, serta file cache dari daftar berkas build. Dengan demikian secret tidak ikut terkirim ke proses build image.

### Kotak Script 4 — File realm/devsecops-lab-realm.json

<p align="center">
  <img src="images/05-kotak-script-4-realm-devsecops-lab-realm.png" alt="Kotak Script 4 realm/devsecops-lab-realm.json" width="800">
</p>

**Analisa :** File realm mendefinisikan realm devsecops-lab dengan role viewer dan admin, serta client confidential flask-app. Standard Flow diaktifkan, implicit flow dan Direct Access Grant dimatikan, fullScopeAllowed bernilai false, dan redirect URI ditulis eksak. Gambar memperlihatkan konfigurasi awal dengan accessTokenLifespan 300 detik; perubahan untuk latihan dilakukan pada bagian Latihan Mandiri. Agar role terbaca aplikasi, realm role juga harus dimasukkan ke ID Token melalui protocol mapper, karena Keycloak tidak melakukannya secara default.

### Kotak Script 5 — File app/requirements.txt

<p align="center">
  <img src="images/06-kotak-script-5-app-requirements-txt.png" alt="Kotak Script 5 app/requirements.txt" width="800">
</p>

**Analisa :** Dependensi aplikasi terdiri dari Flask==3.1.3, Authlib==1.7.2, gunicorn==26.1.0, dan requests. Library requests ditambahkan karena dibutuhkan integrasi Authlib dengan Flask; tanpa library tersebut aplikasi gagal dijalankan. Versi requests masih berupa rentang (>=2.31,<3), sehingga untuk build yang lebih reproduktif sebaiknya dipin.

### Kotak Script 6 — File app/app.py

<p align="center">
  <img src="images/07-kotak-script-6-app-app-py.png" alt="Kotak Script 6 app/app.py" width="800">
</p>

**Analisa :** File app.py mengonfigurasi aplikasi Flask sebagai client OIDC. Cookie sesi diberi HttpOnly dan SameSite=Lax dengan masa berlaku 900 detik, sedangkan client Keycloak menggunakan PKCE dengan metode S256. Fungsi require_role menjadi dasar pemeriksaan role pada setiap endpoint yang dilindungi. SESSION_COOKIE_SECURE bernilai False hanya karena lab berjalan melalui HTTP lokal.

### Kotak Script 7 — File app/Dockerfile

<p align="center">
  <img src="images/08-kotak-script-7-app-dockerfile.png" alt="Kotak Script 7 app/Dockerfile" width="800">
</p>

**Analisa :** Dockerfile menggunakan multi-stage build berbasis python:3.11.16-slim. Dependensi dipasang pada stage builder, lalu hanya virtual environment dan app.py yang disalin ke stage runtime. Aplikasi dijalankan sebagai user non-root UID 10001 menggunakan gunicorn dan dilengkapi healthcheck pada endpoint /healthz.

### Kotak Script 8 — File compose.yaml

<p align="center">
  <img src="images/09-kotak-script-8-compose-yaml.png" alt="Kotak Script 8 compose.yaml" width="800">
</p>

**Analisa :** File compose.yaml mendefinisikan layanan PostgreSQL, Keycloak, dan aplikasi. Pada layanan database diterapkan no-new-privileges, cap_drop: ALL dengan lima capability minimum, serta batas proses dan memori. Keycloak dijalankan dengan mode start-dev dan --import-realm untuk memuat realm secara otomatis. Mode ini hanya untuk laboratorium.

### Kotak Script 9 — File scripts/generate-env.sh

<p align="center">
  <img src="images/10-kotak-script-9-generate-env-sh.png" alt="Kotak Script 9 generate-env.sh" width="800">
</p>

**Analisa :** Script membuat file .env berisi nilai acak dari openssl rand -hex 24 dengan izin ketat (mode 600). Jika .env sudah ada, script berhenti agar kredensial tidak tertimpa tanpa sengaja.

### Kotak Script 10 — File scripts/validate-lab.sh

<p align="center">
  <img src="images/11-kotak-script-10-validate-lab-sh.png" alt="Kotak Script 10 validate-lab.sh" width="800">
</p>

**Analisa :** Script memeriksa realm, kontrol client OIDC, role dan user, sintaks app.py, penggunaan user non-root, serta konfigurasi Compose sebelum layanan dijalankan.

### Kotak Script 11 — File scripts/negative-tests.sh

<p align="center">
  <img src="images/12-kotak-script-11-negative-tests-sh.png" alt="Kotak Script 11 negative-tests.sh" width="800">
</p>

**Analisa :** Script menguji bahwa permintaan yang tidak sah ditolak, mulai dari akses tanpa sesi, redirect URI yang tidak terdaftar, permintaan tanpa PKCE, sampai password grant.

### Kotak Script 12 — File scripts/collect-evidence.sh

<p align="center">
  <img src="images/13-kotak-script-12-collect-evidence-sh.png" alt="Kotak Script 12 collect-evidence.sh" width="800">
</p>

**Analisa :** Script mengumpulkan status container, konfigurasi, log, readiness, metadata OIDC, dan checksum ke folder reports, lalu memastikan client secret tidak ikut tersimpan.

### Kotak Perintah B — Izin Eksekusi dan Membuat .env

<p align="center">
  <img src="images/14-kotak-perintah-b-izin-eksekusi-dan-membu.png" alt="Kotak Perintah B Izin Eksekusi dan Membuat .env" width="800">
</p>

**Analisa :** seluruh script diberi izin eksekusi. Saat generate-env.sh dijalankan muncul pesan ERROR: .env sudah ada, yang berarti mekanisme pencegah penimpaan bekerja karena file sudah dibuat sebelumnya. File .env memiliki izin -rw------- sehingga hanya pemiliknya yang dapat membaca, dan isinya ditampilkan dalam bentuk `<REDACTED>`.

### Kotak Perintah C — Validasi Statis

<p align="center">
  <img src="images/15-kotak-perintah-c-validasi-statis.png" alt="Kotak Perintah C Validasi Statis" width="800">
</p>

**Analisa :** validate-lab.sh menghasilkan PASS untuk JSON realm, kebijakan OIDC/RBAC, dan validasi statis. Perintah docker compose config menampilkan tiga service (db, keycloak, app) beserta image yang versinya sudah ditentukan.

### Kotak Perintah D — Build dan Menjalankan Laboratorium

<p align="center">
  <img src="images/16-kotak-perintah-d-build-dan-menjalankan-l.png" alt="Kotak Perintah D Build dan Menjalankan Laboratorium" width="800">
</p>

<p align="center">
  <img src="images/17-kotak-perintah-d-build-dan-menjalankan-l.png" alt="Kotak Perintah D Build dan Menjalankan Laboratorium" width="800">
</p>

**Analisa :** layanan dijalankan dengan docker compose up -d. Container app dan db berstatus healthy, sedangkan Keycloak berstatus Up. Port 5000, 8080, dan 9000 hanya dipublikasikan ke 127.0.0.1, dan port database tidak dipublikasikan ke host. Setelah endpoint readiness Keycloak siap, pengujian /healthz menghasilkan {"status":"UP"}.

### Kotak Perintah E — Menguji Login dan RBAC

<p align="center">
  <img src="images/18-kotak-perintah-e-menguji-login-dan-rbac.png" alt="Kotak Perintah E Menguji Login dan RBAC" width="571">
</p>

**Analisa :** mahasiswa1 berhasil login dan halaman utama menampilkan klaim minimum, yaitu email, username, sub, dan role viewer. Token tidak ditampilkan.

<p align="center">
  <img src="images/19-kotak-perintah-e-menguji-login-dan-rbac.png" alt="Kotak Perintah E Menguji Login dan RBAC" width="550">
</p>

**Analisa :** mahasiswa1 dapat mengakses /viewer dengan hasil PASS karena memiliki role viewer.

<p align="center">
  <img src="images/20-kotak-perintah-e-menguji-login-dan-rbac.png" alt="Kotak Perintah E Menguji Login dan RBAC" width="487">
</p>

**Analisa :** mahasiswa1 ditolak pada /admin dengan pesan forbidden dan required_role admin. Identitasnya sah, tetapi tidak memiliki wewenang.

<p align="center">
  <img src="images/21-kotak-perintah-e-menguji-login-dan-rbac.png" alt="Kotak Perintah E Menguji Login dan RBAC" width="550">
</p>

**Analisa :** adminlab dapat mengakses /viewer dengan hasil PASS.

<p align="center">
  <img src="images/22-kotak-perintah-e-menguji-login-dan-rbac.png" alt="Kotak Perintah E Menguji Login dan RBAC" width="590">
</p>

**Analisa :** setelah login, identitas adminlab menampilkan role admin dan viewer. Kedua role ini menjadi dasar adminlab untuk mengakses endpoint /viewer dan /admin.

<p align="center">⬜ <strong>Gambar belum ditambahkan:</strong> adminlab pada /admin (200)</p>

### Kotak Perintah F — Menjalankan Negative Test

<p align="center">
  <img src="images/23-kotak-perintah-f-menjalankan-negative-te.png" alt="Kotak Perintah F Menjalankan Negative Test" width="800">
</p>

**Analisa :** seluruh pengujian menghasilkan PASS dengan jumlah kegagalan 0. Akses tanpa sesi diarahkan ke login (302), redirect URI tidak terdaftar ditolak (400), permintaan tanpa PKCE ditolak dengan invalid_request, dan Direct Access Grant tidak dapat digunakan.

### Kotak Perintah G — Hardening dan Persistensi

<p align="center">
  <img src="images/24-kotak-perintah-g-hardening-dan-persisten.png" alt="Kotak Perintah G Hardening dan Persistensi" width="800">
</p>

**Analisa :** aplikasi berjalan dengan UID dan GID 10001. Hasil docker inspect menunjukkan ReadOnly=true, CapDrop=["ALL"], batas 100 proses, dan memori 268435456 byte (256 MB).

<p align="center">
  <img src="images/25-kotak-perintah-g-hardening-dan-persisten.png" alt="Kotak Perintah G Hardening dan Persistensi" width="800">
</p>

**Analisa :** penulisan ke root filesystem gagal dengan pesan Read-only file system, sehingga kontrol read-only terbukti aktif.

<p align="center">
  <img src="images/26-kotak-perintah-g-hardening-dan-persisten.png" alt="Kotak Perintah G Hardening dan Persistensi" width="800">
</p>

**Analisa :** penulisan ke /tmp berhasil (OK). Query database menunjukkan 2 realm (master dan devsecops-lab), dan metadata OIDC realm tetap dapat diakses, ditandai dengan pesan Realm tersedia.

### Kotak Perintah H — Mengumpulkan Evidence

<p align="center">
  <img src="images/27-kotak-perintah-h-mengumpulkan-evidence.png" alt="Kotak Perintah H Mengumpulkan Evidence" width="800">
</p>

**Analisa :** collect-evidence.sh menghasilkan PASS. Folder reports berisi status container, konfigurasi, log, hasil negative test, metadata OIDC, dan checksum sumber. Selanjutnya dibuat manifest SHA-256 untuk memeriksa keutuhan evidence.

### Kotak Perintah I — Cleanup

Perintah docker compose down --remove-orphans dijalankan setelah seluruh pengujian selesai, tanpa menghapus volume database.

<p align="center">⬜ <strong>Gambar belum ditambahkan:</strong> hasil docker compose down --remove-orphans</p>

## Latihan Mandiri

### Latihan 1

> **Soal:** Tambahkan role auditor yang hanya dapat mengakses endpoint /audit. Buktikan matriks allow/deny untuk ketiga akun.

Role realm auditor ditambahkan beserta akun auditorlab, dan pada app.py ditambahkan endpoint berikut:

```python
@app.get("/audit")
@require_role("auditor")
def audit():
    return jsonify(result="PASS", message="Role auditor diterima.",
                   user=current_user()["preferred_username"])
```

<p align="center">
  <img src="images/28-latihan-1.png" alt="latihan 1" width="351">
</p>

**Analisa :** mahasiswa1 ditolak pada /audit karena tidak memiliki role auditor.

<p align="center">
  <img src="images/29-latihan-1.png" alt="latihan 1" width="392">
</p>

**Analisa :** adminlab juga ditolak pada /audit. Role admin tidak otomatis memberikan hak auditor.

<p align="center">
  <img src="images/30-latihan-1.png" alt="latihan 1" width="602">
</p>

**Analisa :** auditorlab berhasil mengakses /audit dengan hasil PASS.

<p align="center">
  <img src="images/31-latihan-1.png" alt="latihan 1" width="427">
</p>

**Analisa :** auditorlab ditolak pada /viewer karena hanya diberi tugas audit.

| Akun | /viewer | /admin | /audit |
| --- | --- | --- | --- |
| mahasiswa1 (viewer) | Allow (200) | Deny (403) | Deny (403) |
| adminlab (admin, viewer) | Allow (200) | Allow* | Deny (403) |
| auditorlab (auditor) | Deny (403) | Deny* | Allow (200) |

Tanda * berarti keputusan berdasarkan aturan role pada kode dan belum ditunjukkan dengan gambar. Matriks ini sesuai prinsip default deny, yaitu akses hanya diberikan jika akun memiliki role yang diminta endpoint. Pemisahan role auditor juga mendukung separation of duties.

### Latihan 2

> **Soal:** Ubah access token lifespan menjadi 60 detik. Jelaskan perbedaan antara expiration access token, sesi Flask, dan sesi SSO Keycloak.

<p align="center">
  <img src="images/32-latihan-2.png" alt="latihan 2" width="765">
</p>

**Analisa :** pada Realm settings tab Tokens, Access Token Lifespan diubah menjadi 1 menit (60 detik).

<p align="center">
  <img src="images/33-latihan-2.png" alt="latihan 2" width="800">
</p>

**Analisa :** menu Sessions menampilkan sesi SSO aktif milik auditorlab pada client flask-app, lengkap dengan waktu mulai dan akses terakhir.

<p align="center">⬜ <strong>Gambar belum ditambahkan:</strong> mahasiswa1 masih dapat membuka /viewer setelah lebih dari 60 detik</p>

Expiration access token adalah masa berlaku token untuk mengakses API, yaitu 60 detik. Sesi Flask adalah status login pada aplikasi yang disimpan dalam cookie bertanda tangan, dengan masa berlaku 900 detik sejak login. Sesi SSO Keycloak adalah status login pada Identity Provider, dengan batas idle 900 detik dan maksimum 8 jam.

Ketiganya berdiri sendiri. Karena aplikasi memeriksa role yang tersimpan di sesi Flask, halaman yang dilindungi tetap dapat dibuka walaupun access token sudah kedaluwarsa. Selama sesi SSO masih aktif, pengguna yang logout lokal dapat masuk lagi tanpa password. Karena itu pencabutan akses harus memperhatikan ketiga masa berlaku tersebut.

### Latihan 3

> **Soal:** Tambahkan user ke group kelas-a, petakan role melalui group, lalu bandingkan kemudahan audit dengan direct role assignment.

<p align="center">
  <img src="images/34-latihan-3.png" alt="latihan 3" width="800">
</p>

**Analisa :** user mahasiswa1 dimasukkan ke group kelas-a melalui menu Join groups.

<p align="center">
  <img src="images/35-latihan-3.png" alt="latihan 3" width="800">
</p>

**Analisa :** group kelas-a dipetakan ke role viewer, sehingga seluruh anggota group mewarisi role tersebut.

<p align="center">
  <img src="images/36-latihan-3.png" alt="latihan 3" width="800">
</p>

**Analisa :** mahasiswa1 dapat mengakses /viewer. Karena mahasiswa1 juga masih memiliki direct role viewer, gambar ini saja belum membuktikan bahwa akses berasal dari group. Bukti pewarisan terlihat pada kolom Inherited role di hasil access review (latihan 8).

| Kriteria | Direct role | Role melalui group |
| --- | --- | --- |
| Asal hak | Langsung terlihat pada user | Ditelusuri dari user ke group lalu role |
| Audit banyak user | Diperiksa satu per satu | Cukup periksa role group dan anggotanya |
| Perubahan peran | Banyak perubahan manual | Tambah atau keluarkan dari group |
| Risiko | Hak tidak konsisten | Kesalahan role group berdampak ke semua anggota |

Untuk pengguna yang banyak, role melalui group lebih mudah diaudit, asalkan role turunan ikut ditampilkan. Direct role sebaiknya hanya dipakai untuk pengecualian.

### Latihan 4

> **Soal:** Lakukan callback dengan nilai state acak. Catat status HTTP tanpa merekam token atau cookie.

<p align="center">
  <img src="images/37-latihan-4.png" alt="latihan 4" width="800">
</p>

**Analisa :** permintaan ke /callback dengan code dan state buatan menghasilkan HTTP 400 BAD REQUEST dengan pesan oidc_request_rejected. Authlib membandingkan state dengan nilai yang dibuat saat login; karena tidak cocok, proses dihentikan sebelum penukaran token. Kontrol ini mencegah CSRF pada callback. Tidak ada token maupun nilai cookie yang terekam.

### Latihan 5

> **Soal:** Ubah satu karakter pada ID Token di lingkungan pengujian terpisah dan jelaskan mengapa signature validation harus gagal.

Pengujian menggunakan scripts/tamper_test.py dengan kunci RSA sementara dan token tiruan, sehingga tidak ada token asli yang dipakai. Perintahnya: docker compose exec -T app python - < scripts/tamper_test.py

<p align="center">⬜ <strong>Gambar belum ditambahkan:</strong> hasil tamper_test.py</p>

Signature RS256 dihitung dari header dan payload menggunakan private key penerbit. Jika satu karakter diubah, hash SHA-256 dari isi token berbeda, atau signature tidak lagi sah, sehingga verifikasi dengan public key harus gagal. Penyerang tidak dapat membuat signature baru tanpa private key. Token yang hanya bisa didekode belum tentu dapat dipercaya.

### Latihan 6

> **Soal:** Rancang migrasi dari HTTP start-dev menuju deployment lingkungan produksi dengan reverse proxy TLS, secret manager, backup, metrics, dan minimal dua instance.

<p align="center">
  <img src="images/38-latihan-6.png" alt="latihan 6" width="800">
</p>

| Komponen | Rancangan |
| --- | --- |
| Mode Keycloak | kc.sh build, lalu start --optimized |
| Reverse proxy TLS | nginx TLS 1.2/1.3; KC_PROXY_HEADERS=xforwarded; /admin tidak dibuka publik |
| Secret manager | Secret dirender saat runtime, dirotasi, tidak masuk Git atau image |
| Dua instance | Dua Keycloak dengan database bersama, cluster cache, dan sticky session |
| Backup | Backup harian terenkripsi dan arsip WAL; uji restore berkala |
| Metrics | Prometheus mengambil :9000/metrics melalui jaringan internal |

Urutan migrasi: menyiapkan domain, sertifikat, secret, dan database produksi; mengekspor konfigurasi realm tanpa user uji; menguji di staging; mengubah issuer dan redirect URI ke HTTPS serta mengaktifkan SESSION_COOKIE_SECURE; lalu melakukan cutover dengan rencana rollback. Dua instance pada satu host belum menjamin high availability; diperlukan minimal dua host serta database yang redundan. Bagian ini berupa rancangan dan tidak dijalankan.

### Latihan 7

> **Soal:** Jelaskan risiko penggunaan wildcard redirect URI, fullScopeAllowed, Direct Access Grant, dan client secret bersama.

<p align="center">
  <img src="images/39-latihan-7.png" alt="latihan 7" width="800">
</p>

**Analisa :** hasil negative test menunjukkan redirect URI tidak terdaftar, permintaan tanpa PKCE, dan Direct Access Grant ditolak.

| Konfigurasi | Risiko | Mitigasi |
| --- | --- | --- |
| Wildcard redirect URI | Authorization code dapat dikirim ke alamat yang dikuasai penyerang | Redirect URI eksak |
| fullScopeAllowed: true | Token membawa semua role user sehingga dampak kebocoran meluas | Set false dan gunakan scope mapping |
| Direct Access Grant | Aplikasi memegang password pengguna dan membuka jalan password guessing | Matikan; gunakan Authorization Code + PKCE |
| Client secret bersama | Satu kebocoran berdampak ke semua aplikasi dan pelaku sulit ditelusuri | Secret berbeda per aplikasi dan lingkungan, dirotasi |

### Latihan 8

> **Soal:** Buat access review sederhana yang menampilkan user, group, direct role, inherited role, owner, waktu tinjau, serta keputusan retain/revoke.

<p align="center">
  <img src="images/40-latihan-8.png" alt="latihan 8" width="800">
</p>

**Analisa :** access review dilakukan pada 14 Desember 2026 pukul 16:15:29 WIB dengan owner Moch Ridho Nur Mahendra Putra. Terlihat mahasiswa1 memiliki direct role admin yang tidak sesuai dengan tugas mahasiswa. Keluaran script menuliskan RETAIN, tetapi berdasarkan prinsip least privilege keputusan yang benar untuk role admin tersebut adalah REVOKE.

| User | Group | Direct role | Inherited | Keputusan |
| --- | --- | --- | --- | --- |
| adminlab | - | admin, viewer | - | Retain |
| auditorlab | - | auditor, default-roles-devsecops-lab | - | Retain |
| mahasiswa1 | kelas-a | admin | - | Revoke |
| mahasiswa1 | kelas-a | viewer | viewer | Revoke direct (sudah dari group) |

<p align="center">⬜ <strong>Gambar belum ditambahkan:</strong> access review setelah role admin mahasiswa1 dicabut</p>

Pencabutan role belum berlaku pada sesi Flask yang sudah ada. Setelah revoke, sesi pengguna perlu diakhiri lalu login ulang agar role yang baru terbaca.

## Tabel Verifikasi PASS/FAIL

| ID | Kontrol atau skenario | Kriteria PASS | Bukti hasil pengujian | Hasil |
| --- | --- | --- | --- | --- |
| IAM-01 | PostgreSQL tidak memiliki port host | Tidak ada mapping 5432 | docker compose ps: hanya 5432/tcp internal | PASS |
| IAM-02 | Keycloak dan app hanya pada loopback | Host IP 127.0.0.1 | Port 5000, 8080, 9000 pada 127.0.0.1 | PASS |
| IAM-03 | Realm dapat direproduksi | Realm devsecops-lab tersedia | validate-lab.sh PASS; metadata realm dapat diakses | PASS |
| IAM-04 | Redirect URI eksak | URI penyerang ditolak (400) | Negative test | PASS |
| IAM-05 | PKCE S256 diwajibkan | Permintaan tanpa challenge ditolak | Negative test: invalid_request | PASS |
| IAM-06 | Direct Access Grant dimatikan | HTTP 400/401 | Negative test | PASS |
| IAM-07 | State/nonce diverifikasi | Callback tidak sah ditolak | curl callback: 400 oidc_request_rejected (nonce tidak diuji terpisah) | PASS |
| IAM-08 | Viewer berhak membaca | HTTP 200 | mahasiswa1 /viewer berhasil | PASS |
| IAM-09 | Viewer tidak menjadi admin | HTTP 403 | mahasiswa1 /admin ditolak; lalu access review menemukan role admin | PASS* |
| IAM-10 | Admin aplikasi memperoleh akses minimum | Viewer dan Admin 200 | /viewer berhasil; gambar /admin belum ada | Belum lengkap |
| IAM-11 | Token tidak menjadi evidence | Tidak ada token/secret utuh | Tidak ada token; potongan password pada satu gambar sudah dipotong | PASS* |
| IAM-12 | Aplikasi diperkeras | Non-root, read-only, cap drop, limit | id, docker inspect, touch ditolak | PASS |
| IAM-13 | State persisten | Realm tetap tersedia | Query realm_count = 2 dan metadata realm tersedia (perintah restart tidak tampak) | PASS* |
| IAM-14 | Logout dipahami secara tepat | Perbedaan perilaku dapat dijelaskan | Penjelasan pada evaluasi nomor 5 | PASS |

Keterangan PASS*: IAM-09 berlaku pada saat pengujian; role admin pada mahasiswa1 harus dicabut lalu diuji ulang. IAM-11: password lab yang sempat terekam sebaiknya diganti. IAM-13: sertakan gambar perintah docker compose restart keycloak sebagai bukti tambahan.

## Evaluasi dan Latihan Mandiri

### 1. Apa perbedaan autentikasi dan otorisasi?

Autentikasi membuktikan siapa pengguna, sedangkan otorisasi menentukan apa yang boleh dilakukannya. Pada lab ini login mahasiswa1 adalah autentikasi. Penolakan mahasiswa1 di /admin dengan 403 adalah keputusan otorisasi: identitasnya sah, tetapi tidak berwenang.

### 2. Mengapa Authorization Code Flow lebih aman daripada meminta password langsung ke aplikasi?

Password hanya diketik di Keycloak sehingga aplikasi tidak pernah memegangnya. Aplikasi menerima authorization code sekali pakai yang ditukar lewat jalur server, dan PKCE membuat code curian tidak dapat ditukar tanpa code_verifier. MFA dan kebijakan password juga cukup diterapkan di satu tempat.

### 3. Apa yang harus dicek ketika memvalidasi JWT?

Signature dengan kunci publik JWKS sesuai kid, algoritma yang diizinkan (tolak alg none), issuer (iss), audience (aud), waktu berlaku (exp dan nbf), serta nonce untuk ID Token. Role baru boleh dipakai setelah semua pemeriksaan lolos.

### 4. Bagaimana SSO mengurangi beban user tetapi juga menambah risiko konsentrasi identitas?

Pengguna cukup login sekali dan mengingat satu kredensial, sementara admin mengelola akses dari satu tempat. Akibatnya satu akun atau satu server Identity Provider yang diretas atau mati berdampak ke semua aplikasi. Mitigasinya MFA, sesi yang pendek, pemantauan log, pemisahan akun admin, backup, dan high availability.

### 5. Apa strategi logout yang benar pada aplikasi berbasis token?

Hapus sesi lokal, lalu akhiri sesi SSO melalui RP-Initiated Logout, dan cabut refresh token. Aplikasi lain diberi tahu dengan back-channel logout. Access token JWT yang sudah terbit tetap berlaku sampai expired, sehingga masa berlakunya dibuat pendek atau diperiksa dengan introspection. Logout lokal saja tidak cukup karena pengguna dapat masuk lagi tanpa password.

## Analisis

### Masalah yang muncul dan cara diagnosis

Saat access review, mahasiswa1 ternyata memiliki direct role admin, padahal pada pengujian sebelumnya ia ditolak di /admin. Diagnosis dilakukan dengan script access_review.py yang membandingkan group, direct role, dan inherited role setiap user. Penyebabnya adalah penetapan role admin langsung pada user. Perbaikannya: cabut role tersebut, akhiri sesi pengguna, login ulang, lalu pastikan /admin kembali menghasilkan 403.

### Risiko keamanan dan operasional

Risiko utama adalah privilege creep, yaitu hak berlebih yang tertinggal tanpa disadari. Role disalin ke sesi aplikasi saat login, sehingga perubahan role tidak langsung berlaku. Mode start-dev memakai HTTP tanpa TLS, dan file .env menyimpan secret dalam bentuk teks.

### Rekomendasi untuk production-like environment

Gunakan start dengan TLS di reverse proxy, secret manager, minimal dua instance, backup terenkripsi yang diuji restore, metrics dan alert, MFA untuk admin, pemberian role melalui group, serta access review berkala.

## Troubleshooting

| Gejala | Diagnosis | Tindakan |
| --- | --- | --- |
| generate-env.sh: .env sudah ada | ls -l .env | Pakai file yang ada; hapus hanya jika volume lab juga direset |
| Aplikasi gagal start (No module named requests) | docker compose logs app | Tambahkan requests pada requirements.txt, lalu build ulang |
| roles kosong, semua endpoint 403 | Lihat klaim pada halaman utama | Masukkan realm role ke ID Token dengan protocol mapper |
| Realm tidak berubah setelah JSON diedit | Periksa log import | Ubah lewat Admin Console, atau reset volume bila data boleh hilang |

## Kesimpulan

Berdasarkan praktikum Bab 9, Keycloak berhasil digunakan sebagai Identity Provider untuk aplikasi Flask melalui OpenID Connect Authorization Code Flow dengan PKCE S256. Pengujian menunjukkan bahwa autentikasi yang berhasil tidak sama dengan otorisasi yang berhasil, karena setiap endpoint tetap memeriksa role dan menolak akses yang tidak sesuai.

Kontrol tambahan seperti redirect URI eksak, penolakan Direct Access Grant, pemeriksaan state, serta hardening container (user non-root, read-only filesystem, dan penghapusan capability) membantu mengurangi risiko keamanan. Pengelolaan role melalui group mempermudah audit, dan access review berkala diperlukan agar hak berlebih dapat ditemukan lalu dicabut.
