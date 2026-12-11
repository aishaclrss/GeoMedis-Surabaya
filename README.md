# GeoMedis Surabaya

### WebGIS untuk Analisis Aksesibilitas Rumah Sakit dan Persebaran Layanan Kesehatan di Kota Surabaya

\<p align="center">   \<img src="SHINY%20FOR%20PHYTON/01.%20DATA/Logo.png" width="110" alt="GeoMedis Surabaya Logo"> \</p>

\<p align="center">   \<strong>Melihat persebaran. Mengukur keterjangkauan. Memahami akses layanan kesehatan melalui informasi geospasial.\</strong> \</p>

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python\&logoColor=white)" alt="Python">
&#x20; \<img src="[https://img.shields.io/badge/Shiny_for_Python-WebGIS-16A6A1](https://img.shields.io/badge/Shiny_for_Python-WebGIS-16A6A1)" alt="Shiny for Python">
&#x20; \<img src="[https://img.shields.io/badge/PostgreSQL-PostGIS-336791?logo=postgresql&logoColor=white](https://img.shields.io/badge/PostgreSQL-PostGIS-336791?logo=postgresql\&logoColor=white)" alt="PostGIS">
&#x20; \<img src="[https://img.shields.io/badge/Leaflet-Interactive_Map-199900?logo=leaflet&logoColor=white](https://img.shields.io/badge/Leaflet-Interactive_Map-199900?logo=leaflet\&logoColor=white)" alt="Leaflet">
&#x20; \<img src="[https://img.shields.io/badge/Deployment-Vercel-black?logo=vercel](https://img.shields.io/badge/Deployment-Vercel-black?logo=vercel)" alt="Vercel">
&#x20; \<img src="[https://img.shields.io/badge/License-MIT-green.svg](https://img.shields.io/badge/License-MIT-green.svg)" alt="MIT License">
\</p>

---

## Tentang GeoMedis Surabaya

Akses terhadap fasilitas pelayanan kesehatan tidak hanya ditentukan oleh keberadaan rumah sakit, tetapi juga oleh lokasi, kondisi jaringan jalan, jarak perjalanan, serta hambatan yang dapat memengaruhi waktu tempuh menuju fasilitas tersebut.

GeoMedis Surabaya dikembangkan sebagai aplikasi **WebGIS (Web Geographic Information System)** untuk menyajikan informasi spasial mengenai persebaran rumah sakit dan aksesibilitas layanan kesehatan di Kota Surabaya. Aplikasi ini menggabungkan data fasilitas kesehatan, batas administrasi kecamatan, jaringan jalan, jalur kereta api, dan titik perlintasan sebidang ke dalam satu platform pemetaan interaktif.

Melalui integrasi Shiny for Python, Leaflet.js, PostgreSQL/PostGIS, serta layanan perutean berbasis jaringan jalan, GeoMedis Surabaya memungkinkan pengguna mengeksplorasi lokasi rumah sakit, memperoleh estimasi rute perjalanan, mengidentifikasi hambatan di sekitar koridor perjalanan, dan melihat gambaran persebaran fasilitas kesehatan antarwilayah kecamatan.

Proyek ini juga menerapkan analisis spasial untuk mengolah hubungan antarobjek geografis sehingga informasi yang ditampilkan tidak hanya berupa lokasi pada peta, tetapi juga dapat digunakan untuk memahami kondisi aksesibilitas secara keruangan.

**Wilayah kajian:** Kota Surabaya, Jawa Timur, Indonesia.

**Akses aplikasi:** [Buka GeoMedis Surabaya](GANTI_DENGAN_LINK_WEBSITE_VERCEL)

---

## Latar Belakang dan Tujuan

Persebaran rumah sakit yang tidak merata dapat menimbulkan perbedaan tingkat keterjangkauan layanan kesehatan antarwilayah. Kecamatan yang memiliki jumlah fasilitas kesehatan lebih sedikit berpotensi menghadapi kondisi akses yang berbeda dibandingkan wilayah dengan konsentrasi rumah sakit lebih tinggi.

Di sisi lain, jarak geografis tidak selalu menggambarkan waktu perjalanan yang sebenarnya. Kondisi jaringan jalan dan keberadaan perlintasan kereta api sebidang dapat menjadi faktor tambahan yang perlu diperhatikan dalam analisis aksesibilitas.

Berdasarkan kondisi tersebut, GeoMedis Surabaya dikembangkan dengan tujuan:

