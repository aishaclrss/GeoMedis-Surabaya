 <div align="center">

<img src="01.%20DATA/Logo.png" alt="Logo GeoMedis Surabaya" width="125">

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

# 1. About GeoMedis Surabaya

GeoMedis Surabaya merupakan aplikasi *Web Geographic Information System* (WebGIS) yang dikembangkan sebagai mini geoportal untuk mengintegrasikan informasi geospasial mengenai persebaran rumah sakit, aksesibilitas pelayanan kesehatan, jaringan transportasi, dan potensi hambatan perjalanan di Kota Surabaya.

Proyek ini merupakan bagian dari Evaluasi Akhir Semester (EAS) mata kuliah Infrastruktur Informasi Geospasial (CM234971), Departemen Teknik Geomatika, Fakultas Teknik Sipil, Perencanaan, dan Kebumian, Institut Teknologi Sepuluh Nopember (ITS).

Pengembangan sistem dilakukan dengan mengintegrasikan lima dataset spasial ke dalam basis data PostgreSQL/PostGIS. Data tersebut selanjutnya dimanfaatkan melalui fungsi analisis spasial, pemodelan rute perjalanan, visualisasi peta interaktif, dashboard, katalog fasilitas kesehatan, serta layanan interoperabilitas Open Geospatial Consortium (OGC).

GeoMedis Surabaya memiliki tiga fokus utama:

1. **Healthcare Distribution Analysis** — menganalisis persebaran rumah sakit dan ketimpangan ketersediaan fasilitas kesehatan pada 31 kecamatan.
2. **Healthcare Accessibility Analysis** — mengidentifikasi rumah sakit terdekat, potensi hambatan perjalanan, dan estimasi waktu tempuh melalui jaringan jalan.
3. **Geospatial Interoperability** — menyediakan layanan WMS dan WFS agar informasi geospasial dapat digunakan oleh aplikasi GIS lain, termasuk QGIS Desktop.

Sistem ini dikembangkan untuk membantu penyajian informasi spasial yang lebih terstruktur dan mendukung pemahaman terhadap aksesibilitas pelayanan kesehatan di wilayah perkotaan.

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

# 3. System Workflow

Pengembangan GeoMedis Surabaya dilakukan melalui tahapan pengumpulan data, standardisasi koordinat, pengolahan dan validasi geometri, pembangunan basis data spasial, analisis, pengembangan aplikasi, hingga publikasi layanan geospasial.

## 3.1 Workflow Pengolahan Data

```mermaid
flowchart TD
    A["Pengumpulan Data Spasial<br/>Kemenkes, BIG, OSM"] --> B["Prapengolahan Data<br/>Pemeriksaan atribut dan geometri"]
    B --> C["Transformasi CRS<br/>EPSG:4326 ke EPSG:32749"]
    C --> D["Validasi Geometri<br/>Normalisasi dan pemeriksaan"]
    D --> E["PostgreSQL + PostGIS"]
    E --> F["Primary Key dan Indeks GiST"]
    F --> G["Fungsi Analisis Spasial"]
    G --> H["Pengembangan WebGIS"]
    H --> I["Publikasi WMS/WFS dan REST API"]
    I --> J["Pengujian, QA, dan Evaluasi"]
```

## 3.2 System Architecture

Arsitektur sistem GeoMedis Surabaya terdiri atas beberapa komponen utama:

- **Data Source:** dataset rumah sakit, kecamatan, jaringan jalan, titik bottleneck, dan jalur rel.
- **Spatial Database:** PostgreSQL/PostGIS untuk penyimpanan dan pemrosesan data geospasial.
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

**Catatan implementasi:** GeoServer digunakan pada lingkungan pengembangan dan publikasi layer lokal. Pada deployment cloud, aplikasi juga menyediakan handler WMS/WFS bawaan untuk melayani permintaan OGC. Kedua mekanisme tersebut perlu dibedakan ketika melakukan konfigurasi dan pengujian.

# 4. Main Features

GeoMedis Surabaya menyediakan lima halaman utama yang terintegrasi.

## 4.1 Rute Layanan Kesehatan

