# LAPORAN PRAKTIKUM BAB 7
## Monitoring Resource dengan Prometheus, cAdvisor, Node Exporter, dan Grafana

**Nama:** Divana Syifa  
**NIM:** 3126640017  
**Mata Kuliah:** DevSecOps

---

## 1. Tujuan

Praktikum Bab 7 bertujuan untuk:

1. Membangun stack monitoring resource menggunakan Prometheus, Grafana, Node Exporter, dan cAdvisor dengan Docker Compose.
2. Membuat recording rule, alert rule, dan unit test rule menggunakan `promtool`.
3. Menyediakan dashboard Grafana yang terprovisi dan dapat direproduksi.
4. Menguji beban container, negative test target down, dan recovery.
5. Mengidentifikasi keterbatasan interpretasi monitoring pada Docker Desktop/WSL 2.

## 2. Batas Interpretasi

Praktikum dijalankan menggunakan WSL 2. Oleh karena itu, Node Exporter dan cAdvisor terutama memantau lingkungan Linux VM tempat Docker Engine berjalan, bukan seluruh resource Windows secara langsung.

Dengan demikian, data CPU dan memori yang ditampilkan pada dashboard merepresentasikan resource lingkungan WSL 2, bukan keseluruhan penggunaan resource laptop.

## 3. Arsitektur Monitoring

Stack monitoring dibangun menggunakan Docker Compose dengan jaringan internal bernama `bab7-monitoring-net`.

Prometheus mengambil data metrics dari Node Exporter melalui endpoint `node-exporter:9100` dan dari cAdvisor melalui endpoint `cadvisor:8080`.

Akses dari laptop hanya disediakan untuk:

- Prometheus: `http://127.0.0.1:9090`
- Grafana: `http://127.0.0.1:3000`

### 3.1 Komponen yang Digunakan

| Komponen | Image | Fungsi |
|---|---|---|
| Prometheus | `prom/prometheus:v3.14.0` | Mengambil dan menyimpan metrics |
| Grafana | `grafana/grafana:13.1.4` | Menampilkan visualisasi metrics |
| Node Exporter | `prom/node-exporter:v1.12.1` | Mengumpulkan metrics resource host |
| cAdvisor | `ghcr.io/google/cadvisor:v0.60.5` | Mengumpulkan metrics container |
| Load Generator | `alpine:3.20` | Menghasilkan beban CPU untuk pengujian |

## 4. Langkah-Langkah Praktikum

### 4.1 Persiapan Direktori dan File Konfigurasi

Membuat direktori dan file konfigurasi yang diperlukan untuk menjalankan stack monitoring. File yang dibuat meliputi konfigurasi Docker Compose, Prometheus, recording rules, alert rules, pengujian rules, provisioning Grafana, serta script verifikasi.

File `.env` dibuat berdasarkan `.env.example` dan diberikan permission terbatas menggunakan `chmod 600`.

### 4.2 Validasi Konfigurasi

Melakukan validasi terhadap script dan konfigurasi menggunakan perintah `bash -n` dan `docker compose config --quiet`.

Seluruh proses validasi berhasil dijalankan tanpa error dan menghasilkan exit code `0`.

### 4.3 Validasi Dashboard Grafana

Validasi file dashboard dilakukan menggunakan perintah:

```bash
python3 -m json.tool bab-7-overview.json
```

Pada pemeriksaan awal ditemukan kesalahan format karena file dashboard berisi script Python, bukan JSON murni. Setelah file diperbaiki, proses validasi berhasil dengan exit code `0`.

### 4.4 Validasi Konfigurasi Prometheus dan Rules

Validasi dilakukan menggunakan `promtool` melalui container Prometheus.

Hasil pemeriksaan menunjukkan:

- Konfigurasi `prometheus.yml` valid.
- Ditemukan dua file rule.
- `recording-rules.yml` berisi lima rules.
- `alert-rules.yml` berisi lima rules.

### 4.5 Menjalankan Stack Monitoring

Melakukan pull image dan menjalankan seluruh service menggunakan Docker Compose.

