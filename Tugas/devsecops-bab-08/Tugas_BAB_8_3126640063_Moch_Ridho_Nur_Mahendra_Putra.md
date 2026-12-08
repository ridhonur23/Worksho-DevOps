# Tugas Praktikum Workshop DevOps — Bab 8
## Hardening Container, Secrets, Trivy, dan Private Registry

![Logo PENS](images/image1.png)

- **Mata Kuliah:** Workshop DevOps (Bab 8)
- **Dosen Pengampu:** Dr. Ferry Astika Saputra, ST, M.Sc
- **Disusun Oleh:** Moch Ridho Nur Mahendra Putra (`3126640063`)
- **Program Studi:** D4 - LJ Teknik Informatika — Politeknik Elektronika Negeri Surabaya (2026)

---

## Daftar Berkas & Komponen Praktikum

| Kotak | Nama file | Fungsi |
|---:|---|---|
| 1 | `.env.example` | Template identitas dan credential sintetis registry |
| 2 | `.gitignore` | Mencegah secret, private key, dan laporan lokal masuk Git |
| 3 | `.dockerignore` | Mengecilkan build context dan mencegah data sensitif masuk image |
| 4 | `app/requirements.txt` | Dependency Python yang dipin |
| 5 | `app/app.py` | Aplikasi Flask untuk pengujian hardening dan secret mount |
| 6 | `app/Dockerfile` | Multi-stage build dan user non-root |
| 7 | `secrets/app_secret.txt.example` | Contoh format secret tanpa nilai aktif |
| 8 | `compose.yaml` | Hardening runtime aplikasi dan registry TLS |
| 9 | `scripts/generate-registry-assets.sh` | Membuat sertifikat serta akun registry bcrypt |
| 10 | `scripts/scan-image.sh` | Scan image, konfigurasi, secret, SBOM, dan security gate |
| 11 | `scripts/push-registry.sh` | Push hanya setelah gate lulus dan verifikasi registry |
| 12 | `scripts/verify-hardening.sh` | Negative test terhadap identity, filesystem, capability, secret, dan registry |

---

## Kotak Perintah A — Menyiapkan Direktori Bab 8

```bash
mkdir -p ~/docker-lab/bab-8/{app,secrets,registry/certs,registry/auth,scripts,reports}
cd ~/docker-lab/bab-8
chmod 700 secrets registry registry/certs registry/auth
touch reports/.gitkeep
```

![Kotak Perintah A — Menyiapkan Direktori Bab 8](images/image2.png)

**Analisa:** Dilakukan pembuatan struktur direktori awal untuk proyek praktikum Bab 8 menggunakan perintah `mkdir` dan `tree` pada terminal Ubuntu. Direktori dibuat secara terorganisir berdasarkan kebutuhan proyek, meliputi folder `app`, `registry`, `reports`, `scripts`, dan `secrets`. Selain itu, folder `registry` memiliki subfolder `auth` dan `certs`.

---

## Kotak Script 1 — File `.env.example`

> **Nama file:** `.env.example`  
> **Lokasi:** `~/docker-lab/bab-8/.env.example`

```dotenv
APP_IMAGE=pens-web:1.0
REGISTRY_HOST=localhost:5000
REGISTRY_USER=labpublisher
REGISTRY_PASSWORD=registrypass123
```

![Kotak Script 1 — File .env](images/image3.png)

**Analisa:** Dilakukan pembuatan dan pemeriksaan file `.env` yang berisi konfigurasi environment variable untuk proyek praktikum Bab 8. File ini memuat nama image aplikasi, alamat Docker Registry, username, dan password yang digunakan untuk proses autentikasi.

**Aktifkan konfigurasi lokal:**

```bash
cp .env.example .env
chmod 600 .env
```

![Aktifkan konfigurasi lokal](images/image4.png)

**Analisa:** Dilakukan penyalinan file `.env.example` menjadi `.env` menggunakan perintah `cp`. Selanjutnya, permission file `.env` diatur menjadi `600` menggunakan perintah `chmod` agar hanya pemilik file yang dapat membaca dan mengubahnya.

---

## Kotak Script 2 — File `.gitignore`

> **Nama file:** `.gitignore`  
> **Lokasi:** `~/docker-lab/bab-8/.gitignore`

```gitignore
.env
secrets/*.txt
!secrets/*.txt.example
registry/auth/*
registry/certs/*
reports/*
!reports/.gitkeep
*.tar
*.log
```

![Kotak Script 2 — File .gitignore](images/image5.png)

**Analisa:** Dilakukan pembuatan dan konfigurasi file `.gitignore` untuk mengatur file dan direktori yang tidak perlu diunggah ke repositori GitHub. Beberapa file yang dikecualikan antara lain `.env`, file secret, sertifikat TLS, hasil laporan, file berformat `.tar`, dan log. Selain itu, file contoh secret (`*.txt.example`) tetap diizinkan untuk disimpan dalam repositori.

---

## Kotak Script 3 — File `.dockerignore`

> **Nama file:** `.dockerignore`  
> **Lokasi:** `~/docker-lab/bab-8/.dockerignore`

```dockerignore
.git
.gitignore
.env
secrets/
registry/
reports/
scripts/
compose.yaml
**/__pycache__/
**/*.py[cod]
**/*.log
**/*.tar
```

![Kotak Script 3 — File .dockerignore](images/image6.png)

**Analisa:** Dilakukan pembuatan dan konfigurasi file `.dockerignore` untuk mengecilkan ukuran *build context* serta mencegah file sensitif (seperti `.env`, `secrets/`, `registry/`, `reports/`, `scripts/`, dan arsip `.tar`) ikut terbawa masuk ke dalam tahap *build* image Docker.

---

## Kotak Script 4 — File `app/requirements.txt`

> **Nama file:** `requirements.txt`  
> **Lokasi:** `~/docker-lab/bab-8/app/requirements.txt`

```text
Flask==3.1.3
gunicorn==26.2.0
```

![Kotak Script 4 — File app/requirements.txt](images/image7.png)

