# LAPORAN PRAKTIKUM BAB 8
## Hardening Container, Secrets, Trivy, dan Private Registry

### 1. Tujuan Praktikum

Praktikum Bab 8 bertujuan memahami dan menerapkan pengamanan container melalui konfigurasi runtime, pengelolaan secret, pemindaian kerentanan menggunakan Trivy, serta distribusi image melalui private registry yang dilindungi TLS dan autentikasi.

Tujuan khusus praktikum ini adalah:

1. Menjalankan aplikasi container menggunakan user non-root.
2. Menerapkan filesystem read-only dan membatasi Linux capabilities.
3. Mengaktifkan seccomp dan `no-new-privileges`.
4. Mengelola secret menggunakan Docker Compose secrets.
5. Membatasi penggunaan CPU, memory, swap, dan jumlah proses.
6. Memindai image dan konfigurasi menggunakan Trivy.
7. Menghasilkan SBOM dan menerapkan security gate.
8. Menggunakan private registry dengan sertifikat TLS dan autentikasi bcrypt.
9. Melakukan negative test untuk membuktikan kontrol keamanan berjalan.
10. Memastikan secret tidak tertanam dalam image.

### 2. Dasar Teori

**2.1 Container Hardening**

Container hardening merupakan proses mengurangi risiko keamanan dengan membatasi hak akses dan kemampuan container. Penerapannya meliputi penggunaan user non-root, filesystem read-only, penghapusan capability yang tidak diperlukan, serta pembatasan sumber daya.

**2.2 Docker Secrets**

Docker secrets digunakan untuk menyediakan informasi sensitif kepada container tanpa memasukkannya sebagai environment variable atau menanamkannya ke dalam image. Pada praktikum ini, secret berbasis file dipasang pada `/run/secrets/app_secret`.

**2.3 Trivy**

Trivy merupakan alat pemindai keamanan yang dapat digunakan untuk mendeteksi kerentanan dependency, kesalahan konfigurasi, dan informasi sensitif. Hasil pemindaian digunakan sebagai bahan evaluasi sebelum image didistribusikan.

**2.4 Software Bill of Materials (SBOM)**

SBOM merupakan daftar komponen perangkat lunak yang terdapat dalam sebuah image. Praktikum ini menghasilkan SBOM dengan format CycloneDX untuk membantu identifikasi dependency dan pengelolaan risiko rantai pasok perangkat lunak.

**2.5 Private Registry**

Private registry merupakan tempat penyimpanan dan distribusi image container yang aksesnya dibatasi. Pada praktikum ini registry menggunakan HTTPS, sertifikat TLS, dan autentikasi berbasis htpasswd bcrypt.

### 3. Persiapan Lingkungan Praktikum

Praktikum menggunakan Docker Engine atau Docker Desktop dengan dukungan Linux container. Pada Windows, perintah Bash dijalankan melalui WSL 2.

Direktori kerja dibuat dengan struktur berikut:

```text
bab-8/
├── .env.example
├── .env
├── .gitignore
├── .dockerignore
├── compose.yaml
├── app/
│   ├── app.py
│   ├── Dockerfile
│   └── requirements.txt
├── secrets/
│   ├── app_secret.txt.example
│   └── app_secret.txt
├── registry/
│   ├── auth/htpasswd
│   └── certs/
│       ├── domain.crt
│       └── domain.key
├── scripts/
│   ├── generate-registry-assets.sh
│   ├── scan-image.sh
│   ├── push-registry.sh
│   └── verify-hardening.sh
└── reports/
```

Direktori dibuat menggunakan perintah:

```bash
mkdir -p ~/docker-lab/bab-8/{app,secrets,registry/certs,registry/auth,scripts,reports}
cd ~/docker-lab/bab-8
chmod 700 secrets registry registry/certs registry/auth
touch reports/.gitkeep
```

Direktori `secrets/` dan `registry/` diberi permission `700` untuk membatasi akses akun lain pada host.

### 4. Pembuatan Konfigurasi dan Aplikasi

**4.1 Konfigurasi Environment**

File `.env.example` dibuat sebagai template identitas image dan credential sintetis registry. File `.env` kemudian dibuat dari template tersebut dan diberi permission `600`.

```bash
cp .env.example .env
chmod 600 .env
```

Credential yang digunakan hanya untuk lingkungan praktikum dan tidak boleh digunakan pada sistem produksi.

**4.2 Pengamanan Repository**

