# LAPORAN PRAKTIKUM BAB 4
## Web Service Container: Apache, Nginx, Reverse Proxy, dan TLS

---

## 1. Membuat Direktori

**Analisis:**

Pembuatan direktori bertujuan untuk memisahkan file konfigurasi, volume bind mount, dan laporan agar lebih rapi serta tidak tercampur dengan praktikum pada bab lainnya.

Di dalam direktori utama terdapat beberapa folder dengan fungsi masing-masing, seperti `apache/sites` untuk menyimpan file web statis dan `nginx/conf` sebagai tempat pengaturan konfigurasi reverse proxy.

Selain itu, folder `certs` digunakan untuk menyimpan sertifikat TLS, sedangkan `logs/nginx` digunakan untuk menyimpan catatan aktivitas dan error server agar dapat dibaca langsung dari komputer host.

Folder `app` juga disiapkan untuk menyimpan kode sumber aplikasi backend. Pengelompokan direktori ini memudahkan pengelolaan konfigurasi, pemantauan, serta pembersihan sistem setelah praktikum selesai.

## 2. Membuat Sertifikat TLS Laboratorium

**Analisis:**

Perintah pada gambar digunakan untuk membuat sertifikat TLS self-signed menggunakan OpenSSL sebagai simulasi koneksi HTTPS di lingkungan praktikum.

Proses ini menghasilkan dua file, yaitu kunci privat `lab.key` dan sertifikat publik `lab.crt` yang berlaku selama satu tahun. Kedua file tersebut disimpan di dalam direktori `certs`.

Setelah file terbentuk, perintah `chmod` digunakan untuk membatasi hak akses, terutama pada kunci privat agar tidak dapat dibaca oleh pengguna yang tidak berwenang.

Sertifikat ini selanjutnya dipasang pada layanan reverse proxy Nginx untuk menangani proses terminasi enkripsi TLS sebelum meneruskan koneksi ke backend.

## 3. Membuat File compose.yaml

Perintah:

```bash
nano compose.yaml
```

**Analisis:**

Gambar tersebut menampilkan proses penyuntingan file `compose.yaml` menggunakan editor teks nano. File ini berfungsi untuk mendefinisikan arsitektur web stack dengan Nginx sebagai reverse proxy.

Konfigurasi mengatur agar container Nginx memublikasikan port `8080` dan `8443` secara spesifik ke alamat localhost (`127.0.0.1`).

Selain itu, konfigurasi memasang direktori konfigurasi dan sertifikat dalam mode read-only. Pengaturan `depends_on` digunakan untuk mengatur urutan startup agar layanan Nginx dimulai setelah layanan Apache tersedia dan Flask App berada dalam kondisi sehat (`healthy`).

## 4. Membuat File nginx/conf/default.conf

Perintah:

```bash
nano nginx/conf/default.conf
```

**Analisis:**

File `nginx/conf/default.conf` mengatur Nginx agar berfungsi sebagai reverse proxy sekaligus menangani terminasi TLS.

Pada bagian awal terdapat dua blok upstream yang digunakan untuk menghubungkan Nginx dengan layanan backend, yaitu:

- `apache-web` pada port `80`.
- `flask-app` pada port `5000`.

Selanjutnya, blok server pertama diatur untuk menerima lalu lintas HTTP pada port `80` dan mengalihkannya secara otomatis menggunakan redirect `301` menuju koneksi HTTPS pada port `8443`.

Blok server kedua menangani lalu lintas HTTPS pada port `443` di dalam container dan menggunakan sertifikat publik `lab.crt` untuk mengaktifkan enkripsi koneksi.

## 5. Membuat File apache/sites/index.html

Perintah:

```bash
nano apache/sites/index.html
```

**Analisis:**

Gambar tersebut menunjukkan proses pembuatan file `index.html` menggunakan editor teks nano di dalam direktori `apache/sites`.

File HTML sederhana ini nantinya disajikan oleh web server Apache yang berada di belakang Nginx sebagai reverse proxy.

Di dalamnya terdapat elemen judul dasar dan pesan keberhasilan:

> Halaman Bab 4 berhasil dilayani melalui reverse proxy.

Selain itu, terdapat tautan yang mengarah ke endpoint `/api/` untuk menguji backend aplikasi Flask.