1. Memetakan persebaran rumah sakit rujukan di Kota Surabaya.
2. Mengidentifikasi perbedaan jumlah fasilitas kesehatan antarwilayah kecamatan.
3. Menyajikan estimasi aksesibilitas rumah sakit berdasarkan lokasi pengguna dan jaringan jalan.
4. Mengidentifikasi titik perlintasan kereta api sebidang yang berpotensi menjadi hambatan perjalanan.
5. Mengintegrasikan data spasial dan atribut ke dalam sistem informasi geospasial berbasis web.
6. Menyediakan informasi dan dataset yang dapat ditelusuri serta diunduh untuk mendukung analisis geospasial.

---

## Fitur dan Modul Aplikasi

GeoMedis Surabaya terdiri atas lima modul utama yang saling terhubung.

### 01. Rute Layanan Kesehatan

Modul ini digunakan untuk mengeksplorasi lokasi rumah sakit dan memperoleh rekomendasi tujuan berdasarkan lokasi kejadian atau posisi pengguna.

Fitur yang tersedia:

- Penentuan lokasi melalui klik langsung pada peta.
- Penggunaan lokasi pengguna melalui fitur geolokasi browser.
- Identifikasi rumah sakit terdekat berdasarkan estimasi perjalanan.
- Visualisasi rute perjalanan menggunakan OSRM.
- Informasi jarak dan estimasi waktu tempuh.
- Identifikasi titik perlintasan kereta api sebidang di sekitar koridor perjalanan.
- Penyesuaian estimasi perjalanan berdasarkan faktor jam sibuk dan informasi curah hujan.
- Pemilihan rumah sakit tujuan.
- Pengaturan visibilitas layer peta.
- Pemilihan basemap Esri Street Map, Esri World Imagery, OpenStreetMap, dan OpenTopoMap.
- Ekspor peta kartografi ukuran A3 dalam format PDF.

### 02. Persebaran dan Ketimpangan Layanan Kesehatan

Modul dashboard menyajikan gambaran persebaran rumah sakit berdasarkan wilayah administrasi kecamatan.

Informasi yang ditampilkan meliputi:

- Jumlah rumah sakit dalam wilayah kajian.
- Luas wilayah kecamatan.
- Jumlah fasilitas kesehatan pada setiap kecamatan.
- Klasifikasi zonasi berdasarkan jumlah rumah sakit.
- Statistik persentase kategori zonasi.
- Tabel hasil analisis per kecamatan.
- Ekspor hasil analisis dalam format CSV, GeoJSON, dan PDF sesuai fitur yang tersedia.

Klasifikasi zonasi yang digunakan dalam proyek ini adalah:

| Kategori      | Kriteria jumlah rumah sakit |
| ------------- | --------------------------- |
| Aman          | Minimal 2 rumah sakit       |
| Risiko Sedang | 1 rumah sakit               |
| Risiko Tinggi | Tidak terdapat rumah sakit  |

Klasifikasi tersebut merupakan pendekatan analisis yang digunakan dalam proyek, bukan standar resmi penilaian risiko maupun standar pelayanan kesehatan.

### 03. Katalog Rumah Sakit

Modul katalog menyajikan informasi rumah sakit yang menjadi objek kajian.

Informasi yang tersedia mencakup:

- Kode rumah sakit.
- Nama rumah sakit.
- Tipe rumah sakit.
- Alamat.
- Nomor telepon.
- Koordinat lokasi.

Dataset katalog memuat 68 rumah sakit yang bersumber dari data Kementerian Kesehatan Republik Indonesia.

Data dapat ditelusuri melalui aplikasi dan diunduh dalam format CSV.

### 04. Layanan Geospasial WMS dan WFS

GeoMedis Surabaya menyediakan dukungan layanan geospasial berbasis standar Open Geospatial Consortium (OGC).

Layanan ini berkaitan dengan publikasi dan pertukaran informasi geospasial melalui:

- **Web Map Service (WMS):** penyajian informasi spasial dalam bentuk peta.
- **Web Feature Service (WFS):** penyediaan informasi objek geografis beserta atributnya.
- Integrasi layer geospasial dengan QGIS.
- Pengujian endpoint layanan dan preview sampel GeoJSON.

Konfigurasi publikasi GeoServer dan koneksi layanan ke QGIS dijelaskan lebih lanjut dalam dokumen `PANDUAN_LAYANAN.md`.

### 05. Tentang Proyek dan Katalog Metadata

Modul ini memberikan informasi mengenai proyek dan dataset yang digunakan dalam aplikasi.

Informasi metadata mencakup:

- Nama dan identitas dataset.
- Jenis geometri.
- Sistem referensi koordinat.
- Sumber data.
- Cakupan wilayah.
- Fungsi penggunaan dataset dalam analisis.
- Fitur unduh dataset dalam format GeoJSON.

---

## Data Spasial dan Sumber Data

Analisis dalam GeoMedis Surabaya menggunakan beberapa dataset yang mewakili objek geografis berbeda.

| Dataset                         | Tipe Geometri   | Jumlah / Cakupan       | Sumber                   |
| ------------------------------- | --------------- | ---------------------- | ------------------------ |
| Rumah sakit                     | Point           | 68 lokasi              | Kementerian Kesehatan RI |
| Titik bottleneck perlintasan KA | Point           | 160 titik              | OpenStreetMap            |
| Wilayah kecamatan               | MultiPolygon    | 31 kecamatan           | BIG – INA-Geoportal      |
| Jaringan jalan                  | MultiLineString | Jaringan jalan utama   | BIG dan OpenStreetMap    |
| Jalur kereta api                | MultiLineString | Koridor perkeretaapian | BIG – INA-Geoportal      |

### Sistem Referensi Koordinat

Pengolahan data spasial menggunakan dua sistem referensi koordinat sesuai kebutuhan analisis dan visualisasi.

| Penggunaan                       | Sistem Referensi Koordinat |
| -------------------------------- | -------------------------- |
| Penyimpanan dan analisis spasial | EPSG:32749                 |
| Visualisasi peta web             | EPSG:4326                  |

EPSG:32749 digunakan dalam perhitungan berbasis satuan meter, seperti luas wilayah dan jarak. Sementara itu, EPSG:4326 digunakan untuk penyajian koordinat geografis pada peta web.

Transformasi koordinat dilakukan menggunakan fungsi spasial PostGIS agar data dapat digunakan secara konsisten dalam proses analisis maupun visualisasi.

### Sumber Data

Beberapa sumber data yang digunakan meliputi:

- **Kementerian Kesehatan Republik Indonesia:** data lokasi dan atribut rumah sakit.
- **Badan Informasi Geospasial (BIG):** data batas administrasi kecamatan dan jaringan jalur kereta api dari RBI.
- **OpenStreetMap (OSM):** informasi titik perlintasan kereta api dan atribut jaringan jalan.
- **OSRM:** layanan perhitungan rute dan estimasi perjalanan berdasarkan jaringan jalan.
- **Open-Meteo:** informasi kondisi curah hujan yang digunakan sebagai salah satu faktor penyesuaian estimasi perjalanan.

Setiap dataset memiliki sumber dan karakteristik yang berbeda. Informasi lebih rinci mengenai dataset dapat dilihat melalui katalog metadata pada aplikasi.

---

## Metode dan Analisis Spasial

Pengolahan informasi geospasial pada GeoMedis Surabaya dilakukan dengan menggabungkan analisis berbasis geometri, hubungan spasial, dan perhitungan jarak.

PostgreSQL dengan ekstensi PostGIS digunakan untuk menyimpan, mengelola, serta menjalankan query spasial terhadap dataset yang telah disiapkan.

### 1. Analisis Ketimpangan Persebaran Rumah Sakit

Analisis dilakukan dengan menghubungkan geometri rumah sakit dan batas administrasi kecamatan menggunakan fungsi `ST_Intersects`.

Jumlah rumah sakit dalam setiap kecamatan kemudian digunakan sebagai dasar klasifikasi zonasi.

Luas wilayah dihitung menggunakan `ST_Area` dan dikonversi ke satuan hektare.

Fungsi SQL:

`fn_disparity_kecamatan()`

Fungsi spasial utama:

- `ST_Intersects`
- `ST_Area`

### 2. Analisis Rumah Sakit dalam Radius Tertentu

Analisis ini digunakan untuk mengidentifikasi rumah sakit yang berada dalam jangkauan tertentu dari koordinat lokasi pengguna.

Perhitungan dilakukan menggunakan `ST_DWithin` untuk pencarian objek dalam radius dan `ST_Distance` untuk menghitung jarak antarobjek.

Fungsi SQL:

`fn_rs_dalam_radius(p_lon, p_lat, p_radius_m)`

Fungsi spasial utama:

- `ST_DWithin`
- `ST_Distance`
- `ST_Transform`

### 3. Analisis Titik Bottleneck di Sekitar Lokasi