File `.gitignore` digunakan untuk mencegah file environment, secret aktif, private key, password hash, dan laporan lokal masuk ke repository.

File `.dockerignore` digunakan untuk mencegah data sensitif masuk ke build context. Dengan demikian, hanya berkas aplikasi yang diperlukan yang dikirimkan kepada builder.

**4.3 Dependency Aplikasi**

Dependency Python ditentukan pada `app/requirements.txt` dengan versi yang dipin:

```text
Flask==3.1.3
gunicorn==26.2.0
```

Pemilihan versi dependency yang spesifik membantu menjaga konsistensi proses build.

**4.4 Pembuatan Aplikasi Flask**

Aplikasi Flask dibuat pada `app/app.py`. Aplikasi menyediakan endpoint utama `/` dan endpoint pemeriksaan kesehatan `/health`.

Endpoint utama menampilkan informasi layanan, status aplikasi, UID, GID, dan status ketersediaan secret. Nilai secret tidak ditampilkan atau dicatat ke log.

Endpoint `/health` memberikan HTTP 200 apabila secret dapat dibaca dan memenuhi panjang minimum. Jika secret tidak tersedia, aplikasi memberikan HTTP 503.

**4.5 Pembuatan Dockerfile**

Dockerfile menggunakan pendekatan multi-stage build dengan base image Python slim. Dependency dipasang pada tahap builder, kemudian virtual environment disalin ke tahap runtime.

Aplikasi dijalankan menggunakan user numerik `10001:10001`, bukan root. Konfigurasi Gunicorn menggunakan port 8080 dengan dua worker dan dua thread.

Pendekatan ini mengurangi komponen yang terdapat pada runtime image serta membatasi hak akses proses aplikasi.

### 5. Pengelolaan Secret

Secret aktif dibuat menggunakan OpenSSL:

```bash
chmod 700 secrets
openssl rand -hex 32 > secrets/app_secret.txt
chmod 444 secrets/app_secret.txt
```

File secret diberi permission `444` agar dapat dibaca oleh UID aplikasi di dalam container. Perlindungan akses pada host diberikan melalui direktori induk `secrets/` yang memiliki permission `700`.

Secret dipasang melalui Docker Compose pada lokasi:

```text
/run/secrets/app_secret
```

Pemeriksaan ini penting karena keberadaan file tidak selalu berarti proses aplikasi dapat membacanya. Oleh sebab itu, aplikasi melakukan pengujian pembacaan secret secara langsung.

### 6. Konfigurasi Docker Compose

File `compose.yaml` mendefinisikan tiga service, yaitu `app`, `registry`, dan `trivy`.

**6.1 Service Aplikasi**

Service aplikasi menerapkan beberapa kontrol keamanan:

- User non-root dengan UID dan GID 10001.
- Filesystem root read-only.
- Capability dihapus menggunakan `cap_drop: ALL`.
- `no-new-privileges` diaktifkan.
- Direktori `/tmp` menggunakan tmpfs.
- Batas proses sebanyak 100 PID.
- Batas CPU sebesar 0,50.
- Memory dibatasi sebesar 256 MB.
- Memory swap disamakan dengan batas memory.
- Secret dipasang melalui Docker Compose secrets.
- Port aplikasi hanya dipublikasikan pada `127.0.0.1:8088`.

**6.2 Service Private Registry**

Registry menggunakan image Distribution Registry dengan konfigurasi TLS dan autentikasi htpasswd bcrypt.

Port registry dipublikasikan pada `127.0.0.1:5000`, sehingga akses layanan dibatasi pada host lokal. Data image disimpan menggunakan named volume `registry-data`.

**6.3 Service Trivy**

Trivy dijalankan melalui profile `tools`. Scanner menggunakan arsip image yang dipasang sebagai file, bukan Docker socket.

Pendekatan tersebut menghindari pemberian akses Docker daemon kepada container scanner.

**6.4 Pemisahan Network**

Aplikasi dan registry menggunakan network berbeda, yaitu `app-net` dan `registry-net`. Pemisahan tersebut mencegah kedua service saling menjangkau secara langsung.

Network tidak menggunakan `internal: true` karena praktikum membutuhkan port yang dipublikasikan pada host.

### 7. Pembuatan Aset Private Registry

Sertifikat TLS dan akun registry dibuat menggunakan script `generate-registry-assets.sh`.