Pembuatan file statis ini merupakan langkah penting untuk memastikan bahwa jalur routing dari reverse proxy menuju backend service berfungsi dengan benar.

## 6. Membuat File app/requirements.txt

Perintah:

```bash
nano app/requirements.txt
```

**Analisis:**

File `requirements.txt` dibuat di dalam subdirektori `app` menggunakan editor teks nano. File ini berfungsi untuk mendefinisikan daftar dependensi Python yang dibutuhkan oleh aplikasi backend.

Dependensi yang digunakan telah ditentukan versinya secara spesifik, yaitu:

- Flask versi `3.1.2`.
- Gunicorn versi `23.0.0`.

Daftar dependensi tersebut nantinya dibaca dan diinstal secara otomatis oleh Docker ketika menjalankan proses build container `flask-app`.

Penggunaan versi pustaka yang spesifik membantu menjaga konsistensi lingkungan aplikasi.

## 7. Membuat File app/app.py

Perintah:

```bash
nano app/app.py
```

**Analisis:**

Gambar tersebut memperlihatkan proses pembuatan kode sumber aplikasi backend menggunakan framework Flask yang disimpan di dalam file `app/app.py`.

Skrip ini mendefinisikan rute utama (`/`) untuk memvalidasi keberhasilan akses melalui reverse proxy dengan menampilkan informasi header jaringan.

Selain itu, terdapat rute `/health` yang berfungsi sebagai endpoint pemeriksaan kesehatan aplikasi. Endpoint tersebut digunakan agar Docker Compose dapat mengetahui apakah layanan Flask sudah siap menerima permintaan.

## 8. Membuat File app/Dockerfile

Perintah:

```bash
nano app/Dockerfile
```

**Analisis:**

Dockerfile digunakan untuk membangun image layanan Flask berbasis `python:3.12-slim`.

Konfigurasi di dalamnya mengatur proses penyalinan kode aplikasi dan instalasi dependensi yang telah ditentukan pada file `requirements.txt`.

Selain itu, konfigurasi menerapkan praktik keamanan dengan membuat dan menggunakan akun non-root bernama `appuser`.

Aplikasi kemudian dijalankan menggunakan server Gunicorn pada port `5000`. Penggunaan akun non-root membantu mengurangi risiko keamanan dibandingkan menjalankan aplikasi menggunakan akun root.

## 9. Validasi Konfigurasi

**Analisis:**

Validasi dilakukan untuk memastikan konfigurasi Docker Compose dapat dibaca dengan benar sebelum seluruh layanan dijalankan.

Hasil pemeriksaan menunjukkan bahwa ketiga service yang dibutuhkan telah terdefinisi, yaitu Apache Web, Flask App, dan Nginx Proxy.

Validasi ini membantu memastikan bahwa struktur konfigurasi telah sesuai dengan rancangan web stack praktikum.

## 10. Build dan Menjalankan Stack

**Analisis:**

Gambar tersebut menunjukkan proses eksekusi perintah `docker compose up -d --build` yang berhasil membangun image dan menjalankan seluruh layanan.

Hasil pemeriksaan menunjukkan bahwa container `apache-web`, `flask-app`, dan `proxy` berhasil dijalankan. Flask App juga berada dalam kondisi `healthy`, sedangkan Nginx Proxy aktif dengan pemetaan port yang telah ditentukan.

Log terminal mengonfirmasi bahwa backend Flask dan server Apache berjalan normal. Nginx juga berhasil memuat konfigurasi dari direktori yang dipasang dalam mode read-only tanpa adanya error kritis.

Dengan demikian, seluruh layanan telah siap menerima trafik melalui reverse proxy.

## 11. Pengujian Layanan Web dan TLS

### 11.1 Pengujian HTTP Redirect ke HTTPS

**Analisis:**

Gambar tersebut menampilkan hasil pengujian menggunakan perintah `curl -I` untuk memeriksa respons layanan web lokal pada port HTTP `8080`.

Keluaran menunjukkan status:

```text
HTTP/1.1 301 Moved Permanently
```

Respons tersebut juga menampilkan lokasi pengalihan menuju:

```text
https://localhost:8443/
```

Hasil ini membuktikan bahwa Nginx telah berhasil mengalihkan koneksi HTTP yang tidak terenkripsi
