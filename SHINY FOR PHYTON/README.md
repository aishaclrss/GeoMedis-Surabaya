 <div align="center">

# GEOMEDIS SURABAYA

### Mini Geoportal Rute Layanan Kesehatan dan Analisis Aksesibilitas Rumah Sakit

**WebGIS untuk Analisis Persebaran Fasilitas Kesehatan, Aksesibilitas Perjalanan, dan Potensi Hambatan Transportasi di Kota Surabaya**

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)
![Shiny](https://img.shields.io/badge/Shiny_for_Python-1.0+-4F9DA6)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-336791?logo=postgresql&logoColor=white)
![PostGIS](https://img.shields.io/badge/Spatial_Database-PostGIS-336791)
![Leaflet](https://img.shields.io/badge/Leaflet-1.9.4-199900?logo=leaflet)
![OGC](https://img.shields.io/badge/OGC-WMS%20%7C%20WFS-2673A8)
![GIS](https://img.shields.io/badge/GIS-QGIS-589632?logo=qgis&logoColor=white)

[**Buka Aplikasi GeoMedis**](https://azelsva-geomedicsurabaya.share.connect.posit.cloud/) · [Layanan WMS/WFS](https://azelsva-geomedicsurabaya.share.connect.posit.cloud/wms-wfs) · [Panduan Layanan OGC](PANDUAN_LAYANAN.md)

**Kelompok 7 | Teknik Geomatika | Institut Teknologi Sepuluh Nopember | 2026**

</div>

---

# 1. About Project

GeoMedis Surabaya merupakan aplikasi Web Geographic Information System (WebGIS) yang dikembangkan sebagai mini geoportal untuk mengintegrasikan informasi geospasial mengenai persebaran rumah sakit, aksesibilitas pelayanan kesehatan, jaringan transportasi, dan potensi hambatan perjalanan di Kota Surabaya.

Proyek ini merupakan bagian dari Evaluasi Akhir Semester (EAS) mata kuliah Infrastruktur Informasi Geospasial (CM234971), Departemen Teknik Geomatika, Fakultas Teknik Sipil, Perencanaan, dan Kebumian, Institut Teknologi Sepuluh Nopember (ITS).

GeoMedis Surabaya mengintegrasikan lima dataset spasial ke dalam basis data PostgreSQL/PostGIS. Data tersebut dimanfaatkan melalui fungsi analisis spasial, pemodelan rute perjalanan, visualisasi peta interaktif, dashboard, katalog fasilitas kesehatan, serta layanan interoperabilitas Open Geospatial Consortium (OGC).

Tiga fokus utama pengembangan:

1. **Healthcare Distribution Analysis:** menganalisis persebaran rumah sakit dan ketimpangan ketersediaan fasilitas kesehatan pada 31 kecamatan.
2. **Healthcare Accessibility Analysis:** mengidentifikasi rumah sakit terdekat, potensi hambatan perjalanan, dan estimasi waktu tempuh melalui jaringan jalan.
3. **Geospatial Interoperability:** menyediakan layanan WMS dan WFS agar informasi geospasial dapat digunakan oleh aplikasi GIS lain, termasuk QGIS Desktop.

# 2. Project Information

| Parameter | Keterangan |
|---|---|
| Nama proyek | GeoMedis Surabaya |
| Jenis sistem | Mini Geoportal / WebGIS |
| Mata kuliah | Infrastruktur Informasi Geospasial |
| Kode mata kuliah | CM234971 |
| Institusi | Institut Teknologi Sepuluh Nopember |
| Program studi | S-1 Teknik Geomatika |
| Wilayah penelitian | Kota Surabaya, Jawa Timur |
| Periode pengembangan | 2026 |
| Basis data | PostgreSQL 15 + PostGIS |
| CRS penyimpanan | EPSG:32749 |
| CRS tampilan | EPSG:4326 |
| Platform aplikasi | Shiny for Python |
| Layanan geospasial | WMS dan WFS |

## 2.1 Development Team

| No. | Nama | NRP |
|---|---|---|
| 1 | Yurizka Salsabillah | 5016241034 |
| 2 | Aisha Clarissa Suwono | 5016241053 |
| 3 | Devya Laksmi Wardhani | 5016241075 |
| 4 | Avisa Azalia | 5016241098 |

# 3. System Workflow

Pengembangan GeoMedis Surabaya dilakukan melalui tahapan pengumpulan data, standardisasi koordinat, pengolahan dan validasi geometri, pembangunan basis data spasial, analisis, pengembangan aplikasi, hingga publikasi layanan geospasial.

## 3.1 Data Processing Workflow

```mermaid
flowchart TD
    A["Pengumpulan Data Spasial<br/>Kemenkes, BIG, OSM"]
    B["Prapengolahan Data<br/>Pemeriksaan atribut dan geometri"]
    C["Transformasi CRS<br/>EPSG:4326 ke EPSG:32749"]
    D["Validasi Geometri<br/>Normalisasi dan pemeriksaan"]
    E[("PostgreSQL + PostGIS")]
    F["Primary Key dan Indeks GiST"]
    G["Fungsi Analisis Spasial"]
    H["Pengembangan WebGIS"]
    I["Publikasi WMS/WFS dan REST API"]
    J["Pengujian, QA, dan Evaluasi"]

    A --> B --> C --> D --> E
    E --> F --> G --> H --> I --> J
```

## 3.2 System Architecture

Arsitektur sistem terdiri atas komponen utama berikut:

- **Data Source:** dataset rumah sakit, kecamatan, jaringan jalan, titik bottleneck, dan jalur rel.
- **Spatial Database:** PostgreSQL/PostGIS untuk penyimpanan dan pemrosesan data spasial.
- **Backend:** Python dan Shiny for Python untuk mengelola logika aplikasi serta analisis.
- **Frontend:** Shiny dan Leaflet.js untuk menyajikan antarmuka serta peta interaktif.
- **External Services:** OSRM dan Open-Meteo untuk mendukung estimasi perjalanan dan informasi cuaca.
- **OGC Services:** WMS dan WFS untuk interoperabilitas data dengan aplikasi GIS.
- **Deployment:** Posit Connect Cloud untuk publikasi aplikasi dan endpoint daring.

```mermaid
flowchart TB
    A["DATA SOURCES<br/>Kemenkes | BIG | OpenStreetMap"]
    B["DATA PROCESSING<br/>Python ETL | CRS | Geometry Validation"]
    C[("POSTGRESQL + POSTGIS<br/>geomedis_surabaya")]
    D["BACKEND<br/>Shiny for Python | Python | REST API"]
    E["FRONTEND<br/>Leaflet.js | Dashboard | Catalog"]
    F["EXTERNAL SERVICES<br/>OSRM | Open-Meteo"]
    G["OGC SERVICES<br/>WMS | WFS"]
    H["QGIS DESKTOP"]
    I["POSIT CONNECT CLOUD<br/>WebGIS GeoMedis"]

    A --> B --> C
    C --> D
    F <--> D
    D --> E
    C --> G
    G --> H
    D --> I
    G --> I
```

**Catatan:** GeoServer digunakan pada lingkungan pengembangan dan publikasi layer lokal. Pada deployment cloud, aplikasi juga menyediakan handler WMS/WFS bawaan. Mekanisme keduanya dibedakan dalam proses konfigurasi dan pengujian.

# 4. Features of GeoMedis

GeoMedis Surabaya menyediakan lima halaman utama yang terintegrasi.

## 4.1 Rute Layanan Kesehatan

Halaman utama untuk menentukan lokasi asal, menemukan kandidat rumah sakit, dan menampilkan estimasi perjalanan.

Fitur:
- Peta interaktif Kota Surabaya.
- Penentuan lokasi melalui klik peta.
- Penggunaan koordinat GPS pengguna.
- Pencarian kandidat rumah sakit.
- Perhitungan rute melalui OSRM.
- Analisis radius rumah sakit dan bottleneck.
- Penyesuaian waktu tempuh.
- Simulasi Detour Flyover.
- Ekspor peta kartografi A3 dalam PDF.

## 4.2 Dashboard Persebaran Layanan

Menyajikan informasi distribusi rumah sakit berdasarkan wilayah administrasi kecamatan.

| Jumlah rumah sakit | Kategori |
|---|---|
| ≥ 2 | Aman |
| 1 | Risiko Sedang |
| 0 | Risiko Tinggi |

Dashboard dilengkapi informasi jumlah rumah sakit, luas wilayah, status zona, serta fasilitas ekspor data.

## 4.3 Katalog Rumah Sakit

Direktori rumah sakit rujukan yang memuat kode, nama, alamat, nomor telepon, kepemilikan, kelas, tipe, dan jenis fasilitas.

Pengguna dapat melakukan pencarian dan penyaringan berdasarkan kelas rumah sakit.

## 4.4 Layanan WMS/WFS

Menyediakan layanan interoperabilitas geospasial melalui standar OGC.

| Operasi | Fungsi |
|---|---|
| GetCapabilities | Informasi kemampuan layanan |
| GetMap | Menghasilkan gambar peta |
| DescribeFeatureType | Menampilkan struktur atribut |
| GetFeature | Mengambil fitur beserta atribut dan geometri |

## 4.5 Halaman Tentang

Memuat informasi proyek, sumber data, metadata, fungsi analisis PostGIS, serta dokumentasi sistem.

# 5. Application Interface

GeoMedis Surabaya memiliki lima halaman aplikasi yang saling terintegrasi. Setiap halaman dirancang untuk memenuhi kebutuhan pengguna dalam mengakses informasi fasilitas kesehatan dan melakukan analisis spasial.

| No. | Halaman | Alamat | Fungsi Utama |
|---|---|---|---|
| 1 | Rute Layanan Kesehatan | `/peta` | Peta interaktif, pencarian rumah sakit, routing, dan analisis radius |
| 2 | Persebaran Layanan | `/dashboard` | Dashboard distribusi rumah sakit dan klasifikasi zona |
| 3 | Katalog Rumah Sakit | `/katalog` | Direktori dan penyaringan rumah sakit |
| 4 | Layanan WMS/WFS | `/wms-wfs` | Informasi endpoint dan interoperabilitas OGC |
| 5 | Tentang | `/tentang` | Profil proyek, metadata, dan informasi analisis |

## 5.1 Main Map — Rute Layanan Kesehatan

Halaman utama menyediakan visualisasi jaringan jalan, rumah sakit, batas administrasi, jalur rel, dan titik bottleneck.

Komponen utama:

- Kontrol layer untuk mengatur visibilitas data spasial.
- Pilihan basemap.
- Penentuan lokasi asal.
- Pencarian rumah sakit.
- Hasil perhitungan rute OSRM.
- Informasi waktu tempuh dan prioritas.
- Ekspor peta kartografi PDF.

## 5.2 Dashboard Persebaran Layanan

Menyajikan hasil analisis distribusi rumah sakit pada 31 kecamatan.

Informasi yang ditampilkan mencakup kode kecamatan, nama kecamatan, luas wilayah, jumlah rumah sakit, dan klasifikasi zona.

## 5.3 Katalog Rumah Sakit

Menyediakan direktori 68 rumah sakit rujukan dengan fitur pencarian, filter kelas, serta informasi atribut fasilitas kesehatan.

## 5.4 Layanan WMS dan WFS

Menyediakan informasi endpoint layanan geospasial serta contoh akses data melalui standar OGC.

## 5.5 Integrasi QGIS Desktop

Layanan WMS dan WFS dapat digunakan sebagai sumber data eksternal pada QGIS Desktop untuk visualisasi, pengambilan fitur, dan pemeriksaan atribut.

# 6. Study Area

Wilayah penelitian adalah Kota Surabaya, Provinsi Jawa Timur, dengan unit analisis sebanyak 31 kecamatan.

Pemilihan wilayah didasarkan pada kebutuhan informasi persebaran fasilitas kesehatan, perbedaan jumlah rumah sakit antarwilayah, kompleksitas jaringan transportasi perkotaan, keberadaan perlintasan kereta api sebidang, serta ketersediaan data geospasial.

# 7. Spatial Dataset

## 7.1 Dataset Inventory

| Kode | Dataset | Geometri | Jumlah | Sumber |
|---|---|---|---:|---|
| DS01 | Rumah sakit | Point | 68 | Kemenkes RI |
| DS02 | Titik bottleneck | Point | 160 | OpenStreetMap |
| DS03 | Wilayah kecamatan | MultiPolygon | 31 | BIG / Ina-Geoportal |
| DS04 | Jaringan jalan | MultiLineString | 8.624 setelah QA | BIG dan OSM |
| DS05 | Jalur rel KA | MultiLineString | 120 | BIG / RBI 1:25.000 |

**Catatan jaringan jalan:** data awal berjumlah 8.626 fitur. Dua geometri kosong dihapus pada proses QA sehingga jumlah pada database operasional menjadi 8.624 fitur.

## 7.2 Coordinate Reference System

| Parameter | Nilai |
|---|---|
| CRS sumber | EPSG:4326 |
| CRS penyimpanan | EPSG:32749 |
| CRS tampilan web | EPSG:4326 |
| Proyeksi | WGS 84 / UTM Zone 49S |
| Satuan pengukuran | Meter |

Transformasi koordinat dilakukan agar operasi pengukuran jarak, panjang, dan luas dapat menggunakan satuan metrik.

## 7.3 Data Attribution

- Kementerian Kesehatan RI — data fasilitas rumah sakit.
- OpenStreetMap — informasi titik perlintasan sebidang dan atribut jaringan jalan.
- Badan Informasi Geospasial — data batas administrasi, jaringan jalan, dan jalur rel.

Metadata dan rincian sumber data tersedia pada `metadata.csv` dan `sumber_data.csv`.

# 8. Spatial Database Design

Basis data menggunakan PostgreSQL dan ekstensi PostGIS dengan nama `geomedis_surabaya`.

## 8.1 Database Schema

| Tabel | Geometri | Keterangan |
|---|---|---|
| `wilayah_kecamatan` | MultiPolygon | Batas administrasi kecamatan |
| `rumah_sakit` | Point | Data fasilitas kesehatan |
| `titik_bottleneck` | Point | Titik perlintasan sebidang |
| `jaringan_jalan` | MultiLineString | Jaringan transportasi jalan |
| `rel_ka` | MultiLineString | Jalur kereta api |
| `dataset_metadata` | Non-spasial | Katalog metadata |

Seluruh tabel spasial menggunakan primary key, kolom geometri, dan indeks GiST sesuai rancangan basis data yang diuji.

## 8.2 Spatial Indexing

Indeks GiST digunakan untuk mendukung efisiensi kueri spasial, terutama operasi:

- `ST_Intersects`
- `ST_DWithin`
- `ST_Distance`

## 8.3 Stored Spatial Functions

| Fungsi | Kegunaan |
|---|---|
| `fn_disparity_kecamatan()` | Menghitung jumlah rumah sakit dan klasifikasi zona |
| `fn_rs_dalam_radius()` | Mencari rumah sakit dalam radius tertentu |
| `fn_bottleneck_sekitar_titik()` | Mengidentifikasi titik hambatan di sekitar lokasi |

Fungsi dan view disimpan pada `02. SQL/04_views_functions.sql`.

# 9. Spatial Analysis Methodology

## 9.1 Healthcare Distribution Analysis

Analisis distribusi rumah sakit dilakukan dengan menghubungkan geometri titik rumah sakit dan poligon kecamatan menggunakan `ST_Intersects`.

Hasil penghitungan jumlah fasilitas digunakan untuk mengklasifikasikan ketersediaan rumah sakit.

## 9.2 Radius Analysis

Pencarian rumah sakit di sekitar lokasi pengguna dilakukan menggunakan `ST_DWithin`, sedangkan jarak dihitung menggunakan `ST_Distance`.

Radius pencarian rumah sakit adalah 5 km.

## 9.3 Bottleneck Analysis

Analisis bottleneck mengidentifikasi titik perlintasan kereta api dalam radius 3 km dari lokasi pengguna.

Proses ini menggunakan `ST_DWithin` dan `ST_Distance`.

## 9.4 Network Routing

Perhitungan rute menggunakan OSRM melalui jaringan jalan.

Sistem memilih kandidat rumah sakit berdasarkan jarak awal, kemudian menggunakan matriks OSRM untuk memperkirakan waktu perjalanan.

Model estimasi waktu tempuh:

```text
Waktu tempuh =
(Durasi OSRM × Faktor Jam Sibuk × Faktor Hujan)
+ Penalti Perlintasan
```

| Parameter | Nilai |
|---|---:|
| Faktor jam sibuk | 1,35 |
| Faktor hujan | 1,15 |
| Penalti perlintasan | 10 menit |
| Radius rumah sakit | 5 km |
| Radius bottleneck | 3 km |

Jam sibuk yang digunakan adalah 06.30–09.00 dan 16.00–19.30 WIB.

Penalti tersebut merupakan asumsi pemodelan, bukan pengukuran tundaan aktual di lapangan.

## 9.5 Hospital Priority Classification

| Waktu tempuh | Kelas prioritas |
|---|---|
| ≤ 12 menit | P1 — Terdekat |
| > 12–25 menit | P2 — Dekat |
| > 25–40 menit | P3 — Sedang |
| > 40–55 menit | P4 — Jauh |
| > 55 menit | P5 — Kritis |

# 10. Technology Stack

| Lapisan | Teknologi | Kegunaan |
|---|---|---|
| Programming | Python 3.11 | Pemrosesan dan backend |
| Framework | Shiny for Python | Aplikasi web |
| Frontend Map | Leaflet.js | Visualisasi interaktif |
| Database | PostgreSQL 15 | Manajemen data |
| Spatial Extension | PostGIS | Analisis geospasial |
| Database GUI | pgAdmin 4 | Administrasi database |
| Geospatial Server | GeoServer | Publikasi OGC lokal |
| Routing | OSRM | Estimasi rute |
| Weather | Open-Meteo | Informasi cuaca |
| GIS Client | QGIS Desktop | Pengujian layanan |
| PDF | ReportLab | Ekspor peta |
| Coordinate Transformation | PyProj | Transformasi koordinat |
| Version Control | Git / GitHub | Pengelolaan source code |
| Deployment | Posit Connect Cloud | Publikasi aplikasi |

# 11. Repository Structure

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
│   ├── 05_catat_endpoint_ogc.sql
│   ├── 06_hapus_geometri_kosong.sql
│   └── qa_akhir.sql
│
├── 03. SCRIPT/
│   ├── 01_Program.py
│   └── 02_UI.py
│
├── 04. DOCS/
│   └── Dokumentasi dan laporan
│
├── 05. EVALUASI/
│   ├── uji_pengguna_sus.csv
│   ├── hasil_sus.csv
│   ├── hasil_kinerja.csv
│   ├── evaluasi_kesiapan_iig.csv
│   └── checklist_penyerahan.md
│
├── 06. UJI GEOSERVER/
│   └── Skrip dan bukti pengujian
│
├── app.py
├── main.py
├── requirements.txt
├── pyproject.toml
├── .env.example
├── .gitignore
├── LICENSE
├── PANDUAN_LAYANAN.md
└── README.md
```

Nama berkas dan struktur direktori mengikuti versi aktual yang tersedia pada repository.

# 12. Installation and Setup

## 12.1 System Requirements

Persyaratan:
- Python 3.11 atau versi sesuai konfigurasi proyek.
- PostgreSQL dan PostGIS.
- Git.
- Koneksi internet.
- QGIS Desktop untuk pengujian interoperabilitas.
- GeoServer lokal apabila ingin melakukan pengujian publikasi GeoServer secara mandiri.

## 12.2 Clone Repository

```bash
git clone https://github.com/aishaclrss/GeoMedis-Surabaya.git
cd GeoMedis-Surabaya
```

Jika kode aplikasi berada di dalam subdirektori:

```bash
cd "SHINY FOR PHYTON"
```

## 12.3 Create Virtual Environment

Windows:

```powershell
python -m venv .venv
.venv\Scripts\activate
```

Linux/macOS:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

## 12.4 Install Dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

## 12.5 Environment Configuration

Buat file `.env` berdasarkan `.env.example`.

Contoh konfigurasi:

```env
PGHOST=localhost
PGPORT=5432
PGUSER=postgres
PGPASSWORD=your_local_password
PGDATABASE=geomedis_surabaya
```

Sesuaikan konfigurasi dengan PostgreSQL yang digunakan.

**Security Notice:** Jangan mengunggah `.env`, password, token, atau kredensial server ke repository publik.

## 12.6 Database Initialization

Urutan persiapan database:

1. Buat database `geomedis_surabaya`.
2. Aktifkan ekstensi PostGIS.
3. Jalankan SQL aktivasi PostGIS.
4. Jalankan SQL pembuatan tabel dan indeks.
5. Jalankan SQL fungsi dan view.
6. Impor dataset dari folder `01. DATA`.
7. Periksa jumlah fitur, metadata, dan validitas geometri.
8. Jalankan QA akhir.

Contoh perintah impor:

```powershell
python "03. SCRIPT\01_Program.py" --import-postgis
```

Pastikan konfigurasi koneksi PostgreSQL tersedia sebelum proses impor dilakukan.

## 12.7 Run Application

```bash
python -m shiny run --reload app.py
```

Setelah server aktif, buka alamat lokal yang ditampilkan pada terminal, umumnya:

```text
http://127.0.0.1:8000
```

# 13. OGC Services and REST API

## 13.1 Public OGC Endpoints

**GeoMedis WebGIS**

https://azelsva-geomedicsurabaya.share.connect.posit.cloud/

**WMS Endpoint**

```text
https://azelsva-geomedicsurabaya.share.connect.posit.cloud/geoserver/Geomedis/wms
```

**WFS Endpoint**

```text
https://azelsva-geomedicsurabaya.share.connect.posit.cloud/geoserver/Geomedis/wfs
```

## 13.2 WMS GetCapabilities

```text
?service=WMS&request=GetCapabilities
```

## 13.3 WMS GetMap

```text
service=WMS
request=GetMap
version=1.3.0
layers=Geomedis:rumah_sakit
crs=EPSG:4326
bbox=...
width=800
height=600
format=image/png
```

## 13.4 WFS GetCapabilities

```text
?service=WFS&request=GetCapabilities
```

## 13.5 WFS GetFeature

```text
service=WFS
version=2.0.0
request=GetFeature
typeNames=Geomedis:rumah_sakit
outputFormat=application/json
```

## 13.6 REST API

| Endpoint | Metode | Kegunaan |
|---|---|---|
| `/api/health` | GET | Pemeriksaan status sistem |
| `/api/route` | GET | Perhitungan rute |
| `/api/analisis/disparity` | GET | Analisis disparitas kecamatan |
| `/api/analisis/radius-rs` | GET | Pencarian rumah sakit dalam radius |
| `/api/analisis/bottleneck-sekitar` | GET | Pencarian titik bottleneck |
| `/api/export/csv` | GET | Ekspor hasil disparitas |
| `/api/export/rs-csv` | GET | Ekspor katalog rumah sakit |
| `/api/export/dataset/{layer}` | GET | Ekspor dataset GeoJSON |
| `/api/export/pdf` | GET | Ekspor peta kartografi A3 |

Parameter permintaan mengikuti definisi endpoint pada source code dan dokumentasi layanan.

# 14. Testing and Quality Assurance

## 14.1 Functional Testing

Pengujian meliputi:
- Navigasi seluruh halaman.
- Pencarian rumah sakit.
- Penentuan lokasi pengguna.
- Perhitungan rute.
- Pengaturan visibilitas layer.
- Detour Flyover.
- Dashboard dan katalog.
- Ekspor CSV, GeoJSON, dan PDF.
- Konektivitas layanan OGC.

## 14.2 Database Quality Assurance

QA akhir menggunakan sembilan indikator:

| No. | Pemeriksaan |
|---:|---|
| 1 | Jumlah tabel spasial |
| 2 | Primary Key |
| 3 | Indeks GiST |
| 4 | SRID dan tipe geometri |
| 5 | Kesesuaian jumlah fitur dengan metadata |
| 6 | Geometri NULL, kosong, atau tidak valid |
| 7 | Pencatatan dataset pada metadata |
| 8 | Kelengkapan metadata wajib |
| 9 | Pencatatan endpoint WMS |

Target pemeriksaan adalah seluruh indikator berstatus `OK`.

Pengujian dilakukan pada basis data utama dan basis data hasil restore.

## 14.3 Usability Testing — SUS

Evaluasi usability menggunakan System Usability Scale (SUS).

Prosedur:
1. Melibatkan minimal tiga penguji di luar kelompok.
2. Memberikan lima skenario tugas.
3. Mencatat keberhasilan setiap tugas.
4. Mencatat waktu penyelesaian.
5. Mengumpulkan sepuluh jawaban SUS.
6. Menghitung skor masing-masing penguji dan rata-rata.

Perhitungan:
- Butir ganjil: skor jawaban dikurangi 1.
- Butir genap: 5 dikurangi skor jawaban.
- Total kontribusi dikalikan 2,5.

Skor berada pada skala 0–100 dan bukan persentase keberhasilan tugas.

## 14.4 OGC Performance Testing

Pengujian dilakukan terhadap WMS GetMap dan WFS GetFeature.

Setiap layer diuji sepuluh kali untuk memperoleh:
- Jumlah request.
- Jumlah kegagalan.
- Median waktu respons.
- P95.
- Waktu maksimum.
- Status terhadap ambang 5 detik.

Hasil pengujian dicatat dalam `hasil_kinerja.csv`.

Pengujian sebelum dan sesudah optimasi hanya dapat dibandingkan apabila parameter, layer, BBOX, dan kondisi pengujian setara.

## 14.5 IIG Readiness Evaluation

Evaluasi kesiapan Infrastruktur Informasi Geospasial mencakup lima komponen:

1. Kebijakan.
2. Kelembagaan.
3. Teknologi.
4. Sumber Daya Manusia.
5. Standar.

Penilaian mengikuti indikator dan bobot dalam rubrik praktikum, disertai bukti implementasi setiap indikator.

Hasil akhir didokumentasikan dalam `evaluasi_kesiapan_iig.csv`.

# 15. Backup and Disaster Recovery

## 15.1 PostgreSQL Backup

Contoh backup format custom:

```bash
pg_dump -Fc -d geomedis_surabaya -f backup.dump
```

## 15.2 Database Restore

Buat database pengujian terpisah, aktifkan PostGIS, kemudian pulihkan:

```bash
pg_restore --no-owner --no-privileges -d geomedis_restore_test backup.dump
```

Setelah restore:
- Periksa seluruh tabel.
- Bandingkan jumlah fitur.
- Periksa indeks spasial.
- Verifikasi metadata.
- Jalankan QA ulang.

## 15.3 GeoServer Backup

Backup GeoServer dilakukan dengan menyalin Data Directory aktual, termasuk konfigurasi workspace, store, layer, styles, dan konfigurasi pendukung.

Data sensitif seperti password dan kredensial tidak boleh dipublikasikan.

# 16. Project Results

Hasil analisis awal GeoMedis Surabaya menunjukkan:

| Indikator | Hasil |
|---|---:|
| Kecamatan | 31 |
| Rumah sakit | 68 |
| Zona Aman | 17 kecamatan |
| Risiko Sedang | 7 kecamatan |
| Risiko Tinggi | 7 kecamatan |
| Titik bottleneck | 160 |
| Segmen jaringan jalan setelah QA | 8.624 |
| Segmen jalur rel | 120 |

Kecamatan dengan kategori Risiko Tinggi merupakan kecamatan yang tidak memiliki rumah sakit berdasarkan klasifikasi jumlah fasilitas.

Kecamatan Wonokromo memiliki jumlah rumah sakit terbanyak, yaitu delapan unit.

Hasil tersebut menggambarkan distribusi fasilitas berdasarkan jumlah unit, bukan kapasitas layanan atau rasio penduduk terhadap fasilitas kesehatan.

# 17. Limitations and Future Development

## 17.1 Limitations

Beberapa keterbatasan sistem:
1. Klasifikasi zona masih didasarkan pada jumlah rumah sakit.
2. Kapasitas tempat tidur dan kepadatan penduduk belum dimasukkan.
3. Faktor jam sibuk, hujan, dan penalti perlintasan merupakan parameter pemodelan yang belum dikalibrasi dengan survei lapangan.
4. Akurasi rute bergantung pada kualitas jaringan jalan dan ketersediaan OSRM.
5. Informasi cuaca bergantung pada layanan Open-Meteo.
6. Pembaruan data membutuhkan proses pengumpulan dan validasi ulang.

## 17.2 Future Development

Pengembangan berikutnya dapat diarahkan pada:
- Integrasi kapasitas tempat tidur dan kelas rumah sakit.
- Integrasi kepadatan penduduk per kecamatan.
- Pengembangan analisis closest facility dan service area.
- Penggunaan data lalu lintas aktual.
- Peningkatan mekanisme pembaruan dataset.
- Pengembangan katalog metadata yang lebih lengkap.
- Optimasi respons WMS/WFS.
- Peningkatan pengujian pengguna dan interoperabilitas.

# 18. Team Members

**Kelompok 7 — S-1 Teknik Geomatika ITS**

| No. | Nama | NRP |
|---:|---|---|
| 1 | Yurizka Salsabillah | 5016241034 |
| 2 | Aisha Clarissa Suwono | 5016241053 |
| 3 | Devya Laksmi Wardhani | 5016241075 |
| 4 | Avisa Azalia | 5016241098 |

**Dosen Pengampu:**
- Nafisatus Sania Irbah, S.T., M.T.
- Udiana Wahyu Deviantari, S.T., M.T.
- Mohammad Rohmaneo Darminto, S.T., M.Sc.

Departemen Teknik Geomatika  
Fakultas Teknik Sipil, Perencanaan, dan Kebumian  
Institut Teknologi Sepuluh Nopember  
Surabaya, Indonesia — 2026

# 19. License and Data Attribution

Kode program proyek menggunakan lisensi yang tercantum dalam berkas `LICENSE`.

Penggunaan kembali dataset wajib memperhatikan ketentuan masing-masing penyedia data:

- Kementerian Kesehatan RI.
- OpenStreetMap Contributors (ODbL).
- Badan Informasi Geospasial / Ina-Geoportal.
- Esri dan penyedia basemap lainnya sesuai ketentuan penggunaan.

Layanan eksternal OSRM dan Open-Meteo mengikuti ketentuan layanan masing-masing penyedia.

---

<div align="center">

### GEOMEDIS SURABAYA

**Geospatial Information for Better Healthcare Accessibility**

*Developed by Group 7 — Geomatics Engineering ITS*

Surabaya, Indonesia | 2026

</div>