Pada percobaan awal, proses menjalankan Node Exporter mengalami kendala pada konfigurasi mount propagation. Setelah konfigurasi diperbaiki, seluruh container berhasil berjalan.

### 4.6 Pengujian Unit Test Rules

Pengujian dilakukan menggunakan perintah:

```bash
promtool test rules /etc/prometheus/tests/rules.test.yml
```

Hasil pengujian menunjukkan status `SUCCESS`. Hal ini membuktikan bahwa logika rule `TargetDown` berjalan sesuai skenario pengujian.

### 4.7 Verifikasi Stack Monitoring

Verifikasi dilakukan untuk memastikan Prometheus, Grafana, target monitoring, dan query PromQL dapat digunakan dengan baik.

### 4.8 Pengujian Query PromQL

PromQL digunakan untuk membaca dan menganalisis metrics yang dikumpulkan oleh Prometheus, seperti status target, utilisasi CPU, penggunaan memori, dan penggunaan resource container.

### 4.9 Membuat dan Memeriksa Dashboard Grafana

Dashboard dapat diakses melalui alamat `http://127.0.0.1:3000`.

Dashboard yang disediakan berada pada folder **DevSecOps Lab** dengan nama **Bab 7 — Resource Monitoring**.

Dashboard terdiri dari lima panel utama:

1. Jumlah Target Up.
2. Utilisasi CPU Host.
3. Utilisasi Memori Host.
4. Top 5 CPU Container.
5. Top 5 Memori Container.

### 4.10 Pengujian Beban Container

Pengujian dilakukan dengan menjalankan container load generator untuk menghasilkan penggunaan CPU sebesar 0,5 core.

Query metrics yang diamati:

```promql
container:cpu_usage_cores:rate1m{name=~".*load-generator.*"}
```

Status alert diperiksa menggunakan:

```promql
ALERTS{alertname="ContainerHighCPU"}
```

### 4.11 Negative Test Target Down dan Recovery

Pengujian dilakukan dengan membuat target monitoring tidak tersedia sementara waktu.

Status target diperiksa menggunakan:

```promql
up{job="node-exporter"}
```

Status alert diperiksa menggunakan:

```promql
ALERTS{alertname="TargetDown",alertstate="firing"}
```

Setelah target dipulihkan, nilai `up` diharapkan kembali menjadi `1`.

## 5. Hasil Pengujian

| Pengujian | Hasil |
|---|---|
| Validasi Docker Compose | Berhasil |
| Validasi script Bash | Berhasil |
| Validasi dashboard JSON | Berhasil setelah perbaikan |
| Validasi konfigurasi Prometheus | Berhasil |
| Validasi recording rules | 5 rules terdeteksi |
| Validasi alert rules | 5 rules terdeteksi |
| Unit test menggunakan promtool | SUCCESS |
| Menjalankan container monitoring | Berhasil |

## 6. Kendala dan Solusi

### 6.1 Kesalahan Format JSON

File dashboard berisi script Python, bukan JSON murni. Solusinya adalah menulis ulang file dalam format JSON yang benar.

### 6.2 Kendala Mount Propagation

Docker Compose gagal menjalankan Node Exporter karena penggunaan `rslave` pada WSL 2. Solusinya adalah mengubah konfigurasi mount menjadi `/:/host:ro`.

### 6.3 Kesalahan Nama File

Terdapat file `provider.ymlx` akibat kesalahan pengetikan. File tersebut dihapus dan nama file diperbaiki menjadi `provider.yml`.

### 6.4 Kesalahan Struktur Direktori

Folder `bab-7-cheatsheet-lengkap/` berada di dalam direktori praktikum. Folder tersebut dipindahkan atau dihapus agar struktur direktori lebih rapi.

### 6.5 Kesalahan Penyalinan Perintah Terminal

Prompt terminal ikut disalin bersama perintah sehingga muncul pesan `command not found`. Solusinya adalah menyalin perintah saja tanpa menyertakan prompt terminal.

## 7. Analisis