Halaman utama yang digunakan untuk menentukan lokasi asal, menemukan kandidat rumah sakit, dan menampilkan estimasi perjalanan.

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

Kriteria klasifikasi:

| Jumlah rumah sakit | Kategori |
|---|---|
| ≥ 2 | Aman |
| 1 | Risiko Sedang |
| 0 | Risiko Tinggi |

Dashboard dilengkapi informasi jumlah rumah sakit, luas wilayah, status zona, serta fasilitas ekspor data.

## 4.3 Katalog Rumah Sakit

Direktori rumah sakit rujukan yang memuat:
- Kode rumah sakit.
- Nama rumah sakit.
- Alamat.
- Nomor telepon.
- Kepemilikan.
- Kelas fasilitas.
- Tipe dan jenis rumah sakit.

Pengguna dapat melakukan pencarian dan penyaringan berdasarkan kelas rumah sakit.

## 4.4 Layanan WMS/WFS

Halaman interoperabilitas menyediakan informasi endpoint OGC yang dapat digunakan oleh aplikasi lain.

| Layanan | Fungsi |
|---|---|
| WMS | Menyajikan layer sebagai gambar peta |
| WFS | Menyediakan fitur geospasial beserta atributnya |
| GetCapabilities | Menampilkan informasi kemampuan layanan |
| GetMap | Menghasilkan gambar peta |
| DescribeFeatureType | Menampilkan struktur atribut layer |
| GetFeature | Mengambil objek geografis beserta atributnya |

## 4.5 Halaman Tentang

Memuat informasi mengenai proyek, sumber data, metadata, fungsi analisis PostGIS, serta dokumentasi sistem.

# 5. Application Interface

Tangkapan layar berikut dapat digunakan untuk mendokumentasikan implementasi aplikasi. Pastikan seluruh gambar tersedia dalam direktori repository sebelum menggunakan tautannya.

### 5.1 Main Map — Rute Layanan Kesehatan

![Peta utama GeoMedis](gambar_untuk_readme/1_peta-utama.png)

*Gambar 1. Halaman utama peta interaktif GeoMedis Surabaya.*

### 5.2 Dashboard Persebaran Layanan

![Dashboard GeoMedis](gambar_untuk_readme/3_dashboard.png)

*Gambar 2. Dashboard ketimpangan persebaran rumah sakit pada 31 kecamatan.*

### 5.3 Katalog Rumah Sakit

![Katalog rumah sakit](gambar_untuk_readme/4_katalog.png)

*Gambar 3. Direktori rumah sakit rujukan beserta fitur penyaringan.*

### 5.4 Layanan WMS dan WFS

![Halaman layanan OGC](gambar_untuk_readme/5_wms-wfs.png)

*Gambar 4. Halaman dokumentasi layanan interoperabilitas geospasial.*

### 5.5 Integrasi QGIS Desktop

![Integrasi QGIS](gambar_untuk_readme/6_qgis.png)

*Gambar 5. Contoh integrasi layanan GeoMedis pada QGIS Desktop. Gunakan screenshot pengujian aktual.*

### 5.6 Peta Kartografi A3

![Peta kartografi](gambar_untuk_readme/7_peta-a3.png)

*Gambar 6. Keluaran peta kartografi GeoMedis Surabaya dalam format PDF.*

# 6. Study Area

Wilayah penelitian adalah Kota Surabaya, Provinsi Jawa Timur, dengan unit analisis sebanyak 31 kecamatan.

Pemilihan wilayah didasarkan pada:
- Kebutuhan informasi persebaran fasilitas kesehatan.
- Perbedaan jumlah rumah sakit antar-kecamatan.
- Kompleksitas jaringan transportasi perkotaan.
- Keberadaan perlintasan kereta api sebidang.
- Ketersediaan sumber data geospasial.

# 7. Spatial Dataset

## 7.1 Dataset Inventory

