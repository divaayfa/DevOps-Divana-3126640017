# LAPORAN PRAKTIKUM BAB 9
## IAM, OIDC, PKCE, dan RBAC dengan Keycloak

### 1. Tujuan Praktikum

Praktikum Bab 9 bertujuan membangun layanan Identity and Access Management (IAM) menggunakan Keycloak dan PostgreSQL, kemudian mengintegrasikannya dengan aplikasi Flask melalui OpenID Connect (OIDC) Authorization Code Flow dengan PKCE S256.

Tujuan khusus praktikum ini adalah:

1. Memahami perbedaan autentikasi, otorisasi, OAuth 2.0, dan OpenID Connect.
2. Menjalankan Keycloak dan PostgreSQL menggunakan Docker Compose.
3. Mengelola realm, client, user, role, dan scope mapping.
4. Menerapkan Authorization Code Flow dengan PKCE S256.
5. Menghubungkan aplikasi Flask dengan Keycloak menggunakan Authlib.
6. Menerapkan Role-Based Access Control (RBAC).
7. Melakukan pengujian positif dan negatif terhadap akses aplikasi.
8. Mengumpulkan evidence tanpa membocorkan password, client secret, token, atau cookie sesi.

### 2. Dasar Teori

**2.1 Identity and Access Management (IAM)**

Identity and Access Management merupakan mekanisme pengelolaan identitas pengguna dan hak akses terhadap suatu sistem. IAM membantu memastikan bahwa pengguna yang mengakses aplikasi telah teridentifikasi dan hanya memperoleh hak sesuai kewenangannya.

**2.2 Authentication dan Authorization**

Authentication atau autentikasi merupakan proses membuktikan identitas pengguna. Authorization atau otorisasi merupakan proses menentukan apakah identitas tersebut memiliki izin untuk mengakses resource tertentu.

Pengguna yang berhasil login belum tentu memiliki hak untuk mengakses seluruh fitur aplikasi.

**2.3 OAuth 2.0**

OAuth 2.0 merupakan kerangka kerja otorisasi yang memungkinkan aplikasi memperoleh akses terbatas terhadap resource atas nama pengguna atau aplikasi lain.

**2.4 OpenID Connect**

OpenID Connect merupakan lapisan identitas di atas OAuth 2.0. OIDC menyediakan ID Token yang membawa informasi identitas pengguna setelah proses autentikasi berhasil.

**2.5 PKCE S256**

Proof Key for Code Exchange (PKCE) merupakan mekanisme perlindungan Authorization Code Flow. Metode S256 menggunakan hash SHA-256 terhadap code verifier untuk menghasilkan code challenge.

PKCE membantu mencegah pihak lain menggunakan authorization code yang berhasil dicegat tanpa memiliki code verifier yang sesuai.

**2.6 Role-Based Access Control (RBAC)**

RBAC merupakan mekanisme pengaturan akses berdasarkan role pengguna. Dalam praktikum ini terdapat dua role utama:

- `viewer`: memiliki izin membaca resource yang dilindungi.
- `admin`: memiliki izin mengakses fitur administrasi aplikasi laboratorium.

### 3. Arsitektur Laboratorium

Laboratorium terdiri atas tiga service utama, yaitu Flask, Keycloak, dan PostgreSQL.

| Komponen | Alamat | Fungsi |
|---|---|---|
| Flask | `http://localhost:5000` | Aplikasi dan penerapan RBAC |
| Keycloak | `http://keycloak.localhost:8080` | Autentikasi dan penerbit token |
| Management | `http://localhost:9000/health/ready` | Pemeriksaan readiness |
| PostgreSQL | `db:5432` | Penyimpanan data Keycloak |
| Realm | `devsecops-lab` | Batas administrasi identitas |

Browser mengakses aplikasi dan Keycloak melalui antarmuka loopback. PostgreSQL tidak mempublikasikan port ke host sehingga hanya dapat diakses melalui network internal Docker.

Nama `keycloak.localhost` digunakan secara konsisten sebagai issuer OIDC agar browser dan container aplikasi mengacu pada identitas server yang sama.

**3.1 Alur Autentikasi**