### 7.1 Interpretasi Metrics pada WSL 2

Metrics host yang ditampilkan Node Exporter merepresentasikan lingkungan Linux VM, bukan seluruh sistem Windows.

### 7.2 Fungsi Recording Rule

Recording rule `instance:node_cpu_utilisation:ratio_rate5m` digunakan untuk menghitung dan menyimpan hasil agregasi utilisasi CPU agar dapat digunakan kembali oleh dashboard dan alert.

### 7.3 Perbedaan Unit Test dan Runtime Test

Unit test menggunakan `promtool` memeriksa logika rule berdasarkan skenario pengujian. Runtime test memeriksa perilaku sistem monitoring secara langsung, termasuk proses scraping dan pemulihan target.

### 7.4 Interpretasi Threshold

Ambang batas CPU dan memori sebesar 90%, serta penggunaan CPU container sebesar 0,30 core, merupakan parameter eksperimen praktikum dan bukan standar universal untuk lingkungan produksi.

### 7.5 Status Target dan Kesehatan Aplikasi

Nilai `up = 1` menunjukkan bahwa Prometheus berhasil melakukan scraping terhadap target. Namun, nilai tersebut tidak selalu menunjukkan bahwa aplikasi di dalam target berfungsi dengan baik.

### 7.6 Penggunaan CPU Container

Penggunaan CPU sebesar 0,5 core dapat terlihat kecil apabila dibandingkan dengan jumlah core host yang banyak. Jumlah core pada lingkungan WSL 2 dapat diperiksa menggunakan:

```bash
nproc
```

### 7.7 Cardinality Metrics

Perubahan label container ketika container dibuat ulang dapat menghasilkan time series baru. Hal ini berpotensi meningkatkan cardinality dan penggunaan penyimpanan Prometheus.

## 8. Aspek Keamanan

Beberapa aspek keamanan yang diterapkan dalam praktikum:

1. Port Prometheus dan Grafana hanya di-bind ke `127.0.0.1`.
2. Endpoint Node Exporter dan cAdvisor tidak dipublikasikan langsung ke host.
3. Anonymous access dan pendaftaran pengguna Grafana dinonaktifkan.
4. Password pada `.env.example` hanya merupakan contoh dan harus diganti jika lingkungan digunakan oleh pihak lain.
5. File `.env` diberikan permission `600` dan dimasukkan ke `.gitignore`.
6. Opsi `no-new-privileges` dan `read_only` digunakan pada beberapa container.
7. cAdvisor menggunakan `privileged: true`, sehingga perlu diperhatikan karena memberikan akses host yang luas.
8. Penggunaan `sslmode=disable` pada PostgreSQL hanya dapat diterima untuk lingkungan lab lokal.

## 9. Pembersihan Lingkungan Praktikum

Setelah praktikum selesai, stack monitoring dapat dihentikan menggunakan perintah:

```bash
docker compose down
```

Perintah tersebut menghentikan dan menghapus container serta jaringan yang dibuat oleh Docker Compose tanpa menghapus volume data.

## 10. Kesimpulan

Praktikum Bab 7 berhasil membangun stack monitoring resource menggunakan Prometheus, Grafana, Node Exporter, dan cAdvisor dengan Docker Compose pada lingkungan WSL 2.

Konfigurasi Docker Compose, file dashboard JSON, serta konfigurasi Prometheus berhasil divalidasi. Pemeriksaan `promtool` menemukan lima recording rules dan lima alert rules, sedangkan unit test berhasil dijalankan dengan status `SUCCESS`.

Melalui praktikum ini, dapat dipahami bahwa Prometheus berfungsi mengumpulkan dan mengevaluasi metrics, Grafana menampilkan visualisasi, Node Exporter memantau resource host, sedangkan cAdvisor memantau penggunaan resource container.

Praktikum ini juga menunjukkan pentingnya memahami batas interpretasi metrics, menguji alert melalui unit test dan runtime test, serta menerapkan konfigurasi keamanan yang sesuai dengan lingkungan penggunaan.