| Kode | Dataset | Geometri | Jumlah | Sumber |
|---|---|---|---:|---|
| DS01 | Rumah sakit | Point | 68 | Kemenkes RI |
| DS02 | Titik bottleneck | Point | 160 | OpenStreetMap |
| DS03 | Wilayah kecamatan | MultiPolygon | 31 | BIG / Ina-Geoportal |
| DS04 | Jaringan jalan | MultiLineString | 8.624 setelah QA | BIG dan OSM |
| DS05 | Jalur rel KA | MultiLineString | 120 | BIG / RBI 1:25.000 |

**Catatan jumlah fitur jaringan jalan:** data awal memiliki 8.626 fitur. Dua geometri kosong dihapus dalam proses QA sehingga jumlah aktual database operasional menjadi 8.624 fitur.

## 7.2 Spatial Reference System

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

Metadata dan rincian sumber data dapat diperiksa pada `metadata.csv` dan `sumber_data.csv`.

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

Radius pencarian yang digunakan adalah 5 km.

## 9.3 Bottleneck Analysis

Analisis bottleneck mengidentifikasi titik perlintasan kereta api dalam radius 3 km dari lokasi pengguna.

Proses ini menggunakan `ST_DWithin` dan `ST_Distance`.

## 9.4 Network Routing

Perhitungan rute menggunakan OSRM melalui jaringan jalan.

Sistem memilih kandidat rumah sakit berdasarkan jarak awal, kemudian menggunakan matriks OSRM untuk memperkirakan waktu perjalanan.

Model waktu tempuh:

```text
Waktu tempuh =
(Durasi OSRM × Faktor Jam Sibuk × Faktor Hujan)
+ Penalti Perlintasan
```

Parameter model:

| Parameter | Nilai |
|---|---:|
| Faktor jam sibuk | 1,35 |
| Faktor hujan | 1,15 |
| Penalti perlintasan | 10 menit |
| Radius rumah sakit | 5 km |
| Radius bottleneck | 3 km |

Jam sibuk yang digunakan adalah 06.30–09.00 dan 16.00–19.30 WIB.

Penalti tersebut merupakan asumsi pemodelan, bukan pengukuran tundaan aktual di lapangan.

# 10. Technology Stack

| Lapisan | Teknologi | Kegunaan |
|---|---|---|
| Programming | Python 3.11 | Pemrosesan dan backend |
| Framework | Shiny for Python | Aplikasi web |
| Frontend Map | Leaflet.js | Visualisasi interaktif |
| Database | PostgreSQL 15 | Manajemen data |
| Spatial Extension | PostGIS | Analisis geospasial |
| Database GUI | pgAdmin 4 | Administrasi database |
| Geospatial Server | GeoServer 3.0.x | Publikasi OGC lokal |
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
│   ├── uji_kinerja_geoserver.py
│   └── hasil_kinerja.csv
│
├── gambar_untuk_readme/
│   └── Screenshot aplikasi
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

Struktur tersebut merupakan gambaran organisasi proyek. Nama file dan folder mengikuti versi aktual yang tersedia di repository.

# 12. Installation and Setup

## 12.1 System Requirements

Sebelum instalasi, siapkan:
- Python 3.11 atau sesuai konfigurasi proyek.
- PostgreSQL dan PostGIS.
- Git.
- Koneksi internet.
- QGIS Desktop untuk pengujian interoperabilitas.
- GeoServer lokal jika ingin menguji publikasi GeoServer secara mandiri.

## 12.2 Clone Repository

```bash
git clone https://github.com/aishaclrss/GeoMedis-Surabaya.git
cd GeoMedis-Surabaya
```

Masuk ke folder proyek jika source code berada di subdirektori:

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

Contoh konfigurasi lokal:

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
3. Jalankan `01_aktivasi_postgis.sql`.
4. Jalankan `02_tabel_dan_indeks.sql`.
5. Jalankan `04_views_functions.sql`.
6. Impor dataset dari folder `01. DATA`.
7. Periksa jumlah fitur, metadata, dan validitas geometri.
8. Jalankan `qa_akhir.sql`.

Contoh perintah:

```powershell
python "03. SCRIPT\01_Program.py" --import-postgis
```

Pastikan konfigurasi koneksi PostgreSQL sudah tersedia sebelum impor.

## 12.7 Run Application

```bash
python -m shiny run --reload app.py
```

