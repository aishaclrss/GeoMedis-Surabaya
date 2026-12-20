# GeoMedis Surabaya
### Mini Geoportal Rute Layanan Kesehatan dan Analisis Aksesibilitas Rumah Sakit

**Kelompok 7 — Teknik Geomatika, Institut Teknologi Sepuluh Nopember (ITS)**

GeoMedis Surabaya merupakan aplikasi WebGIS yang dikembangkan untuk menyajikan informasi spasial mengenai persebaran rumah sakit, aksesibilitas pelayanan kesehatan, serta potensi hambatan perjalanan di Kota Surabaya. Aplikasi ini mengintegrasikan data spasial, analisis PostgreSQL/PostGIS, visualisasi peta interaktif, dan layanan interoperabilitas geospasial.

**Akses aplikasi:** https://geomedis-surabaya-black.vercel.app/

**Repository:** https://github.com/aishaclrss/GeoMedis-Surabaya

---

## 1. Latar Belakang

Aksesibilitas pelayanan kesehatan tidak hanya dipengaruhi oleh keberadaan fasilitas rumah sakit, tetapi juga oleh lokasi, jaringan jalan, jarak perjalanan, serta hambatan transportasi.

GeoMedis Surabaya dikembangkan untuk membantu pengguna memahami persebaran rumah sakit dan memperoleh informasi mengenai alternatif perjalanan menuju fasilitas kesehatan di Kota Surabaya.

## 2. Tujuan Pengembangan

1. Mengintegrasikan data rumah sakit, batas administrasi kecamatan, jaringan jalan, titik bottleneck, dan jalur rel kereta api.
2. Menganalisis ketimpangan persebaran rumah sakit antar-kecamatan.
3. Mengidentifikasi rumah sakit dan titik hambatan berdasarkan radius pencarian.
4. Menyajikan estimasi rute perjalanan menuju rumah sakit.
5. Menyediakan layanan interoperabilitas WMS dan WFS.

## 3. Fitur Utama

### A. Rute Layanan Kesehatan
- Peta interaktif Kota Surabaya.
- Pencarian rumah sakit berdasarkan lokasi pengguna.
- Analisis radius rumah sakit dan titik bottleneck.
- Estimasi rute menggunakan OSRM.
- Penyesuaian estimasi waktu berdasarkan jam sibuk, hujan, dan potensi tundaan perlintasan kereta api.
- Ekspor peta ke PDF.

### B. Persebaran Layanan
- Dashboard persebaran rumah sakit pada 31 kecamatan.
- Klasifikasi zona aman, risiko sedang, dan risiko tinggi.
- Informasi jumlah rumah sakit dan luas wilayah.
- Ekspor data hasil analisis.

### C. Katalog Rumah Sakit
- Direktori 68 rumah sakit rujukan.
- Informasi nama, alamat, kelas, tipe, dan nomor telepon.
- Penyaringan berdasarkan kelas rumah sakit.

### D. Layanan WMS/WFS
- Publikasi informasi geospasial melalui layanan OGC.
- WMS untuk penyajian peta.
- WFS untuk akses fitur spasial beserta atributnya.
- Mendukung pengujian interoperabilitas menggunakan QGIS Desktop.

### E. Tentang
- Informasi proyek.
- Metadata dataset.
- Informasi sumber data.
- Dokumentasi fungsi analisis spasial.

## 4. Dataset dan Sumber Data

| No. | Dataset | Geometri | Jumlah |
|---|---|---|---:|
| 1 | Rumah sakit | Point | 68 |
| 2 | Titik bottleneck perlintasan KA | Point | 160 |
| 3 | Batas administrasi kecamatan | MultiPolygon | 31 |
| 4 | Jaringan jalan | MultiLineString | 8.626 |
| 5 | Jalur rel kereta api | MultiLineString | 120 |

### Sumber data
- **Kementerian Kesehatan RI:** data rumah sakit.
- **OpenStreetMap:** titik perlintasan kereta api dan atribut nama jalan.
- **BIG / Ina-Geoportal:** batas administrasi kecamatan dan jaringan jalan serta jalur rel dari RBI.

Data disimpan menggunakan sistem koordinat EPSG:32749 untuk pengolahan metrik dan ditransformasikan ke EPSG:4326 untuk penyajian peta web.

## 5. Teknologi yang Digunakan

| Komponen | Teknologi |
|---|---|
| Bahasa pemrograman | Python 3.11 |
| Backend | Shiny for Python |
| Frontend peta | Leaflet.js 1.9.4 |
| Basis data | PostgreSQL 15 |
| Ekstensi spasial | PostGIS |
| Administrasi basis data | pgAdmin 4 |
| Server geospasial | GeoServer |
| Layanan interoperabilitas | WMS dan WFS |
| Routing | OSRM |
| Informasi cuaca | Open-Meteo API |
| GIS Desktop | QGIS |
| Version control | Git dan GitHub |
| Deployment | Posit Connect Cloud |

## 6. Struktur Folder Proyek