**Analisa:** Dilakukan pembuatan file `requirements.txt` yang berisi daftar library Python yang dibutuhkan oleh aplikasi. Terdapat dua dependensi yang digunakan, yaitu `Flask==3.1.3` sebagai framework untuk membangun aplikasi web dan `gunicorn==26.2.0` sebagai server WSGI untuk menjalankan aplikasi. Penentuan versi dependensi bertujuan agar lingkungan aplikasi memiliki library yang sesuai dan konsisten saat proses instalasi maupun deployment menggunakan Docker.

---

## Kotak Script 5 — File `app/app.py`

> **Nama file:** `app.py`  
> **Lokasi:** `~/docker-lab/bab-8/app/app.py`

```python
import os
from pathlib import Path

from flask import Flask, jsonify


app = Flask(__name__)
SECRET_PATH = Path("/run/secrets/app_secret")
MIN_SECRET_BYTES = 32


def secret_ready() -> bool:
    """Secret siap bila dapat dibaca UID aplikasi dan cukup panjang."""
    try:
        return len(SECRET_PATH.read_bytes().strip()) >= MIN_SECRET_BYTES
    except OSError:
        return False


@app.get("/")
def index():
    return jsonify(
        service="pens-web",
        status="running",
        uid=os.getuid(),
        gid=os.getgid(),
        secret_ready=secret_ready(),
    )


@app.get("/health")
def health():
    if not secret_ready():
        return jsonify(status="degraded", reason="secret_unavailable"), 503
    return jsonify(status="ok"), 200
```

![Kotak Script 5 — File app/app.py](images/image8.png)

**Analisa:** Dilakukan pembuatan file `app.py` sebagai kode utama aplikasi web menggunakan framework Flask. Aplikasi dilengkapi dengan fungsi `secret_ready()` untuk memeriksa ketersediaan dan panjang secret (minimal 32 byte) yang digunakan oleh aplikasi. Selain itu, terdapat endpoint `/` untuk menampilkan informasi status aplikasi, UID, GID, dan status secret, serta endpoint `/health` untuk memeriksa kondisi kesehatan aplikasi. Jika secret tidak tersedia atau tidak dapat dibaca, aplikasi akan memberikan status `degraded` dengan kode HTTP `503`.

---

## Kotak Script 6 — File `app/Dockerfile`

> **Nama file:** `Dockerfile`  
> **Lokasi:** `~/docker-lab/bab-8/app/Dockerfile`

```dockerfile
# syntax=docker/dockerfile:1

FROM python:3.11.18-slim AS builder

ENV PIP_DISABLE_PIP_VERSION_CHECK=1     PIP_NO_CACHE_DIR=1

WORKDIR /build

COPY app/requirements.txt ./requirements.txt

RUN python -m venv /opt/venv     && /opt/venv/bin/pip install --no-cache-dir --requirement requirements.txt


FROM python:3.11.18-slim AS runtime

ARG APP_UID=10001
ARG APP_GID=10001

ENV PATH="/opt/venv/bin:${PATH}"     PYTHONDONTWRITEBYTECODE=1     PYTHONUNBUFFERED=1

RUN groupadd --gid "${APP_GID}" appgroup     && useradd         --uid "${APP_UID}"         --gid "${APP_GID}"         --no-create-home         --shell /usr/sbin/nologin         appuser

WORKDIR /app

COPY --from=builder /opt/venv /opt/venv
COPY --chown=10001:10001 app/app.py ./app.py

USER 10001:10001

EXPOSE 8080

HEALTHCHECK --interval=10s --timeout=3s --start-period=5s --retries=3     CMD ["python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8080/health', timeout=2)"]

CMD ["gunicorn", "--bind=0.0.0.0:8080", "--workers=2", "--threads=2", "--worker-tmp-dir=/tmp", "--access-logfile=-", "--error-logfile=-", "app:app"]
```

![Kotak Script 6 — File app/Dockerfile](images/image9.png)

**Analisa:** Dilakukan pembuatan `app/Dockerfile` dengan pendekatan *multi-stage build* yang memisahkan tahap instalasi dependensi (`builder`) dari image runtime (`runtime`). Aplikasi dijalankan menggunakan akun non-root numerik (`10001:10001`) dengan `--no-create-home` dan shell `/usr/sbin/nologin`, mengekspos port `8080`, serta dilengkapi konfigurasi `HEALTHCHECK` menuju endpoint `/health`.

---

## Kotak Script 7 — File `secrets/app_secret.txt.example`

> **Nama file:** `app_secret.txt.example`  
> **Lokasi:** `~/docker-lab/bab-8/secrets/app_secret.txt.example`

```text
GANTI_DENGAN_NILAI_ACAK_KHUSUS_LAB
```

```bash
chmod 700 secrets
openssl rand -hex 32 > secrets/app_secret.txt
chmod 444 secrets/app_secret.txt
```

![Kotak Script 7 — Template Secret](images/image10.png)

![Kotak Script 7 — Pembuatan Secret dan Permission](images/image11.png)

**Analisa:** Dilakukan pembuatan file `app_secret.txt.example` sebagai contoh format penyimpanan secret aplikasi. Selanjutnya, dibuat file `app_secret.txt` yang berisi nilai acak menggunakan perintah `openssl rand -hex 32`. Permission folder `secrets` diatur menjadi `700`, sedangkan file secret diatur menjadi `444` agar hanya dapat dibaca tanpa izin perubahan sekaligus tetap dapat diakses oleh UID non-root (`10001`) di dalam container melalui *bind mount*.

---

## Kotak Script 8 — File `compose.yaml`

> **Nama file:** `compose.yaml`  
> **Lokasi:** `~/docker-lab/bab-8/compose.yaml`