Setelah server aktif, buka alamat lokal yang ditampilkan pada terminal, umumnya:

```text
http://127.0.0.1:8000
```

# 13. OGC Services and API Documentation

## 13.1 Public OGC Endpoints

**Application URL**

```text
https://azelsva-geomedicsurabaya.share.connect.posit.cloud/
```

**WMS Endpoint**

```text
https://azelsva-geomedicsurabaya.share.connect.posit.cloud/geoserver/Geomedis/wms
```

**WFS Endpoint**

```text
https://azelsva-geomedicsurabaya.share.connect.posit.cloud/geoserver/Geomedis/wfs
```

## 13.2 WMS Request

Contoh GetCapabilities:

```text
?service=WMS&request=GetCapabilities
```

Contoh GetMap menggunakan parameter layanan WMS:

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

## 13.3 WFS Request

Contoh GetCapabilities:

```text
?service=WFS&request=GetCapabilities
```

Contoh GetFeature:

```text
service=WFS
version=2.0.0
request=GetFeature
typeNames=Geomedis:rumah_sakit
outputFormat=application/json
```

## 13.4 REST API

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

Parameter permintaan harus mengikuti definisi endpoint pada source code dan dokumentasi layanan.

# 14. Testing and Quality Assurance

Pengujian dilakukan untuk memastikan bahwa aplikasi, basis data, dan layanan geospasial berfungsi sesuai rancangan.

## 14.1 Functional Testing

Pengujian mencakup:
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

Pengujian perlu dilakukan pada database utama dan database hasil restore.

## 14.3 Usability Testing — SUS

Evaluasi usability menggunakan System Usability Scale (SUS).

Prosedur pengujian:
1. Melibatkan minimal tiga penguji di luar kelompok.
2. Memberikan lima skenario tugas.
3. Mencatat keberhasilan setiap tugas.
4. Mencatat waktu penyelesaian.
5. Mengumpulkan jawaban sepuluh pernyataan SUS.
6. Menghitung skor masing-masing penguji dan rata-ratanya.

Rumus SUS:

- Butir ganjil: skor jawaban dikurangi 1.
- Butir genap: 5 dikurangi skor jawaban.
- Total kontribusi dikalikan 2,5.

Skor berada pada skala 0–100 dan bukan persentase keberhasilan tugas.

## 14.4 OGC Performance Testing

Pengujian dilakukan terhadap:

- WMS GetMap.
- WFS GetFeature.

Setiap layer diuji sepuluh kali untuk memperoleh:
- Jumlah request.
- Jumlah kegagalan.
- Median waktu respons.
- P95.
- Waktu maksimum.
- Status terhadap ambang 5 detik.

Hasil pengujian dicatat dalam `hasil_kinerja.csv`.

Pengujian sebelum dan sesudah optimasi hanya dapat dibandingkan jika parameter, layer, BBOX, dan kondisi pengujian setara.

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

Keberlanjutan sistem didukung oleh mekanisme pencadangan dan pemulihan data.

## 15.1 PostgreSQL Backup

Contoh backup dalam format custom:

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

Kecamatan dengan kategori Risiko Tinggi merupakan kecamatan yang tidak memiliki rumah sakit dalam klasifikasi berdasarkan jumlah fasilitas.

Kecamatan Wonokromo memiliki jumlah rumah sakit terbanyak, yaitu delapan unit.

Hasil tersebut menggambarkan distribusi fasilitas berdasarkan jumlah unit, bukan kapasitas layanan atau rasio penduduk terhadap fasilitas kesehatan.

# 17. Limitations and Future Development

## 17.1 Limitations

Beberapa keterbatasan sistem:

1. Klasifikasi zona masih didasarkan pada jumlah rumah sakit.
2. Kapasitas tempat tidur dan kepadatan penduduk belum dimasukkan ke dalam klasifikasi.
3. Faktor jam sibuk, hujan, dan penalti perlintasan merupakan parameter pemodelan yang belum dikalibrasi dengan survei lapangan.
4. Akurasi rute bergantung pada kualitas jaringan jalan dan ketersediaan layanan OSRM.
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

- Kementerian Kesehatan Republik Indonesia.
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