```text
SHINY FOR PHYTON/
│
├── 01. DATA/
│   ├── rumah_sakit.geojson
│   ├── bottleneck_rel_ka.json
│   ├── wilayah_kecamatan.geojson
│   ├── jaringan_jalan_bernama.geojson
│   ├── rel_ka.geojson
│   ├── metadata.csv
│   └── sumber_data.csv
│
├── 02. SQL/
│   ├── 01_aktivasi_postgis.sql
│   ├── 02_tabel_dan_indeks.sql
│   ├── 03_contoh_query.sql
│   ├── 04_views_functions.sql
│   └── 05_catat_endpoint_ogc.sql
│
├── 03. SCRIPT/
│   ├── 01_Program.py
│   └── 02_UI.py
│
├── 04. DOCS/
│   └── Dokumentasi proyek
│
├── 05. EVALUASI/
│   └── Berkas evaluasi dan QA
│
├── 06. UJI GEOSERVER/
│   └── Skrip dan hasil pengujian
│
├── app.py
├── main.py
├── requirements.txt
├── pyproject.toml
├── .env.example
├── .gitignore
├── LICENSE
└── README.md
```

## 7. Instalasi dan Konfigurasi

### Persyaratan
- Python 3.11 atau versi yang sesuai dengan konfigurasi proyek.
- PostgreSQL dengan ekstensi PostGIS.
- Git.
- Koneksi internet untuk layanan eksternal.

### A. Clone Repository

```bash
git clone https://github.com/aishaclrss/GeoMedis-Surabaya.git
cd GeoMedis-Surabaya
```

Masuk ke direktori proyek apabila diperlukan:

```bash
cd "SHINY FOR PHYTON"
```

### B. Membuat Virtual Environment

Windows:

```bash
python -m venv .venv
.venv\Scripts\activate
```

### C. Instalasi Pustaka

```bash
pip install -r requirements.txt
```

### D. Konfigurasi Database

Buat file `.env` berdasarkan `.env.example`, kemudian sesuaikan konfigurasi berikut dengan database masing-masing:

```env
PGHOST=localhost
PGPORT=5432
PGUSER=postgres
PGPASSWORD=isi_password_database
PGDATABASE=geomedis_surabaya
```

**Penting:** Jangan mengunggah file `.env` yang berisi password atau kredensial ke repository publik.

### E. Menjalankan Aplikasi

```bash
shiny run --reload app.py
```

Alamat lokal aplikasi mengikuti alamat dan port yang ditampilkan oleh Shiny saat dijalankan.

## 8. Fungsi Analisis Spasial

GeoMedis Surabaya menggunakan fungsi PostgreSQL/PostGIS berikut:

| Fungsi | Kegunaan |
|---|---|
| `fn_disparity_kecamatan()` | Menghitung jumlah rumah sakit dan klasifikasi zona per kecamatan. |
| `fn_rs_dalam_radius()` | Mencari rumah sakit dalam radius tertentu. |
| `fn_bottleneck_sekitar_titik()` | Mengidentifikasi titik bottleneck di sekitar lokasi pengguna. |

Fungsi spasial pendukung mencakup ST_Intersects, ST_DWithin, ST_Distance, ST_Area, dan ST_Transform.

Indeks spasial GiST digunakan untuk membantu efisiensi pencarian berbasis geometri.

## 9. Endpoint Layanan OGC

Layanan geospasial publik GeoMedis Surabaya tersedia melalui endpoint berikut:

**WMS**

```text
https://azelsva-geomedicsurabaya.share.connect.posit.cloud/geoserver/Geomedis/wms
```

**WFS**

```text
https://azelsva-geomedicsurabaya.share.connect.posit.cloud/geoserver/Geomedis/wfs
```

Operasi layanan meliputi:
- WMS: GetCapabilities dan GetMap.
- WFS: GetCapabilities, DescribeFeatureType, dan GetFeature.

Endpoint dapat digunakan untuk pengujian interoperabilitas melalui QGIS Desktop maupun perangkat lunak GIS lain yang mendukung standar OGC.

## 10. Pengujian dan Evaluasi

Evaluasi GeoMedis Surabaya mencakup:

1. Pengujian fungsional aplikasi.
2. Pengujian usability menggunakan System Usability Scale (SUS).
3. Pengujian kualitas basis data melalui sembilan indikator QA.
4. Pengujian interoperabilitas WMS dan WFS.
5. Pengujian kinerja layanan geospasial.
6. Evaluasi kesiapan Infrastruktur Informasi Geospasial (IIG).

Hasil evaluasi dan bukti pengujian didokumentasikan pada folder `05. EVALUASI` dan `06. UJI GEOSERVER`.

## 11. Tim Pengembang

**Kelompok 7 — Program Studi S-1 Teknik Geomatika, ITS**

- Yurizka Salsabillah — 5016241034
- Aisha Clarissa Suwono — 5016241053
- Devya Laksmi Wardhani — 5016241075
- Avisa Azalia — 5016241098

**Mata Kuliah:** Infrastruktur Informasi Geospasial

**Institut Teknologi Sepuluh Nopember (ITS)**

Surabaya, 2026

---

## 12. Lisensi dan Penggunaan Data

Penggunaan kembali aplikasi dan dataset perlu memperhatikan lisensi perangkat lunak, ketentuan penyedia data, serta atribusi sumber data masing-masing. Data dari Kementerian Kesehatan RI, OpenStreetMap, dan BIG tetap mengikuti ketentuan penggunaan dari penyedia terkait.