```yaml
services:
  app:
    build:
      context: .
      dockerfile: app/Dockerfile
    image: ${APP_IMAGE}
    user: "10001:10001"
    init: true
    read_only: true
    tmpfs:
      - /tmp:rw,noexec,nosuid,size=64m,mode=1777
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 100
    cpus: 0.50
    mem_limit: 256m
    memswap_limit: 256m
    secrets:
      - app_secret
    ports:
      - "127.0.0.1:8088:8080"
    networks:
      - app-net
    healthcheck:
      test:
        - CMD
        - python
        - -c
        - "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8080/health', timeout=2)"
      interval: 10s
      timeout: 3s
      retries: 3
      start_period: 5s
    restart: unless-stopped

  registry:
    image: registry:3.1.1
    environment:
      REGISTRY_HTTP_ADDR: 0.0.0.0:5000
      REGISTRY_HTTP_TLS_CERTIFICATE: /certs/domain.crt
      REGISTRY_HTTP_TLS_KEY: /certs/domain.key
      REGISTRY_AUTH: htpasswd
      REGISTRY_AUTH_HTPASSWD_REALM: DevSecOps Registry
      REGISTRY_AUTH_HTPASSWD_PATH: /auth/htpasswd
      REGISTRY_STORAGE_DELETE_ENABLED: "false"
      OTEL_TRACES_EXPORTER: none
    read_only: true
    tmpfs:
      - /tmp:rw,noexec,nosuid,size=32m
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    ports:
      - "127.0.0.1:5000:5000"
    volumes:
      - registry-data:/var/lib/registry
      - ./registry/certs/domain.crt:/certs/domain.crt:ro
      - ./registry/certs/domain.key:/certs/domain.key:ro
      - ./registry/auth/htpasswd:/auth/htpasswd:ro
    networks:
      - registry-net
    restart: unless-stopped

  trivy:
    image: aquasec/trivy:0.74.0
    profiles:
      - tools
    read_only: true
    tmpfs:
      - /tmp:rw,noexec,nosuid,size=64m
    volumes:
      - .:/workspace:ro
      - trivy-cache:/root/.cache
    security_opt:
      - no-new-privileges:true

secrets:
  app_secret:
    file: ./secrets/app_secret.txt

volumes:
  registry-data:
  trivy-cache:

networks:
  app-net: {}
  registry-net: {}
```

![Kotak Script 8 — File compose.yaml](images/image12.png)

**Analisa:** Dilakukan pembuatan dan konfigurasi file `compose.yaml` untuk mengatur layanan aplikasi dan Docker Registry menggunakan Docker Compose. Pada layanan `app`, diterapkan beberapa pengamanan seperti `read_only`, `cap_drop: ALL`, `no-new-privileges`, pembatasan CPU dan memori, serta penggunaan user non-root dengan UID dan GID `10001`. Selain itu, dikonfigurasi port aplikasi, secret, jaringan, dan healthcheck untuk memantau kondisi container. Sementara itu, layanan `registry` menggunakan image `registry:3.1.1` dengan konfigurasi TLS dan autentikasi berbasis `htpasswd`.

---

## Kotak Script 9 — File `scripts/generate-registry-assets.sh`

> **Nama file:** `generate-registry-assets.sh`  
> **Lokasi:** `~/docker-lab/bab-8/scripts/generate-registry-assets.sh`

![Kotak Script 9 — File scripts/generate-registry-assets.sh](images/image13.png)

**Analisa:** Dilakukan pembuatan script `generate-registry-assets.sh` untuk mengotomatisasi proses persiapan kebutuhan keamanan Docker Registry. Script diawali dengan pemeriksaan keberadaan file `.env`, ketersediaan OpenSSL, serta variabel username dan password Registry. Selanjutnya, script membuat direktori `registry/certs` dan `registry/auth`, kemudian memeriksa apakah aset sertifikat dan autentikasi sudah tersedia agar tidak tertimpa secara tidak sengaja sebelum membuat sertifikat *self-signed* RSA 3072-bit dengan SAN `localhost` dan `127.0.0.1` serta akun `htpasswd`.

---

## Kotak Script 10 — File `scripts/scan-image.sh`

> **Nama file:** `scan-image.sh`  
> **Lokasi:** `~/docker-lab/bab-8/scripts/scan-image.sh`

![Kotak Script 10 — File scripts/scan-image.sh](images/image14.png)

**Analisa:** Dilakukan pembuatan script `scan-image.sh` untuk mengotomatisasi proses pemeriksaan keamanan image Docker menggunakan Trivy. Script terlebih dahulu memeriksa file `.env` dan memastikan variabel nama image telah dikonfigurasi. Selanjutnya, image disimpan dalam format arsip `.tar` dan identitas image dicatat sebagai referensi. Proses pemindaian mencakup pemeriksaan kerentanan (*vulnerability*), kebocoran secret, kesalahan konfigurasi (*misconfiguration*), serta pembuatan SBOM dalam format CycloneDX. Hasil pemeriksaan disimpan dalam folder `reports` sebagai dokumentasi dan bahan evaluasi keamanan image sebelum digunakan atau didistribusikan.

---

## Kotak Script 11 — File `scripts/push-registry.sh`

> **Nama file:** `push-registry.sh`  
> **Lokasi:** `~/docker-lab/bab-8/scripts/push-registry.sh`

![Kotak Script 11 — File scripts/push-registry.sh](images/image15.png)

**Analisa:** Dilakukan pembuatan script `push-registry.sh` untuk mengotomatisasi proses pengiriman (*push*) image Docker ke Docker Registry lokal. Script dilengkapi dengan pemeriksaan konfigurasi `.env`, status keamanan (*security gate*), serta pencocokan identitas image untuk memastikan image yang dikirim sudah melalui proses pemindaian dan tidak mengalami perubahan. Selain itu, autentikasi Registry menggunakan username dan password yang dikirim melalui standar input (`stdin`) agar kredensial tidak terlihat pada daftar proses. Script juga menerapkan mekanisme logout otomatis ketika proses selesai.

---

## Kotak Script 12 — File `scripts/verify-hardening.sh`

> **Nama file:** `verify-hardening.sh`  
> **Lokasi:** `~/docker-lab/bab-8/scripts/verify-hardening.sh`