1. Pengguna membuka aplikasi Flask.
2. Pengguna memilih menu Login.
3. Flask mengarahkan pengguna ke halaman autentikasi Keycloak.
4. Keycloak memeriksa username dan password.
5. Setelah autentikasi berhasil, Keycloak mengembalikan authorization code.
6. Flask menukar authorization code menggunakan code verifier melalui Authorization Code Flow dengan PKCE S256.
7. Authlib memproses respons OIDC dan memvalidasi identitas.
8. Flask menyimpan informasi profil minimum dan role pada sesi aplikasi.
9. Setiap endpoint memeriksa role sebelum memberikan akses.

### 4. Persiapan Lingkungan Praktikum

Direktori kerja dibuat menggunakan perintah:

```bash
mkdir -p ~/docker-lab/bab-09/{app,realm,scripts,reports}
cd ~/docker-lab/bab-09
touch reports/.gitkeep
```

Struktur direktori yang digunakan:

```text
bab-09/
├── .dockerignore
├── .env.example
├── .gitignore
├── compose.yaml
├── app/
│   ├── Dockerfile
│   ├── app.py
│   └── requirements.txt
├── realm/
│   └── devsecops-lab-realm.json
├── reports/
└── scripts/
    ├── collect-evidence.sh
    ├── generate-env.sh
    ├── negative-tests.sh
    └── validate-lab.sh
```

File `.gitignore` digunakan untuk mencegah file `.env` dan laporan sensitif masuk ke repository. File `.dockerignore` digunakan untuk mengecualikan file konfigurasi dan evidence yang tidak diperlukan dari build context.

### 5. Konfigurasi Environment

File `.env.example` dibuat sebagai template variabel konfigurasi untuk PostgreSQL, Keycloak, dan Flask.

Variabel yang digunakan meliputi:

- `POSTGRES_DB` dan `POSTGRES_USER`.
- `POSTGRES_PASSWORD`.
- `KC_BOOTSTRAP_ADMIN_USERNAME` dan `KC_BOOTSTRAP_ADMIN_PASSWORD`.
- `FLASK_CLIENT_ID` dan `FLASK_CLIENT_SECRET`.
- `FLASK_SESSION_SECRET`.
- `MAHASISWA_PASSWORD` dan `ADMINLAB_PASSWORD`.

File `.env` dibuat menggunakan script `generate-env.sh`. Script menghasilkan nilai acak menggunakan OpenSSL dan memberikan permission terbatas pada file.

```bash
chmod +x scripts/*.sh
./scripts/generate-env.sh
ls -l .env
```

Kredensial yang dihasilkan tidak boleh dimasukkan ke laporan atau repository Git.

### 6. Konfigurasi Realm Keycloak

File `realm/devsecops-lab-realm.json` digunakan untuk mendefinisikan konfigurasi realm sebagai kode.

Realm yang dibuat bernama `devsecops-lab` dan memiliki dua realm role, yaitu `viewer` dan `admin`.

**6.1 Konfigurasi Client**

Client yang digunakan bernama `flask-app` dengan tipe confidential client.

Pengaturan client meliputi:

- Standard Flow diaktifkan.
- Implicit Flow dinonaktifkan.
- Direct Access Grant dinonaktifkan.
- Service account dinonaktifkan.
- Full Scope Allowed dinonaktifkan.
- PKCE menggunakan metode S256.
- Redirect URI dibatasi pada `http://localhost:5000/callback`.

Pembatasan redirect URI dilakukan agar authorization code tidak dikirim ke alamat yang tidak terdaftar.

**6.2 Konfigurasi Pengguna**

Terdapat dua pengguna untuk pengujian:

| Username | Realm Role | Hak Akses |
|---|---|---|
| `mahasiswa1` | viewer | Membaca resource |
| `adminlab` | viewer, admin | Membaca resource dan mengakses fitur admin |

Akun `adminlab` merupakan administrator pada aplikasi laboratorium, bukan administrator server Keycloak.

Pemisahan tersebut penting agar hak administrasi aplikasi tidak disamakan dengan hak mengelola identity provider.

### 7. Pembuatan Aplikasi Flask

Aplikasi dibuat pada file `app/app.py` menggunakan Flask dan Authlib.

Authlib digunakan untuk mengintegrasikan aplikasi dengan endpoint OIDC Keycloak. Metadata server diperoleh melalui endpoint discovery:

`/.well-known/openid-configuration`

Aplikasi menyediakan beberapa endpoint:

| Endpoint | Fungsi |
|---|---|
| `/` | Halaman utama dan informasi pengguna |
| `/login` | Memulai autentikasi OIDC |
| `/callback` | Menerima authorization code |
| `/viewer` | Endpoint yang membutuhkan role viewer |
| `/admin` | Endpoint yang membutuhkan role admin |
| `/logout` | Menghapus sesi lokal |
| `/logout-sso` | Memulai logout SSO |
| `/logged-out` | Callback setelah logout SSO |
| `/healthz` | Pemeriksaan kesehatan aplikasi |

**7.1 Penerapan RBAC**

Aplikasi menggunakan decorator `require_role()` untuk memeriksa role pengguna sebelum endpoint dijalankan.

Jika pengguna belum memiliki sesi, aplikasi mengarahkan pengguna ke halaman login. Jika pengguna telah login tetapi tidak memiliki role yang diperlukan, aplikasi memberikan HTTP 403.

Dengan demikian, keberhasilan autentikasi tidak otomatis memberikan akses terhadap semua endpoint.

**7.2 Pengelolaan Sesi**

Aplikasi hanya menyimpan informasi minimum, yaitu:

- Subject pengguna.
- Username.
- Email.
- Daftar role.

Access token, refresh token, dan ID Token tidak dimasukkan ke objek sesi aplikasi atau ditampilkan pada halaman.

Cookie sesi menggunakan konfigurasi `HttpOnly` dan `SameSite=Lax`. Pengaturan `SESSION_COOKIE_SECURE=False` hanya digunakan karena laboratorium menggunakan HTTP loopback. Pada lingkungan HTTPS, pengaturan tersebut harus diubah menjadi `True`.

### 8. Pembuatan Dockerfile

Dockerfile aplikasi menggunakan multi-stage build dengan base image Python slim.

Tahap builder digunakan untuk membuat virtual environment dan memasang dependency. Tahap runtime hanya menerima virtual environment serta file aplikasi yang dibutuhkan.

Aplikasi dijalankan menggunakan user non-root dengan UID dan GID 10001.

Konfigurasi tersebut bertujuan mengurangi hak akses proses aplikasi dan memisahkan tahap pemasangan dependency dari lingkungan runtime.

### 9. Konfigurasi Docker Compose

File `compose.yaml` mendefinisikan tiga service:

**9.1 PostgreSQL**

PostgreSQL digunakan sebagai database Keycloak. Data disimpan pada named volume `keycloak-db-data` agar konfigurasi dan data realm tetap tersedia setelah container dimulai ulang.

Port PostgreSQL tidak dipublikasikan ke host.

**9.2 Keycloak**

Keycloak dijalankan menggunakan image `quay.io/keycloak/keycloak:26.7.2` dengan perintah `start-dev` dan `--import-realm`.

Konfigurasi mencakup koneksi database, akun bootstrap administrator, hostname, health check, dan import realm.

Port aplikasi dan management hanya dipublikasikan pada alamat loopback.

**9.3 Flask**

Service Flask dibangun dari Dockerfile aplikasi dan dijalankan pada port 5000.

Kontrol runtime meliputi:

- User non-root.
- Filesystem read-only.
- Direktori `/tmp` menggunakan tmpfs.
- Seluruh capability dihapus.
- `no-new-privileges` diaktifkan.
- Batas PID dan memory diterapkan.

**9.4 Network**

Ketiga service menggunakan network `iam-net` yang bersifat internal. PostgreSQL tidak memiliki port host, sedangkan Flask dan Keycloak diakses melalui port yang dipublikasikan pada loopback.

### 10. Validasi Konfigurasi

Sebelum menjalankan laboratorium, script `validate-lab.sh` digunakan untuk memeriksa:

1. Format JSON realm.
2. Keberadaan realm `devsecops-lab`.
3. Konfigurasi confidential client.
4. Pengaktifan Standard Flow.
5. Penonaktifan Implicit Flow dan Direct Access Grant.
6. Kewajiban PKCE S256.
7. Redirect URI eksak.
8. Keberadaan role viewer dan admin.
9. Pemetaan role kedua pengguna.
10. Penggunaan user non-root pada Dockerfile.
11. Konfigurasi Compose.

Perintah validasi:

```bash
./scripts/validate-lab.sh
docker compose config --services
docker compose config --images
```