Sertifikat dibuat menggunakan OpenSSL dengan algoritma RSA 3072-bit dan Subject Alternative Name untuk `localhost` serta `127.0.0.1`.

Akun registry dibuat menggunakan htpasswd dengan algoritma bcrypt. File sertifikat, private key, dan password hash kemudian dipasang secara terpisah pada container registry.

Permission aset diatur sebagai berikut:

| Aset | Permission |
|---|---:|
| Direktori registry | 700 |
| Direktori certs | 700 |
| Direktori auth | 700 |
| Sertifikat domain.crt | 644 |
| Private key domain.key | 444 |
| File htpasswd | 444 |

Sertifikat self-signed digunakan hanya untuk pembelajaran. Sistem produksi harus menggunakan sertifikat dari CA yang dipercaya dan menerapkan prosedur rotasi sertifikat.

### 8. Validasi Konfigurasi dan Build

Seluruh script shell diperiksa menggunakan `bash -n`, sedangkan aplikasi Python diperiksa menggunakan `py_compile`.

Konfigurasi Compose divalidasi menggunakan:

```bash
docker compose config --quiet
```

Setelah validasi berhasil, image aplikasi dibangun dan service dijalankan:

```bash
docker compose build --pull app
docker compose up -d app registry
docker compose ps
```

Pemeriksaan dilakukan untuk memastikan service berjalan dan health check aplikasi berhasil.

### 9. Pengujian Container Hardening

Pengujian hardening dilakukan menggunakan script `verify-hardening.sh`.

Kontrol yang diperiksa meliputi:

1. UID proses aplikasi harus bernilai 10001.
2. Penulisan ke filesystem root harus ditolak.
3. Direktori `/tmp` harus tetap dapat digunakan.
4. Effective capabilities harus bernilai nol.
5. `NoNewPrivs` harus bernilai 1.
6. Seccomp harus berada pada mode filter, yaitu 2.
7. Secret harus dapat dibaca oleh aplikasi.
8. Secret tidak boleh diekspos melalui environment variable `APP_SECRET`.
9. Docker socket tidak boleh tersedia di container aplikasi.
10. Batas memory, swap, CPU, PID, dan read-only rootfs harus aktif.
11. Endpoint health harus merespons dengan sukses.

Hasil pengujian digunakan untuk memastikan bahwa konfigurasi hardening benar-benar diterapkan, bukan sekadar tercantum pada file Compose.

### 10. Pengujian Aplikasi

Endpoint utama diuji menggunakan:

```bash
curl --fail --silent --show-error \
  http://127.0.0.1:8088/ \
  | python3 -m json.tool
```

Hasil yang diharapkan adalah informasi aplikasi dengan UID dan GID bernilai 10001 serta `secret_ready` bernilai `true`.

Endpoint health diuji menggunakan:

```bash
curl --fail --silent --show-error \
  http://127.0.0.1:8088/health
```

Apabila secret dapat dibaca, endpoint memberikan status HTTP 200. Jika secret tidak tersedia atau tidak dapat dibaca, endpoint memberikan status HTTP 503.

### 11. Pemindaian Keamanan Menggunakan Trivy

Pemindaian dilakukan menggunakan script `scan-image.sh`.

Tahapan pemindaian meliputi:

1. Mencatat image ID yang akan dipindai.
2. Menyimpan image menjadi arsip `.tar`.
3. Memeriksa versi Trivy.
4. Melakukan pemindaian vulnerability dan secret pada image.
5. Melakukan pemindaian konfigurasi.
6. Memindai file aplikasi untuk mendeteksi secret.
7. Menghasilkan SBOM dengan format CycloneDX.
8. Menjalankan security gate untuk temuan HIGH dan CRITICAL yang memiliki perbaikan.
9. Membuat checksum laporan.

Hasil pemindaian disimpan pada direktori `reports/`, antara lain:

```text
reports/
├── scanned-image-id.txt
├── trivy-version.txt
├── trivy-image.json
├── pens-web-1.0.cdx.json
├── trivy-config.txt
├── trivy-secret.txt
├── trivy-gate.txt
├── gate-status.txt
└── SHA256SUMS
```

Security gate hanya dinyatakan PASS apabila pemindaian memenuhi ketentuan yang ditetapkan. Jika ditemukan kerentanan HIGH atau CRITICAL yang dapat diperbaiki, status menjadi BLOCKED.