![Kotak Script 12 — File scripts/verify-hardening.sh](images/image16.png)

**Analisa:** Dilakukan pembuatan script `verify-hardening.sh` untuk menguji penerapan keamanan (*hardening*) pada container aplikasi Docker. Script melakukan pemeriksaan terhadap penggunaan UID non-root `10001`, pembatasan hak akses penulisan pada filesystem root (*read-only*), serta memastikan direktori `/tmp` tetap dapat digunakan sebagai tempat penyimpanan sementara. Selain itu, dilakukan pemeriksaan Linux capabilities untuk memastikan seluruh capability telah dihapus. Setiap pengujian menghasilkan status `[PASS]` jika konfigurasi sesuai atau `[FAIL]` jika ditemukan ketidaksesuaian.

---

## Hasil Struktur Direktori yang Sudah Dibuat

![Hasil Struktur Direktori](images/image17.png)

**Analisa:** Pemeriksaan keseluruhan struktur direktori dan file proyek Bab 8 menggunakan perintah `tree -a -L 3`. Hasil pemeriksaan menunjukkan bahwa struktur proyek telah tersusun dengan baik, terdiri dari 8 direktori dan 14 file. Komponen yang telah disiapkan meliputi file konfigurasi Docker, kode aplikasi Flask, Dockerfile, file environment, direktori Registry, penyimpanan secret, serta empat script otomatisasi untuk pembuatan aset Registry, pemindaian image, pengiriman image, dan verifikasi keamanan container.

---

## Kotak Perintah B — Izin Eksekusi dan Validasi Statis

```bash
chmod +x scripts/*.sh
bash -n scripts/generate-registry-assets.sh
bash -n scripts/scan-image.sh
bash -n scripts/push-registry.sh
bash -n scripts/verify-hardening.sh
python3 -m py_compile app/app.py
docker compose config --quiet
```

![Kotak Perintah B — Izin Eksekusi dan Validasi Statis](images/image18.png)

**Analisa:** Pemberian izin eksekusi pada seluruh script menggunakan perintah `chmod +x scripts/*.sh`. Selanjutnya, dilakukan validasi sintaks menggunakan `bash -n` terhadap empat file script, yaitu `generate-registry-assets.sh`, `scan-image.sh`, `push-registry.sh`, dan `verify-hardening.sh`. Pemeriksaan kode Python pada `app.py` juga dilakukan menggunakan `python3 -m py_compile`, kemudian dilanjutkan dengan validasi konfigurasi Docker Compose menggunakan `docker compose config --quiet`. Berdasarkan hasil terminal, seluruh perintah berhasil dijalankan tanpa menampilkan pesan kesalahan.

---

## Kotak Perintah C — Membuat Secret, Sertifikat, dan Akun Registry

```bash
chmod 700 registry registry/certs registry/auth
chmod 700 secrets
openssl rand -hex 32 > secrets/app_secret.txt
chmod 444 secrets/app_secret.txt
./scripts/generate-registry-assets.sh
```

![Kotak Perintah C — Membuat Secret, Sertifikat, dan Akun Registry](images/image19.png)

**Analisa:** Pengaturan permission pada direktori `registry`, `registry/certs`, dan `registry/auth` menjadi `700` untuk membatasi akses. Saat pembuatan secret menggunakan `openssl rand -hex 32`, terjadi kendala `Permission denied` karena file `app_secret.txt` sebelumnya memiliki permission `444` sehingga tidak dapat ditulis ulang. Selanjutnya, script `generate-registry-assets.sh` berhasil dijalankan dan menghasilkan sertifikat TLS serta file autentikasi `htpasswd` untuk Docker Registry. Pesan `[PASS] Sertifikat dan htpasswd berhasil dibuat` menunjukkan bahwa proses pembuatan kedua aset tersebut berhasil.

**Periksa mode akhir:**

```bash
stat -c '%a %n' secrets secrets/app_secret.txt   registry registry/certs registry/auth   registry/certs/domain.crt registry/certs/domain.key registry/auth/htpasswd
```

![Periksa mode akhir](images/image20.png)

**Analisa:** Pemeriksaan permission terhadap file secret, sertifikat TLS, dan autentikasi Docker Registry menggunakan perintah `stat`. Hasil pemeriksaan menunjukkan bahwa direktori `secrets`, `registry`, `registry/certs`, dan `registry/auth` telah memiliki permission `700`. File `app_secret.txt` memiliki permission `444`, sertifikat `domain.crt` memiliki permission `644`, serta file private key `domain.key` dan autentikasi `htpasswd` memiliki permission `444` (terlindung oleh direktori induk `0700` dan diperlukan agar proses container non-root tanpa `DAC_OVERRIDE` dapat membacanya melalui bind mount).

**Periksa SAN dan masa berlaku sertifikat:**

```bash
openssl x509   -in registry/certs/domain.crt   -noout   -subject   -issuer   -dates   -ext subjectAltName
```

![Periksa SAN dan masa berlaku sertifikat](images/image21.png)

**Analisa:** Pemeriksaan sertifikat TLS menggunakan perintah `openssl x509` untuk memastikan identitas sertifikat, penerbit, masa berlaku, dan konfigurasi Subject Alternative Name (SAN). Hasil pemeriksaan menunjukkan bahwa sertifikat menggunakan `CN=localhost` dengan organisasi `DevSecOps Lab`. Sertifikat berlaku mulai `8 Desember 2026` hingga `8 Desember 2027`. Selain itu, SAN telah memuat `DNS:localhost` dan `IP Address:127.0.0.1`.

---

## Kotak Perintah D — Memahami Validasi TLS pada Docker Engine

```bash
docker info --format '{{json .RegistryConfig.InsecureRegistryCIDRs}}'
```

![Kotak Perintah D — Validasi TLS Docker Engine](images/image22.png)