Analisis ini digunakan untuk mengidentifikasi titik perlintasan kereta api sebidang yang berada dalam radius tertentu dari lokasi pengguna.

Informasi jarak dan atribut titik perlintasan digunakan sebagai bagian dari evaluasi faktor hambatan perjalanan.

Fungsi SQL:

`fn_bottleneck_sekitar_titik(p_lon, p_lat, p_radius_m)`

Fungsi spasial utama:

- `ST_DWithin`
- `ST_Distance`
- `ST_Transform`

### Pendekatan Estimasi Rute

Selain query PostGIS, aplikasi menggunakan OSRM untuk memperoleh informasi jarak dan durasi perjalanan pada jaringan jalan.

Estimasi perjalanan juga mempertimbangkan beberapa faktor penyesuaian, yaitu:

- Perkiraan kondisi jam sibuk berdasarkan rentang waktu tertentu.
- Informasi curah hujan dari Open-Meteo.
- Data tundaan pada titik perlintasan kereta api sebidang.

Hasilnya digunakan untuk membantu membandingkan aksesibilitas rumah sakit berdasarkan pendekatan estimasi perjalanan.

Perlu diperhatikan bahwa hasil tersebut merupakan estimasi berbasis model dan layanan eksternal, bukan data lalu lintas real-time maupun sistem navigasi resmi ambulans.

---

## Teknologi yang Digunakan

| Teknologi        | Peran dalam Proyek                           |
| ---------------- | -------------------------------------------- |
| Python           | Bahasa pemrograman utama                     |
| Shiny for Python | Pengembangan aplikasi web interaktif         |
| Leaflet.js       | Visualisasi dan interaksi peta               |
| PostgreSQL       | Pengelolaan basis data                       |
| PostGIS          | Penyimpanan dan analisis data spasial        |
| GeoServer        | Publikasi layanan geospasial WMS/WFS         |
| OSRM             | Perhitungan rute jaringan jalan              |
| Open-Meteo       | Penyedia informasi cuaca                     |
| QGIS             | Pengujian dan visualisasi layanan geospasial |
| Vercel           | Deployment aplikasi web                      |

---

## Struktur Repository

```text
GeoMedis-Surabaya/
│
├── README.md
│
└── SHINY FOR PHYTON/
    │
    ├── 01. DATA/
    │   ├── rumah_sakit.geojson
    │   ├── wilayah_kecamatan.geojson
    │   ├── jaringan_jalan_bernama.geojson
    │   ├── jaringan_jalan_utama.geojson
    │   ├── rel_ka.geojson
    │   ├── bottleneck_rel_ka.json
    │   ├── road_graph.json
    │   ├── metadata.csv
    │   ├── sumber_data.csv
    │   └── file logo
    │
    ├── 02. SQL/
    │   ├── 01_aktivasi_postgis.sql
    │   ├── 02_tabel_dan_indeks.sql
    │   ├── 03_contoh_query.sql
    │   ├── 04_views_functions.sql
    │   └── backup.dump
    │
    ├── 03. SCRIPT/
    │   ├── 01_Program.py
    │   └── 02_UI.py
    │
    ├── app.py
    ├── main.py
    ├── requirements.txt
    ├── pyproject.toml
    ├── vercel.json
    ├── PANDUAN_LAYANAN.md
    ├── README.md
    └── LICENSE
```

---

## Instalasi dan Menjalankan Aplikasi

GeoMedis Surabaya dapat dijalankan secara lokal dengan menyiapkan lingkungan Python dan basis data PostgreSQL/PostGIS.

### 1. Persyaratan Sistem

Pastikan perangkat telah memiliki:

- Python 3.11 atau versi lebih baru.
- PostgreSQL.
- Ekstensi PostGIS.
- Git.
- Koneksi internet untuk mengakses layanan eksternal.

GeoServer dan QGIS diperlukan apabila ingin melakukan pengujian publikasi WMS/WFS melalui QGIS.

### 2. Clone Repository

Buka terminal dan jalankan:

```bash
git clone https://github.com/aishaclrss/GeoMedis-Surabaya.git
```

Masuk ke direktori aplikasi:

```bash
cd GeoMedis-Surabaya
cd "SHINY FOR PHYTON"
```

### 3. Membuat Virtual Environment

```bash
python -m venv .venv
```

Aktifkan lingkungan Python pada Windows:

```powershell
.\.venv\Scripts\Activate.ps1
```

### 4. Instalasi Dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 5. Konfigurasi PostgreSQL/PostGIS

Siapkan database PostgreSQL dengan nama:

`geomedis_surabaya`

Atur variabel koneksi pada PowerShell:

```powershell
$env:PGHOST = "localhost"
$env:PGPORT = "5432"
$env:PGUSER = "postgres"
$env:PGPASSWORD = "PASSWORD_DATABASE_KAMU"
$env:PGDATABASE = "geomedis_surabaya"
```

Ganti nilai password sesuai konfigurasi PostgreSQL masing-masing.

Selanjutnya, jalankan proses pembuatan struktur database dan impor data:

```powershell
python "03. SCRIPT\01_Program.py" --import-postgis
```

Pastikan PostgreSQL dan ekstensi PostGIS telah terpasang serta dapat diakses oleh pengguna database yang digunakan.

### 6. Menjalankan Aplikasi

Jalankan perintah:

```powershell
python "03. SCRIPT\01_Program.py"
```

Setelah aplikasi berjalan, buka browser melalui alamat:

```text
http://127.0.0.1:8000
```

Aplikasi juga menyediakan beberapa halaman utama:

| Halaman                | Alamat       |
| ---------------------- | ------------ |
| Rute Layanan Kesehatan | `/peta`      |
| Persebaran Layanan     | `/dashboard` |
| Katalog Rumah Sakit    | `/katalog`   |
| Layanan WMS/WFS        | `/wms-wfs`   |
| Tentang dan Metadata   | `/tentang`   |

**Catatan:** Apabila koneksi PostgreSQL tidak tersedia, aplikasi memiliki mekanisme penggunaan data lokal dari folder `01. DATA`. Untuk menjalankan analisis berbasis PostGIS secara langsung, koneksi database tetap perlu dikonfigurasi dengan benar.

---

## Deployment dan Akses Aplikasi

Aplikasi GeoMedis Surabaya telah di-deploy menggunakan Vercel dan terhubung dengan repository GitHub.

**Website:** [GeoMedis Surabaya](GANTI_DENGAN_LINK_WEBSITE_VERCEL)

**Source Code:** [GitHub Repository](https://github.com/aishaclrss/GeoMedis-Surabaya)

Perubahan pada repository dapat digunakan sebagai dasar pembaruan aplikasi melalui integrasi deployment Vercel.

Untuk penggunaan fitur yang memerlukan database PostGIS secara langsung, konfigurasi koneksi database harus tersedia dan dapat diakses dari lingkungan hosting.

---

## Batasan Penggunaan

GeoMedis Surabaya merupakan proyek akademik yang dikembangkan untuk pembelajaran dan penerapan Infrastruktur Informasi Geospasial.

Beberapa hal yang perlu diperhatikan:

1. Wilayah kajian aplikasi dibatasi pada Kota Surabaya.
2. Hasil klasifikasi zonasi didasarkan pada jumlah rumah sakit per kecamatan sesuai aturan yang diterapkan dalam proyek.
3. Estimasi waktu perjalanan merupakan hasil pendekatan perhitungan dan dapat berbeda dari kondisi perjalanan sebenarnya.
4. Informasi cuaca dan rute bergantung pada ketersediaan layanan eksternal.
5. Akurasi hasil analisis dipengaruhi oleh kelengkapan, kualitas, dan kemutakhiran dataset yang digunakan.
6. Aplikasi ini bukan sistem informasi kegawatdaruratan medis atau pengganti layanan navigasi dan keputusan operasional resmi.

---

## Lisensi

Proyek ini menggunakan lisensi **MIT License**. Ketentuan penggunaan, modifikasi, dan distribusi lebih lanjut mengikuti ketentuan yang tercantum dalam file `LICENSE`.

---

## Penutup

GeoMedis Surabaya merupakan bentuk penerapan teknologi informasi geospasial dalam mengolah dan menyajikan informasi aksesibilitas fasilitas kesehatan secara lebih terintegrasi.

Melalui pemetaan interaktif, pengelolaan basis data spasial, dan penerapan fungsi analisis PostGIS, proyek ini diharapkan dapat memberikan gambaran mengenai hubungan antara persebaran fasilitas kesehatan, karakteristik wilayah, dan kondisi jaringan transportasi di Kota Surabaya.

**GeoMedis Surabaya — Connecting Spatial Data with Healthcare Accessibility.**

---

\<p align="center">
&#x20; \<strong>Proyek Tugas Besar Infrastruktur Informasi Geospasial\</strong>\<br>
&#x20; Departemen Teknik Geomatika\<br>
&#x20; Institut Teknologi Sepuluh Nopember
\</p>