Temuan yang belum memiliki perbaikan tetap harus ditinjau dan ditriase. Status PASS tidak berarti image bebas dari seluruh risiko keamanan.

### 12. Pengujian Private Registry

Registry diuji terlebih dahulu tanpa autentikasi menggunakan:

```bash
curl --silent \
  --output /dev/null \
  --write-out 'HTTP %{http_code}\n' \
  --cacert registry/certs/domain.crt \
  https://localhost:5000/v2/
```

Hasil yang diharapkan adalah HTTP 401. Respons tersebut menunjukkan bahwa registry menolak akses anonim.

Validasi TLS dilakukan dengan dua pengujian:

- Menggunakan `--cacert` dengan sertifikat CA lab, koneksi harus berhasil.
- Tanpa CA lab, klien harus menolak sertifikat self-signed dengan exit code 60.

Pengujian tersebut lebih tepat untuk membuktikan validasi sertifikat daripada hanya melakukan push ke `localhost`, karena Docker Engine dapat memperlakukan alamat loopback sebagai insecure registry.

### 13. Distribusi Image ke Private Registry

Image hanya boleh dipromosikan setelah security gate berstatus PASS.

Script `push-registry.sh` memeriksa status gate dan membandingkan image ID saat pemindaian dengan image ID saat distribusi.

Tahapan distribusi meliputi:

1. Memeriksa status security gate.
2. Memastikan image tidak berubah setelah pemindaian.
3. Login ke private registry menggunakan password melalui stdin.
4. Memberi tag image untuk registry.
5. Melakukan push.
6. Menghapus tag lokal untuk memastikan pull mengambil image dari registry.
7. Melakukan pull kembali.
8. Membandingkan image ID hasil pull dengan image ID yang dipindai.
9. Memeriksa katalog, tag, dan digest registry.

Proses ini memastikan image yang didistribusikan sesuai dengan image yang telah melewati security gate.

### 14. Pembuktian Secret Tidak Tertanam dalam Image

Pemeriksaan dilakukan pada history image dan filesystem image.

History diperiksa menggunakan:

```bash
docker history --no-trunc pens-web:1.0
```

Selanjutnya, nilai secret aktif dikirim melalui stdin untuk dicari pada filesystem image.

Hasil PASS menunjukkan bahwa nilai secret aktif tidak ditemukan pada history maupun direktori yang diperiksa dalam image.

Namun, pengujian ini tidak membuktikan seluruh riwayat build bebas dari secret. Pemeriksaan build context, konfigurasi Dockerfile, dan hasil secret scanner tetap diperlukan.

### 15. Tabel Hasil Verifikasi

| No. | Kontrol | Kondisi yang Diharapkan | Hasil |
|---:|---|---|---|
| 1 | User non-root | UID 10001 | Diisi sesuai pengujian |
| 2 | Read-only rootfs | Penulisan ditolak | Diisi sesuai pengujian |
| 3 | Writable path | `/tmp` dapat digunakan | Diisi sesuai pengujian |
| 4 | Capability | Seluruh bit CapEff nol | Diisi sesuai pengujian |
| 5 | NoNewPrivs | Nilai 1 | Diisi sesuai pengujian |
| 6 | Seccomp | Mode 2 | Diisi sesuai pengujian |
| 7 | Secret injection | Secret terbaca UID 10001 | Diisi sesuai pengujian |
| 8 | Docker socket | Tidak tersedia | Diisi sesuai pengujian |
| 9 | Resource limit | Memory, CPU, swap, PID dibatasi | Diisi sesuai pengujian |
| 10 | Healthcheck | HTTP 200 | Diisi sesuai pengujian |
| 11 | Trivy | Laporan dan SBOM tersedia | Diisi sesuai pengujian |
| 12 | Security gate | Status PASS | Diisi sesuai pengujian |
| 13 | TLS registry | Dengan CA berhasil, tanpa CA ditolak | Diisi sesuai pengujian |
| 14 | Authentication | Akses anonim HTTP 401 | Diisi sesuai pengujian |
| 15 | Distribusi image | Image hasil pull identik | Diisi sesuai pengujian |
| 16 | Secret tidak tertanam | Nilai secret tidak ditemukan | Diisi sesuai pengujian |

*Catatan: Kolom hasil perlu diisi berdasarkan output aktual saat praktikum dilaksanakan. PASS tidak boleh dicantumkan sebelum pengujian benar-benar berhasil.*

### 16. Troubleshooting