**Analisa:** Pemeriksaan konfigurasi Docker Engine menggunakan perintah `docker info` untuk melihat daftar `InsecureRegistryCIDRs`. Hasil pemeriksaan menunjukkan bahwa Docker menggunakan rentang alamat `127.0.0.0/8` dan `::1/128` sebagai jaringan loopback. Konfigurasi ini menunjukkan bahwa akses insecure registry dibatasi pada alamat lokal (`localhost`), sehingga komunikasi Registry untuk pengujian dilakukan pada lingkungan lokal tanpa membuka akses insecure ke jaringan eksternal.

---

## Kotak Perintah E — Build dan Menjalankan Runtime yang Diperkeras

```bash
docker compose build --pull app
docker compose up -d app registry
docker compose ps
```

![Kotak Perintah E — Build Image Aplikasi](images/image23.png)

![Kotak Perintah E — Menjalankan Container & Status Compose](images/image24.png)

**Analisa:** Dilakukan proses pembangunan (*build*) image aplikasi menggunakan perintah `docker compose build --pull app`. Proses berjalan dengan sukses dan menghasilkan image `pens-web:1.0` berdasarkan Dockerfile yang telah dikonfigurasi. Selanjutnya, aplikasi dan Docker Registry dijalankan menggunakan perintah `docker compose up -d app registry`. Hasil pemeriksaan melalui `docker compose ps` menunjukkan bahwa kedua container, yaitu `bab-8-app-1` dan `bab-8-registry-1`, berhasil berjalan dengan status `Up`. Container aplikasi juga menunjukkan status `healthy`, sedangkan aplikasi dan Registry masing-masing menggunakan port lokal `8088` dan `5000`. Hal ini menunjukkan bahwa proses build dan deployment awal berhasil dilakukan.

**Verifikasi response aplikasi:**

```bash
curl --fail --silent --show-error   http://127.0.0.1:8088/   | python3 -m json.tool
```

![Verifikasi response aplikasi](images/image25.png)

**Analisa:** Pengujian akses terhadap aplikasi Flask yang telah berjalan di dalam container Docker menggunakan perintah `curl`. Hasil pengujian menunjukkan bahwa aplikasi berhasil memberikan respons dalam format JSON dengan status `running`. Informasi yang ditampilkan meliputi UID dan GID sebesar `10001`, serta nilai `"secret_ready": true` yang menandakan bahwa file secret berhasil dibaca oleh aplikasi.

---

## Kotak Perintah F — Menjalankan Negative Test Hardening

```bash
./scripts/verify-hardening.sh
```

![Kotak Perintah F — Hasil verify-hardening.sh](images/image26.png)

**Analisa:** Pengujian keamanan container menggunakan script `verify-hardening.sh` untuk memastikan seluruh konfigurasi *security hardening* telah diterapkan dengan benar. Hasil pengujian menunjukkan bahwa seluruh 13 kontrol keamanan berhasil diverifikasi dengan status `[PASS]`. Pemeriksaan mencakup penggunaan user non-root UID `10001`, filesystem root *read-only*, penggunaan `/tmp` melalui `tmpfs`, penghapusan Linux capabilities, penerapan `no-new-privileges`, profil `seccomp`, keamanan secret, pembatasan resource container, serta pemeriksaan health endpoint. Selain itu, Docker Registry berhasil menolak akses anonim dengan `HTTP 401` dan menolak sertifikat dari klien yang tidak memiliki CA tepercaya.

**Periksa konfigurasi runtime efektif sebagai evidence tambahan:**

```bash
docker inspect "$(docker compose ps -q app)"   --format '{{json .HostConfig}}'   > reports/app-hostconfig.json

docker image inspect pens-web:1.0   --format '{{json .Config}}'   > reports/app-image-config.json
```

![Inspect HostConfig](images/image27.png)

![Isi reports/app-hostconfig.json](images/image28.png)

![Inspect Image Config](images/image29.png)

![Isi reports/app-image-config.json](images/image30.png)

---

## Kotak Perintah G — Trivy, SBOM, dan Security Gate

```bash
./scripts/scan-image.sh
```

![Menjalankan scan-image.sh](images/image31.png)

**Kendala yang Ditemukan:**

![Error no space left on device pada Trivy](images/image32.png)

**Perbaikan Konfigurasi (`compose.yaml`):**

Ubah kapasitas `tmpfs` pada layanan `trivy` di `compose.yaml` menjadi `512m`:

![Perubahan tmpfs menjadi 512m pada compose.yaml](images/image33.jpeg)

![Hasil pemindaian Trivy setelah penyesuaian tmpfs](images/image34.png)

**Analisa:** Pada proses pemindaian keamanan image Docker menggunakan Trivy ditemukan kendala `no space left on device` karena kapasitas penyimpanan sementara pada direktori `/tmp` tidak mencukupi saat mengunduh Vulnerability Database. Untuk mengatasi masalah tersebut, dilakukan perubahan konfigurasi pada file `compose.yaml` dengan meningkatkan ukuran `tmpfs` dari `64 MB` menjadi `512 MB`. Selain itu, penyimpanan cache Trivy diarahkan ke volume `/root/.cache` agar data hasil unduhan dapat disimpan secara persisten. Setelah perubahan konfigurasi dilakukan, proses pemindaian dilanjutkan dan Trivy berhasil menjalankan pemeriksaan konfigurasi, secret, serta vulnerability pada image. Namun, hasil akhir *security gate* masih menunjukkan status `[BLOCKED]` karena ditemukan kerentanan kategori `HIGH/CRITICAL` yang dapat diperbaiki.

**Periksa status gate dan checksum:**

```bash
cat reports/gate-status.txt
cat reports/trivy-version.txt
cat reports/scanned-image-id.txt
sha256sum --check reports/SHA256SUMS
```

![Periksa status gate dan checksum](images/image35.png)