Validasi statis membantu menemukan kesalahan konfigurasi sebelum service dibangun dan dijalankan.

### 11. Build dan Menjalankan Laboratorium

Image aplikasi dibangun dan seluruh service dijalankan menggunakan:

```bash
docker compose pull
docker compose build --pull app
docker compose up -d
docker compose ps
```

Log Keycloak diperiksa untuk memastikan proses startup dan import realm berjalan dengan benar.

Readiness Keycloak diperiksa menggunakan:

```bash
until curl --fail --silent \
  http://localhost:9000/health/ready >/dev/null
do
  sleep 3
done
```

Aplikasi Flask diperiksa menggunakan:

```bash
curl --fail http://localhost:5000/healthz
```

Hasil yang diharapkan:

```json
{
  "status": "UP"
}
```

Metadata OIDC juga diperiksa melalui endpoint discovery realm untuk memastikan Keycloak menyediakan konfigurasi issuer dan endpoint autentikasi.

### 12. Pengujian Login dan OIDC

Pengujian autentikasi dilakukan melalui browser dengan membuka:

`http://localhost:5000`

Pengguna memilih menu Login dan diarahkan ke Keycloak.

Pengujian dilakukan menggunakan akun `mahasiswa1` dan `adminlab`.

Setelah login berhasil, aplikasi menampilkan identitas minimum yang telah disanitasi. Informasi token dan credential tidak ditampilkan.

Proses ini membuktikan bahwa aplikasi Flask dapat berkomunikasi dengan Keycloak melalui OIDC Authorization Code Flow dengan PKCE S256.

### 13. Pengujian Role-Based Access Control

Pengujian RBAC dilakukan dengan mengakses endpoint `/viewer` dan `/admin`.

**13.1 Pengujian Menggunakan mahasiswa1**

Pengguna `mahasiswa1` hanya memiliki role `viewer`.

Hasil yang diharapkan:

| Endpoint | HTTP Status | Keterangan |
|---|---:|---|
| `/viewer` | 200 | Akses diterima |
| `/admin` | 403 | Akses ditolak |

Respons endpoint viewer:

```json
{
  "message": "Role viewer diterima.",
  "result": "PASS",
  "user": "mahasiswa1"
}
```

Respons endpoint admin:

```json
{
  "error": "forbidden",
  "required_role": "admin"
}
```

**13.2 Pengujian Menggunakan adminlab**

Pengguna `adminlab` memiliki role `viewer` dan `admin`.

Hasil yang diharapkan:

| Endpoint | HTTP Status | Keterangan |
|---|---:|---|
| `/viewer` | 200 | Akses diterima |
| `/admin` | 200 | Akses diterima |

Pengujian ini menunjukkan bahwa hak akses aplikasi ditentukan berdasarkan role yang dimiliki pengguna, bukan sekadar keberhasilan login.

### 14. Pengujian Negatif

Script `negative-tests.sh` digunakan untuk menguji penolakan terhadap beberapa skenario yang tidak sesuai kebijakan.

Skenario pengujian meliputi:

1. Mengakses endpoint viewer tanpa sesi.
2. Mengakses endpoint admin tanpa sesi.
3. Menggunakan redirect URI yang tidak terdaftar.
4. Memulai authorization request tanpa PKCE.
5. Menggunakan Direct Access Grant yang telah dinonaktifkan.

Perintah pengujian:

```bash
./scripts/negative-tests.sh | tee reports/negative-tests.txt
```

Hasil yang diharapkan:

| Skenario | Hasil yang Diharapkan |
|---|---|
| Viewer tanpa sesi | HTTP 302 |
| Admin tanpa sesi | HTTP 302 |
| Redirect URI tidak sah | HTTP 400 |
| Authorization request tanpa PKCE | HTTP 400 |
| Direct Access Grant | HTTP 400 atau 401 |

Pengujian negatif penting karena keberhasilan login saja tidak cukup untuk membuktikan bahwa sistem IAM telah menerapkan kebijakan keamanan dengan benar.

### 15. Pemeriksaan Hardening dan Persistensi

Pemeriksaan runtime dilakukan menggunakan Docker:

```bash
docker compose exec app id
```

Perintah tersebut digunakan untuk memastikan aplikasi berjalan menggunakan UID dan GID 10001.

Konfigurasi container diperiksa menggunakan:

```bash
docker inspect devsecops-bab09-app-1 \
  --format 'ReadOnly={{.HostConfig.ReadonlyRootfs}} CapDrop={{json .HostConfig.CapDrop}} Pids={{.HostConfig.PidsLimit}} Memory={{.HostConfig.Memory}}'
```

Pengujian filesystem dilakukan dengan mencoba menulis ke root filesystem dan direktori `/tmp`.

Penulisan pada root filesystem diharapkan gagal, sedangkan penulisan pada `/tmp` diharapkan berhasil.

Persistensi database diperiksa dengan me-restart Keycloak dan memastikan realm tetap tersedia. Hal tersebut menunjukkan bahwa data Keycloak tersimpan pada volume PostgreSQL, bukan hanya pada container sementara.

### 16. Pengumpulan Evidence

Evidence dikumpulkan menggunakan script `collect-evidence.sh`.

File yang dikumpulkan meliputi:

- Status container.
- Daftar image.
- Konfigurasi Compose tanpa interpolasi.
- Log service.
- Status readiness Keycloak.
- Metadata OIDC.
- Health check aplikasi.
- Checksum file konfigurasi dan source code.

Perintah pengumpulan:

```bash
./scripts/collect-evidence.sh
```

Evidence harus diperiksa sebelum dibagikan. File `.env`, password, client secret, cookie sesi, dan token tidak boleh dimasukkan ke laporan.

### 17. Tabel Verifikasi PASS/FAIL

| ID | Kontrol | Kondisi PASS | Hasil |
|---|---|---|---|
| IAM-01 | Database tidak dipublikasikan | Tidak ada mapping port 5432 | Diisi sesuai pengujian |
| IAM-02 | Port loopback | Binding menggunakan 127.0.0.1 | Diisi sesuai pengujian |
| IAM-03 | Realm | Realm tersedia dan aktif | Diisi sesuai pengujian |
| IAM-04 | Redirect URI | Redirect tidak sah ditolak | Diisi sesuai pengujian |
| IAM-05 | PKCE | Permintaan tanpa PKCE ditolak | Diisi sesuai pengujian |
| IAM-06 | Direct Grant | Permintaan ditolak | Diisi sesuai pengujian |
| IAM-07 | State dan nonce | Callback tidak sah ditolak | Diisi sesuai pengujian |
| IAM-08 | Role viewer | mahasiswa1 memperoleh HTTP 200 | Diisi sesuai pengujian |
| IAM-09 | Pembatasan admin | mahasiswa1 memperoleh HTTP 403 | Diisi sesuai pengujian |
| IAM-10 | Role admin | adminlab memperoleh HTTP 200 | Diisi sesuai pengujian |
| IAM-11 | Kerahasiaan token | Tidak ada token atau secret utuh di evidence | Diisi sesuai pengujian |
| IAM-12 | Hardening aplikasi | Non-root dan kontrol runtime aktif | Diisi sesuai pengujian |
| IAM-13 | Persistensi | Realm tetap tersedia setelah restart | Diisi sesuai pengujian |
| IAM-14 | Logout | Perbedaan logout lokal dan SSO terbukti | Diisi sesuai pengujian |

*Catatan: Status PASS atau FAIL harus diisi berdasarkan hasil aktual. Jangan menyatakan suatu kontrol berhasil jika pengujiannya belum dilakukan.*

### 18. Troubleshooting

| Gejala | Kemungkinan Penyebab | Tindakan |
|---|---|---|
| `keycloak.localhost` tidak dapat diakses | Resolver tidak menangani subdomain localhost | Periksa DNS dan hosts file |
| Keycloak terus restart | Database belum siap atau konfigurasi salah | Periksa log PostgreSQL dan Keycloak |
| Realm tidak berubah setelah JSON diedit | Realm sudah pernah diimpor | Gunakan Admin API atau migrasi terkontrol |
| `invalid_redirect_uri` | Redirect URI tidak sama dengan konfigurasi client | Gunakan URI callback yang terdaftar secara eksak |
| Callback mengalami `mismatching_state` | Cookie hilang atau flow login terganggu | Mulai ulang autentikasi pada host yang sama |
| Issuer tidak cocok | Konfigurasi issuer berbeda antara browser dan aplikasi | Samakan konfigurasi `KC_HOSTNAME` dan `OIDC_ISSUER` |
| Role tidak muncul | Scope atau role mapping belum benar | Periksa scope roles dan scope mapping |
| `/admin` memberi HTTP 200 untuk viewer | Role salah atau decorator tidak diterapkan | Periksa assignment role dan kode endpoint |
| Readiness menghasilkan 404 | Health check belum aktif atau port salah | Periksa konfigurasi health Keycloak |
| PostgreSQL permission denied | Ownership atau capability volume tidak sesuai | Periksa log dan konfigurasi service database |