Beberapa masalah yang mungkin muncul selama praktikum adalah:

| Masalah | Penyebab | Solusi |
|---|---|---|
| Aplikasi unhealthy | Secret tidak tersedia atau tidak terbaca | Periksa permission file dan log aplikasi |
| Permission denied | User non-root tidak memiliki akses | Periksa permission dan mount |
| Trivy tidak menemukan image | Image belum dibangun atau nama berbeda | Periksa `.env` dan daftar image |
| Gate BLOCKED | Ditemukan kerentanan yang dapat diperbaiki | Perbarui base image atau dependency |
| Registry gagal startup | Permission aset atau konfigurasi TLS salah | Periksa log registry dan mode file |
| Registry memberi HTTP 200 tanpa login | Autentikasi tidak aktif | Periksa konfigurasi htpasswd |
| Push ditolak | Gate belum PASS atau image berubah | Jalankan ulang pemindaian |
| TLS gagal | CA salah atau SAN tidak sesuai | Periksa sertifikat dan nama host |

### 17. Cleanup

Service dapat dihentikan tanpa menghapus volume registry menggunakan:

```bash
docker compose --profile tools down --remove-orphans
```

Untuk menghapus container, network, volume registry, dan cache Trivy digunakan:

```bash
docker compose --profile tools down --volumes --remove-orphans
```

Perintah kedua menghapus data yang tersimpan dalam named volume. Laporan pada direktori `reports/` tetap tersimpan di host dan perlu dilindungi karena dapat memuat informasi keamanan.

### 18. Evaluasi dan Pembahasan

**18.1 Mengapa Container Harus Berjalan sebagai Non-root?**

Penggunaan user non-root membatasi hak akses proses di dalam container. Jika aplikasi mengalami kompromi, penyerang tidak langsung memperoleh hak root di dalam container.

**18.2 Mengapa Filesystem Dibuat Read-only?**

Filesystem read-only mencegah perubahan pada bagian sistem yang tidak seharusnya ditulis aplikasi. Direktori yang memang membutuhkan akses tulis dapat diberikan melalui tmpfs atau volume secara terbatas.

**18.3 Mengapa Secret Tidak Disimpan dalam Environment Variable?**

Environment variable dapat terlihat melalui pemeriksaan konfigurasi proses atau container. Pemasangan secret sebagai file memberikan pemisahan yang lebih baik antara konfigurasi aplikasi dan nilai sensitif.

**18.4 Mengapa Trivy Dijalankan Tanpa Docker Socket?**

Docker socket memberikan akses yang sangat kuat terhadap Docker daemon. Scanner tidak membutuhkan hak tersebut karena image dapat diekspor menjadi arsip dan dipindai langsung menggunakan Trivy.

**18.5 Mengapa Security Gate Diperlukan?**

Security gate mencegah image yang memiliki temuan kerentanan tertentu didistribusikan sebelum diperiksa. Gate membantu menerapkan kebijakan keamanan secara konsisten, tetapi hasil pemindaian tetap membutuhkan analisis dan triage.

**18.6 Mengapa Private Registry Memerlukan TLS dan Autentikasi?**

TLS melindungi komunikasi antara klien dan registry serta membantu memastikan identitas server. Autentikasi membatasi akses terhadap registry sehingga pengguna anonim tidak dapat mengambil atau mengirim image.

### 19. Kesimpulan

Praktikum Bab 8 membahas penerapan keamanan container melalui hardening runtime, pengelolaan secret, pemindaian image menggunakan Trivy, dan distribusi image melalui private registry.

Penggunaan user non-root, filesystem read-only, penghapusan capability, seccomp, serta pembatasan resource dapat mengurangi risiko apabila container mengalami kompromi. Secret berbasis file membantu memisahkan informasi sensitif dari image dan environment variable.

Trivy digunakan untuk memeriksa kerentanan, konfigurasi, dan secret serta menghasilkan SBOM. Security gate menjadi mekanisme pemeriksaan sebelum image dipromosikan ke registry. Private registry yang menggunakan TLS dan autentikasi bcrypt memberikan perlindungan tambahan terhadap akses dan distribusi image.

Secara keseluruhan, praktikum ini menunjukkan bahwa keamanan container tidak cukup hanya dengan membuat aplikasi berjalan. Konfigurasi, identitas proses, akses secret, dependency, image, dan mekanisme distribusi juga harus diuji dan diverifikasi berdasarkan bukti aktual.