**Analisa:** Hasil pemeriksaan menunjukkan file `gate-status.txt` berstatus `BLOCKED`, yang berarti image Docker belum memenuhi kriteria keamanan yang ditetapkan. Versi Trivy yang digunakan adalah `0.74.0`, sedangkan identitas image yang dipindai tercatat dalam file `scanned-image-id.txt` dengan nilai SHA256. Ketika dilakukan pemeriksaan checksum menggunakan perintah `sha256sum --check reports/SHA256SUMS`, muncul pesan `No such file or directory` karena file `SHA256SUMS` belum berhasil dibuat akibat script `scan-image.sh` berhenti lebih awal ketika *security gate* mendeteksi kerentanan kategori `HIGH/CRITICAL`.

---

## Kotak Perintah H — Menguji dan Mengisi Private Registry

```bash
curl --silent   --output /dev/null   --write-out 'HTTP %{http_code}
'   --cacert registry/certs/domain.crt   https://localhost:5000/v2/

./scripts/push-registry.sh
```

![Pengujian HTTP 401 pada Registry](images/image36.png)

![Percobaan push-registry.sh yang diblokir gate](images/image37.png)

**Analisa:** Pengujian keamanan Docker Registry menggunakan perintah `curl` untuk mengakses endpoint `https://localhost:5000/v2/` tanpa menyertakan autentikasi. Hasil pengujian menunjukkan respons `HTTP 401`, yang menandakan bahwa Registry berhasil menolak akses anonim dan mewajibkan pengguna melakukan autentikasi sebelum mengakses layanan. Selanjutnya, dilakukan percobaan pengiriman image menggunakan script `push-registry.sh`. Namun, proses pengiriman ditolak dengan pesan `[BLOCKED] Image belum lulus security gate.`

---

## Kotak Perintah I — Membuktikan Secret Tidak Masuk Image

```bash
docker history --no-trunc pens-web:1.0 > reports/docker-history.txt

if grep -qF -f secrets/app_secret.txt reports/docker-history.txt; then
  echo "[FAIL] Nilai secret ditemukan pada history image."
else
  echo "[PASS] Nilai secret tidak ditemukan pada history image."
fi

docker run --rm -i   --network none   --entrypoint sh   pens-web:1.0   -c 'read -r s
      if grep -rqsF -- "$s" /app /opt /etc /usr/local; then
        echo "[FAIL] Nilai secret ditemukan pada filesystem image."; exit 1
      fi
      echo "[PASS] Nilai secret tidak ditemukan pada filesystem image."'   < secrets/app_secret.txt
```

![Kotak Perintah I — Membuktikan Secret Tidak Masuk Image](images/image38.png)

**Analisa:** Dilakukan pemeriksaan untuk memastikan bahwa nilai secret tidak tersimpan atau terekspos di dalam Docker image. Pengujian dilakukan melalui dua metode, yaitu memeriksa riwayat pembuatan image menggunakan `docker history` dan memeriksa isi filesystem image menggunakan perintah `docker run`. Hasil pemeriksaan menunjukkan status `[PASS]` pada kedua pengujian, yang berarti nilai secret tidak ditemukan pada Docker history maupun filesystem image. Hal ini menunjukkan bahwa pengelolaan secret telah diterapkan dengan baik karena data rahasia tidak dimasukkan secara langsung ke dalam image Docker, sehingga dapat mengurangi risiko kebocoran informasi sensitif.

---

## Latihan Mandiri

### 1. Negative Test `pids_limit` (Membuat Lebih dari 100 Proses)

> **Tugas:** Tambahkan negative test yang mencoba membuat lebih dari 100 proses dan analisis perilaku `pids_limit` tanpa membuat host tidak stabil.

![Pengujian pids_limit](images/image39.png)

**Analisa:** Konfigurasi `pids_limit: 100` digunakan untuk membatasi jumlah proses yang dapat dibuat oleh container. Pengujian dilakukan dengan mencoba membuat lebih dari 100 proses di dalam container aplikasi. Pada saat pengujian muncul pesan `Cannot fork`, yang menunjukkan bahwa sistem menolak pembuatan proses tambahan karena batas jumlah proses telah tercapai atau tidak tersedia kapasitas untuk membuat proses baru. Hasil ini menunjukkan bahwa pembatasan PID membantu mencegah pembuatan proses secara berlebihan sehingga dapat mengurangi risiko penggunaan sumber daya yang tidak terkendali dan menjaga kestabilan host.

---

### 2. Perbandingan Hasil Trivy (`--ignore-unfixed` vs Tanpa Flag)

> **Tugas:** Bandingkan hasil Trivy ketika `--ignore-unfixed` dipakai dan tidak dipakai. Jelaskan risiko menerima temuan tanpa perbaikan.

![Perbandingan Hasil Trivy](images/image40.png)

**Analisa:** Berdasarkan hasil pengujian *vulnerability scanning* menggunakan Trivy pada image `pens-web:1.0`, pemindaian tanpa menggunakan opsi `--ignore-unfixed` menunjukkan terdapat **237 vulnerabilities**. Sementara itu, setelah menggunakan opsi `--ignore-unfixed`, jumlah kerentanan yang terdeteksi berkurang menjadi **42 vulnerabilities**. Dengan demikian, terdapat selisih sebanyak **195 kerentanan** atau sekitar **82,3%**. Penggunaan opsi `--ignore-unfixed` berfungsi untuk mengabaikan kerentanan yang belum memiliki perbaikan atau *patch* tersedia sehingga pemeriksaan lebih berfokus pada kerentanan yang sudah dapat diperbaiki. Namun, kerentanan yang belum memiliki *patch* tetap berpotensi menimbulkan risiko keamanan. Oleh karena itu, kerentanan tersebut perlu tetap didokumentasikan, dipantau, dan diminimalkan risikonya melalui pembatasan akses serta penerapan konfigurasi keamanan pada container.

---

### 3. Dependency Lock dengan Hash dan Reproduktivitas Build

> **Tugas:** Buat dependency lock dengan hash dan ukur perubahan reproduktibilitas build.

*(Catatan: Pengerjaan pada dokumen laporan berlanjut pada poin-poin analisis dan pengujian berikutnya di bawah ini.)*

---

### 4. Perbedaan Jaminan Tag dengan Digest Image