### 19. Analisis Keamanan

**19.1 PKCE dan Redirect URI**

PKCE dan redirect URI memiliki fungsi yang berbeda. PKCE mengikat authorization code pada permintaan yang memiliki code verifier, sedangkan redirect URI membatasi lokasi tujuan pengiriman respons. Keduanya harus diterapkan bersama.

**19.2 Validasi Token**

Token yang dapat didekode belum tentu valid. Aplikasi harus memverifikasi signature, issuer, audience, expiration, state, dan nonce sebelum mempercayai claim identitas.

**19.3 Penerapan RBAC**

Keycloak menerbitkan informasi role, tetapi aplikasi Flask tetap bertanggung jawab menegakkan kebijakan akses pada setiap endpoint. Menyembunyikan tombol atau menu pada antarmuka tidak cukup untuk melindungi resource.

**19.4 Logout Lokal dan SSO**

Logout lokal hanya menghapus sesi aplikasi Flask. Sesi SSO Keycloak dapat tetap aktif sehingga pengguna mungkin dapat login kembali tanpa memasukkan password.

Logout SSO digunakan ketika pengguna ingin mengakhiri sesi melalui mekanisme logout identity provider.

**19.5 Persistensi dan Backup**

Import realm membantu membuat konfigurasi dapat direproduksi, tetapi tidak menggantikan backup database. Lingkungan produksi memerlukan backup terenkripsi dan pengujian pemulihan data.

**19.6 Batas Penggunaan start-dev**

Keycloak pada praktikum dijalankan menggunakan `start-dev` dan HTTP untuk kebutuhan lokal. Mode tersebut tidak boleh langsung digunakan pada lingkungan produksi.

Deployment produksi memerlukan TLS, hostname yang tervalidasi, pengelolaan secret, backup, high availability, monitoring, serta prosedur upgrade.

### 20. Cleanup

Container dan network dapat dihentikan tanpa menghapus volume database menggunakan:

```bash
docker compose down --remove-orphans
```

Untuk menghapus container, network, volume database, dan data realm digunakan:

```bash
docker compose down --volumes --remove-orphans
docker image rm devsecops-bab09-flask:1.0
```

Cleanup penuh hanya dilakukan apabila data laboratorium tidak lagi dibutuhkan dan evidence telah disimpan.

File `.env` tetap mengandung credential sehingga harus disimpan secara aman atau dihapus menggunakan mekanisme yang sesuai dengan sistem operasi.

### 21. Kesimpulan

Praktikum Bab 9 membahas implementasi Identity and Access Management menggunakan Keycloak dan PostgreSQL serta integrasi aplikasi Flask melalui OpenID Connect Authorization Code Flow dengan PKCE S256.

Keycloak digunakan untuk mengelola realm, client, pengguna, dan role. Authlib membantu aplikasi Flask menjalankan proses autentikasi OIDC, sedangkan mekanisme RBAC memastikan pengguna hanya dapat mengakses endpoint sesuai kewenangannya.

Pengujian menggunakan akun `mahasiswa1` dan `adminlab` menunjukkan perbedaan antara autentikasi dan otorisasi. Pengguna yang berhasil login belum tentu memperoleh akses admin. Pengujian negatif terhadap redirect URI, PKCE, Direct Access Grant, dan akses tanpa sesi juga menjadi bukti bahwa kebijakan keamanan perlu diuji dari sisi penerimaan maupun penolakan.

Secara keseluruhan, praktikum ini memberikan pemahaman mengenai pengelolaan identitas, autentikasi terpusat, perlindungan alur OIDC, penerapan RBAC, serta pentingnya menjaga kerahasiaan token dan credential. Konfigurasi laboratorium tetap harus dibedakan dari deployment produksi yang membutuhkan TLS, pengelolaan secret, backup, high availability, dan monitoring.