> **Tugas:** Catat digest base image dan image aplikasi. Jelaskan perbedaan jaminan tag dengan digest.

Docker image dapat diidentifikasi menggunakan **tag** maupun **digest**:
- **Tag** merupakan penamaan yang digunakan untuk mempermudah pengguna mengenali versi image, misalnya `python:3.11-slim`. Namun, tag bersifat *mutable* dan dapat diarahkan ke image yang berbeda ketika image diperbarui atau diterbitkan ulang.
- **Digest** merupakan identitas image berdasarkan hash kriptografis `SHA256`. Digest mengacu secara *immutable* pada konten image tertentu sehingga lebih konsisten untuk memastikan image yang digunakan sesuai dengan versi yang telah diverifikasi.

**Perbedaan Utama:** Tag memberikan kemudahan dalam pengelolaan versi image, sedangkan digest memberikan jaminan integritas dan identitas yang pasti terhadap isi image. Oleh karena itu, penggunaan digest lebih disarankan untuk proses deployment yang membutuhkan konsistensi dan reproduktibilitas tinggi.

---

### 5. Prosedur Rotasi Password Registry dan Sertifikat Tanpa Kehilangan Image

> **Tugas:** Rancang prosedur rotasi password registry dan sertifikat tanpa kehilangan image yang tersimpan.

Prosedur rotasi yang dapat diterapkan adalah sebagai berikut:
1. **Melakukan backup:** Menyalin konfigurasi registry, file password (`htpasswd`), sertifikat, private key, dan data image yang tersimpan pada persistent volume.
2. **Membuat password baru:** Menghasilkan password baru untuk akun registry dan memperbarui file autentikasi `htpasswd`.
3. **Memperbarui sertifikat:** Membuat sertifikat TLS baru beserta private key yang sesuai dengan alamat registry.
4. **Memperbarui konfigurasi:** Mengganti file sertifikat dan konfigurasi autentikasi registry menggunakan file yang baru.
5. **Melakukan restart/recreate registry:** Menjalankan ulang container registry agar konfigurasi baru diterapkan (mengingat file di-mount secara satuan).
6. **Melakukan pengujian:** Memastikan autentikasi menggunakan password baru berhasil dan koneksi TLS dapat diverifikasi.
7. **Memeriksa image:** Memastikan image yang sebelumnya tersimpan masih dapat diakses melalui registry.
8. **Menghapus kredensial lama:** Setelah seluruh pengujian berhasil, kredensial dan sertifikat lama dapat dinonaktifkan atau dihapus secara aman.

Rotasi tidak menyebabkan image hilang selama data registry disimpan menggunakan *persistent volume* (`registry-data`) dan volume tersebut tidak dihapus ketika container dibuat ulang.

---

### 6. Akun Registry Kedua & Keterbatasan Autentikasi Basic

> **Tugas:** Tambahkan akun registry kedua dan jelaskan mengapa autentikasi basic bawaan belum menyediakan otorisasi repository yang granular.

Autentikasi Basic merupakan mekanisme keamanan yang digunakan untuk memverifikasi identitas pengguna melalui username dan password. Pada Docker Registry, mekanisme ini dapat digunakan untuk membatasi akses pengguna yang tidak memiliki kredensial valid.

Namun, autentikasi Basic bawaan belum menyediakan **otorisasi repository yang granular**. Artinya, mekanisme tersebut belum dapat mengatur hak akses secara terperinci berdasarkan repository tertentu—misalnya pengguna A hanya boleh melakukan *pull* image, sedangkan pengguna B boleh melakukan *push* dan *pull*. Keterbatasan tersebut terjadi karena autentikasi hanya berfokus pada pembuktian identitas pengguna (*authentication*), bukan pengaturan hak akses terhadap setiap repository (*authorization*). Untuk menyediakan kontrol akses yang lebih terperinci, diperlukan sistem otorisasi tambahan seperti *token-based authentication*, *authorization service*, atau registry yang mendukung pengaturan *role* dan *permission*.

---

### 7. Docker Bench for Security

> **Tugas:** Jalankan Docker Bench for Security dari sumber resmi yang telah diverifikasi. Pisahkan temuan host, daemon, image, dan runtime.

*(Catatan: Dilanjutkan ke penyusunan dokumen exception pada poin berikutnya.)*

---

### 8. Dokumen Security Exception untuk CVE yang Belum Dapat Diperbaiki

> **Tugas:** Susun dokumen exception untuk satu CVE yang belum dapat diperbaiki: cantumkan owner, alasan, mitigasi, masa berlaku, dan bukti persetujuan.

Dokumen **Security Exception** digunakan untuk mencatat kerentanan keamanan pada aplikasi atau image Docker yang belum dapat diperbaiki. Dokumen ini mencakup:
- **Identitas Kerentanan & Owner:** Nama aplikasi, image, ID CVE, tingkat keparahan, status perbaikan, serta pihak yang bertanggung jawab (*owner*) untuk menangani kerentanan tersebut.
- **Alasan Teknis:** Belum tersedianya pembaruan paket dari *upstream* atau adanya risiko ketidakcocokan (*breaking changes*) apabila dilakukan pembaruan.
- **Langkah Mitigasi:** Membatasi akses aplikasi pada antarmuka loopback (`127.0.0.1`), menggunakan user non-root (`10001`), mengaktifkan *read-only filesystem*, membatasi resource container (`pids_limit`, `cpus`, `mem_limit`), menerapkan `no-new-privileges`, serta melakukan pemindaian keamanan secara berkala menggunakan Trivy.
- **Masa Berlaku & Persetujuan:** Mencantumkan masa berlaku pengecualian selama **30 hari** sejak tanggal persetujuan dan memerlukan tanda tangan/persetujuan dari *pengaju*, *reviewer*, serta *approver*.

---

### 9. Pengujian `app-net` dengan `internal: true`

> **Tugas:** Ubah sementara `app-net` menjadi `internal: true`, jalankan ulang aplikasi, dan buktikan bahwa port `8088` tidak lagi dipasang. Rancang kontrol egress pengganti yang tetap memungkinkan port publish.

![Konfigurasi app-net internal: true](images/image41.png)

![Hasil inspeksi port dan network bab-8_app-net](images/image42.png)

**Analisa:** Ketika jaringan `app-net` diubah menjadi `internal: true`, Docker tidak mempublikasikan port container ke antarmuka host (`docker compose port app 8080` menghasilkan `invalid IP:0`), dan hasil `docker network inspect bab-8_app-net` mengonfirmasi properti `"Internal": true`. Untuk tetap memungkinkan *port publishing* ke `127.0.0.1:8088` sambil membatasi trafik keluar (*egress*), kontrol egress pengganti dapat diterapkan pada level host menggunakan aturan firewall (`iptables` pada chain `DOCKER-USER` atau `nftables`) yang memblokir koneksi keluar dari subnet bridge aplikasi ke jaringan eksternal.

---

### 10. Pengujian Mode `0600` pada `secrets/app_secret.txt`

> **Tugas:** Ubah mode `secrets/app_secret.txt` menjadi `0600`, buat ulang container aplikasi, lalu jelaskan hasil `verify-hardening.sh` dan `/health`. Mengapa `is_file()` tidak cukup sebagai bukti secret tersedia?

![Pengujian mode 0600 pada app_secret.txt](images/image43.png)

**Analisa:** Permission file `secrets/app_secret.txt` berhasil diubah menjadi `0600`, yang ditunjukkan oleh output `-rw-------`. Selanjutnya, container aplikasi berhasil dibuat ulang menggunakan perintah `docker compose up -d --force-recreate app` dan status container menunjukkan `Started`.

- **Hasil `verify-hardening.sh`:** Enam pemeriksaan keamanan berhasil (`[PASS]`), yaitu aplikasi berjalan menggunakan UID `10001`, root filesystem bersifat *read-only*, direktori `/tmp` dapat digunakan melalui `tmpfs`, seluruh Linux capabilities telah dihapus, `NoNewPrivs` aktif, dan profil `seccomp` berada dalam mode `filter`. Namun, pemeriksaan secret menunjukkan `[FAIL] Secret tidak dapat dibaca UID aplikasi; periksa mode file di host.`
- **Hasil Endpoint `/health` & Log:** Ketika endpoint `/health` diuji menggunakan perintah `curl`, aplikasi memberikan respons `HTTP 503 Service Unavailable` dengan pesan `{"reason":"secret_unavailable","status":"degraded"}`. Hal ini menunjukkan bahwa aplikasi berjalan, tetapi tidak dapat mengakses secret yang dibutuhkan. Berdasarkan log aplikasi, terdapat pula pesan `Read-only file system: '/home/appuser'`.
- **Mengapa `is_file()` tidak cukup sebagai bukti secret tersedia?** Fungsi `is_file()` hanya memeriksa apakah suatu path ada dan merupakan file biasa di filesystem. Fungsi tersebut tidak memverifikasi apakah proses aplikasi (UID `10001`) memiliki izin baca (*read permission*) terhadap file tersebut, apakah isinya tidak kosong, atau apakah panjangnya memenuhi syarat minimum. Pada pengujian ini, file secret memang ada di `/run/secrets/app_secret`, tetapi karena mode di host adalah `0600` milik user host, UID `10001` tidak dapat membacanya. Oleh karena itu, diperlukan pengujian baca aktual (`read_bytes()`) dengan penanganan `OSError`.

---

## Kesimpulan

Berdasarkan seluruh kegiatan praktikum Workshop DevOps Bab 8 dengan materi **Hardening Container, Secrets, Trivy, dan Private Registry**, dapat disimpulkan bahwa penerapan keamanan pada container Docker dilakukan melalui beberapa tahapan, mulai dari persiapan struktur proyek, konfigurasi aplikasi, pengelolaan secret, hingga pemeriksaan keamanan dan distribusi image. Praktikum berhasil membangun aplikasi berbasis Flask menggunakan Docker dengan konfigurasi keamanan berupa penggunaan user non-root UID `10001`, *read-only filesystem*, pembatasan resource, penghapusan Linux capabilities, serta penerapan `no-new-privileges` dan profil `seccomp`. Aplikasi juga berhasil dijalankan dan memberikan respons dengan status `running`, serta menunjukkan bahwa secret dapat dibaca ketika konfigurasi permission sudah sesuai (`0700` pada direktori induk dan `0444` pada file secret).

Selain itu, dilakukan pembuatan sertifikat TLS dan autentikasi berbasis `htpasswd` untuk mengamankan Docker Registry. Pengujian menunjukkan bahwa Registry berhasil menolak akses anonim dengan respons `HTTP 401`. Pemeriksaan menggunakan Trivy juga berhasil dilakukan untuk mendeteksi vulnerability, kebocoran secret, dan kesalahan konfigurasi pada image. Kendala keterbatasan ruang penyimpanan saat proses pemindaian berhasil ditangani dengan menyesuaikan kapasitas `tmpfs` menjadi `512m` dan konfigurasi cache Trivy. Namun, hasil *security gate* masih menunjukkan status `BLOCKED` karena ditemukan kerentanan kategori `HIGH/CRITICAL` yang memiliki perbaikan tersedia, sehingga proses *push* image ke private registry belum dapat dilanjutkan. Pemeriksaan tambahan juga menunjukkan bahwa nilai secret tidak ditemukan pada Docker history maupun filesystem image.

Secara keseluruhan, praktikum ini memberikan pemahaman mengenai pentingnya penerapan prinsip *defense in depth* dalam pengelolaan container, yaitu tidak hanya mengamankan aplikasi, tetapi juga memperhatikan hak akses, konfigurasi jaringan, penyimpanan secret, integritas image, serta keamanan proses distribusi. Dengan penerapan konfigurasi hardening dan pemeriksaan keamanan secara berkala, risiko serangan dan kebocoran informasi pada lingkungan container dapat diminimalkan.
