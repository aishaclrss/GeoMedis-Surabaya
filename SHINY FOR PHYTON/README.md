# GeoMedis Surabaya
### Mini Geoportal Rute Layanan Kesehatan dan Analisis Aksesibilitas Rumah Sakit

<p align="center">
  **Kelompok 7 | Infrastruktur Informasi Geospasial | ITS 2026**
</p>

GeoMedis Surabaya merupakan aplikasi WebGIS yang dikembangkan untuk mengintegrasikan, mengelola, menganalisis, dan menyajikan informasi geospasial terkait aksesibilitas pelayanan kesehatan di Kota Surabaya. Sistem ini menggabungkan data rumah sakit, batas administrasi kecamatan, jaringan jalan, titik bottleneck perlintasan kereta api, serta jalur rel kereta api ke dalam lingkungan informasi geospasial yang dapat diakses melalui aplikasi web dan layanan standar OGC.

Pengembangan GeoMedis Surabaya memanfaatkan PostgreSQL/PostGIS sebagai basis data spasial, Python dan Shiny for Python sebagai lingkungan pengembangan aplikasi, Leaflet.js untuk visualisasi peta interaktif, serta OSRM untuk mendukung perhitungan rute perjalanan.

Aplikasi ini dirancang untuk membantu pengguna memahami persebaran fasilitas kesehatan, mengidentifikasi potensi hambatan perjalanan, dan memperoleh informasi alternatif akses menuju rumah sakit di Kota Surabaya.

---

## 1. Informasi Proyek

| Informasi | Keterangan |
|---|---|
| Nama proyek | GeoMedis Surabaya |
| Jenis proyek | Mini Geoportal / WebGIS |
| Mata kuliah | Infrastruktur Informasi Geospasial |
| Kode mata kuliah | CM234971 |
| Program studi | S-1 Teknik Geomatika |
| Institusi | Institut Teknologi Sepuluh Nopember |
| Tahun | 2026 |
| Kelompok | Kelompok 7 |
| Wilayah studi | Kota Surabaya, Jawa Timur |
| Basis data | PostgreSQL dan PostGIS |
| Sistem koordinat penyimpanan | EPSG:32749 |
| Sistem koordinat tampilan | EPSG:4326 |

### Tim Pengembang

| No. | Nama | NRP |
|---|---|---|
| 1 | Yurizka Salsabillah | 5016241034 |
| 2 | Aisha Clarissa Suwono | 5016241053 |
| 3 | Devya Laksmi Wardhani | 5016241075 |
| 4 | Avisa Azalia | 5016241098 |

---

## 2. Latar Belakang

Ketersediaan fasilitas kesehatan yang memadai merupakan salah satu aspek penting dalam mendukung pelayanan kesehatan masyarakat. Namun, persebaran rumah sakit yang tidak merata antarwilayah dapat menyebabkan perbedaan tingkat kemudahan masyarakat dalam memperoleh layanan kesehatan.

Selain persebaran fasilitas, aksesibilitas rumah sakit juga dipengaruhi oleh jaringan jalan, jarak perjalanan, kondisi lalu lintas, cuaca, dan potensi hambatan transportasi. Salah satu hambatan yang diperhatikan dalam proyek ini adalah perlintasan kereta api sebidang yang berpotensi menambah waktu perjalanan kendaraan.

GeoMedis Surabaya dikembangkan sebagai sarana penyajian informasi geospasial yang mengintegrasikan aspek persebaran fasilitas kesehatan dan aksesibilitas perjalanan melalui analisis spasial serta visualisasi WebGIS.

---

## 3. Tujuan Pengembangan

Pengembangan GeoMedis Surabaya memiliki tujuan sebagai berikut:

1. Mengintegrasikan berbagai dataset geospasial Kota Surabaya ke dalam basis data PostgreSQL/PostGIS.
2. Mengidentifikasi ketimpangan persebaran rumah sakit antar-kecamatan.
3. Menyediakan analisis pencarian rumah sakit berdasarkan radius tertentu.
4. Mengidentifikasi titik bottleneck perlintasan kereta api di sekitar lokasi pengguna.
5. Menyediakan estimasi rute perjalanan menuju rumah sakit menggunakan jaringan jalan.
6. Menyajikan informasi geospasial melalui peta interaktif, dashboard, dan katalog rumah sakit.
7. Mengimplementasikan interoperabilitas melalui layanan Web Map Service (WMS) dan Web Feature Service (WFS).

---

## 4. Cakupan Wilayah dan Dataset

Wilayah kajian proyek adalah Kota Surabaya, Provinsi Jawa Timur, yang terdiri atas 31 kecamatan.

### 4.1 Dataset Spasial

GeoMedis Surabaya menggunakan lima kelompok dataset utama.

| Kode | Dataset | Geometri | Jumlah fitur | Sumber |
|---|---|---|---:|---|
| DS01 | Rumah sakit | Point | 68 | Kementerian Kesehatan RI |
| DS02 | Titik bottleneck | Point | 160 | OpenStreetMap |
| DS03 | Batas kecamatan | MultiPolygon | 31 | BIG / Ina-Geoportal |
| DS04 | Jaringan jalan | MultiLineString | 8.624 fitur setelah QA | BIG dan OSM |
| DS05 | Jalur rel kereta api | MultiLineString | 120 | BIG / RBI 1:25.000 |

**Catatan pengolahan DS04:** Dataset sumber jaringan jalan tercatat sebanyak 8.626 fitur. Dalam proses pemeriksaan kualitas geometri ditemukan dua geometri kosong yang kemudian dihapus dari basis data operasional, sehingga jumlah fitur setelah pembersihan menjadi 8.624.

Jumlah pada tabel merupakan jumlah yang digunakan pada basis data setelah proses QA, bukan jumlah data mentah sebelum pembersihan.

### 4.2 Sumber Data

Sumber data yang digunakan meliputi:

- **Kementerian Kesehatan Republik Indonesia:** data rumah sakit beserta atribut identitas dan karakteristik fasilitas.
- **OpenStreetMap:** informasi titik perlintasan kereta api dan atribut pendukung jaringan jalan.
- **Badan Informasi Geospasial (BIG):** data batas administrasi dan jaringan transportasi melalui Ina-Geoportal.
- **RBI Skala 1:25.000:** sumber jaringan jalan dan jalur rel kereta api.

Penggunaan kembali data mengikuti ketentuan lisensi dan atribusi masing-masing penyedia data.

### 4.3 Sistem Referensi Koordinat

| Parameter | Sistem koordinat |
|---|---|
| CRS sumber sebagian besar GeoJSON | EPSG:4326 |
| CRS penyimpanan PostGIS | EPSG:32749 |
| CRS tampilan peta web | EPSG:4326 |
| Satuan pengukuran spasial | Meter |

EPSG:32749 digunakan untuk operasi pengukuran jarak, panjang, luas, dan pencarian radius. Transformasi ke EPSG:4326 dilakukan ketika data disajikan pada peta web atau layanan yang membutuhkan koordinat geografis.

---

## 5. Arsitektur Sistem

GeoMedis Surabaya menerapkan arsitektur WebGIS yang mengintegrasikan sumber data spasial, proses pengolahan, basis data, backend, frontend, dan layanan interoperabilitas.

Komponen utama sistem meliputi:

### 5.1 Data Layer

Berisi dataset spasial dalam format GeoJSON dan JSON yang berasal dari Kementerian Kesehatan RI, BIG, dan OpenStreetMap.

### 5.2 Database Layer

Menggunakan PostgreSQL dengan ekstensi PostGIS untuk menyimpan, mengelola, dan melakukan operasi terhadap data spasial.

### 5.3 Backend Layer

Menggunakan Python dan Shiny for Python untuk menjalankan logika aplikasi, koneksi basis data, fungsi analisis spasial, routing, dan pengelolaan permintaan pengguna.

### 5.4 Presentation Layer

Menggunakan Shiny for Python dan Leaflet.js untuk menyajikan antarmuka, peta interaktif, dashboard, katalog, dan informasi hasil analisis.

### 5.5 External Services

Sistem memanfaatkan layanan eksternal:

- OSRM untuk perhitungan rute dan estimasi waktu perjalanan.
- Open-Meteo untuk memperoleh informasi kondisi cuaca.
- Penyedia basemap seperti OpenStreetMap, OpenTopoMap, dan Esri.

### 5.6 Geospatial Interoperability Layer

Menyediakan layanan WMS dan WFS melalui endpoint GeoMedis agar data dapat dimanfaatkan oleh aplikasi lain, termasuk QGIS Desktop.

---

## 6. Fitur Utama Aplikasi

### 6.1 Rute Layanan Kesehatan

Fitur ini memungkinkan pengguna menentukan lokasi asal dan memperoleh alternatif rumah sakit berdasarkan jaringan jalan.

Fungsi utama:

- Penentuan lokasi asal melalui peta.
- Penggunaan lokasi pengguna apabila diizinkan.
- Pencarian kandidat rumah sakit.
- Perhitungan matriks waktu perjalanan menggunakan OSRM.
- Penyesuaian estimasi waktu berdasarkan faktor perjalanan.
- Penyajian rute dan urutan prioritas rumah sakit.
- Ekspor peta kartografi dalam format PDF.

Model estimasi waktu perjalanan menggunakan pendekatan:

**Waktu tempuh = (Durasi OSRM × Faktor Jam Sibuk × Faktor Hujan) + Penalti Perlintasan**

Parameter model yang digunakan:

| Parameter | Nilai |
|---|---|
| Faktor jam sibuk | 1,35 |
| Faktor hujan | 1,15 |
| Penalti perlintasan | 10 menit |
| Radius pencarian rumah sakit | 5 km |
| Radius pencarian bottleneck | 3 km |

Penalti perlintasan merupakan pendekatan estimasi, bukan hasil pengukuran antrean kendaraan secara langsung.

### 6.2 Dashboard Persebaran Layanan

Dashboard menyajikan distribusi rumah sakit pada 31 kecamatan.

Klasifikasi yang digunakan:

| Kategori | Kriteria |
|---|---|
| Aman | Minimal 2 rumah sakit |
| Risiko Sedang | 1 rumah sakit |
| Risiko Tinggi | Tidak memiliki rumah sakit |

Hasil analisis awal menunjukkan:

- 17 kecamatan kategori Aman.
- 7 kecamatan kategori Risiko Sedang.
- 7 kecamatan kategori Risiko Tinggi.

Klasifikasi tersebut didasarkan pada jumlah rumah sakit, bukan kapasitas tempat tidur, jumlah penduduk, atau waktu tempuh aktual.

### 6.3 Katalog Rumah Sakit

Katalog menyediakan informasi 68 rumah sakit rujukan dengan atribut antara lain:

- Kode rumah sakit.
- Nama rumah sakit.
- Alamat.
- Nomor telepon.
- Kepemilikan.
- Kelas.
- Tipe dan jenis fasilitas.

Pengguna dapat menyaring informasi berdasarkan kelas rumah sakit.

### 6.4 Layanan WMS dan WFS

GeoMedis menyediakan dua layanan interoperabilitas utama.

**Web Map Service (WMS)**

Digunakan untuk memperoleh representasi peta dalam bentuk gambar berdasarkan permintaan klien.

Operasi yang didukung:
- GetCapabilities.
- GetMap.

**Web Feature Service (WFS)**

Digunakan untuk memperoleh objek geografis beserta geometri dan atributnya.

Operasi yang didukung:
- GetCapabilities.
- DescribeFeatureType.
- GetFeature.

Layanan ini memungkinkan pemanfaatan informasi geospasial melalui perangkat lunak GIS yang mendukung standar OGC.

---

## 7. Analisis Spasial PostgreSQL/PostGIS

Analisis spasial menjadi komponen utama dalam pengolahan informasi GeoMedis Surabaya.

Tiga fungsi analisis utama yang digunakan adalah:

| Fungsi | Kegunaan |
|---|---|
| `fn_disparity_kecamatan()` | Menghitung jumlah rumah sakit dan klasifikasi zona pada setiap kecamatan. |
| `fn_rs_dalam_radius()` | Mengidentifikasi rumah sakit dalam radius pencarian dari lokasi pengguna. |
| `fn_bottleneck_sekitar_titik()` | Mengidentifikasi titik bottleneck dalam radius tertentu. |

Fungsi pendukung PostGIS yang digunakan meliputi:

- `ST_Intersects`
- `ST_DWithin`
- `ST_Distance`
- `ST_Area`
- `ST_Length`
- `ST_Transform`
- `ST_IsValid`

Indeks spasial GiST diterapkan untuk membantu mempercepat kueri berbasis geometri.

---

## 8. Teknologi dan Perangkat Lunak

| Teknologi | Fungsi |
|---|---|
| Python 3.11 | Bahasa pemrograman utama |
| Shiny for Python | Framework aplikasi web |
| Leaflet.js 1.9.4 | Visualisasi peta interaktif |
| PostgreSQL | Sistem manajemen basis data |
| PostGIS | Pengelolaan data spasial |
| pgAdmin 4 | Administrasi basis data |
| GeoServer | Publikasi layanan geospasial pada lingkungan yang menggunakannya |
| QGIS Desktop | Pengujian dan visualisasi layanan OGC |
| OSRM | Routing jaringan jalan |
| Open-Meteo | Informasi cuaca |
| Git dan GitHub | Pengelolaan versi kode |
| Posit Connect Cloud | Publikasi aplikasi daring |

---

## 9. Struktur Direktori Proyek

Struktur direktori utama:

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
│   └── Dokumentasi proyek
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
└── README.md
```

Nama berkas dan struktur aktual dapat mengikuti versi proyek yang diunggah. Berkas cadangan database dan kredensial tidak disertakan dalam repository publik.

---

## 10. Instalasi dan Konfigurasi

### 10.1 Persyaratan Sistem

Sebelum menjalankan aplikasi, siapkan:

1. Python 3.11 atau versi yang sesuai dengan konfigurasi proyek.
2. PostgreSQL.
3. Ekstensi PostGIS.
4. Git.
5. Koneksi internet untuk layanan eksternal.
6. QGIS Desktop untuk pengujian interoperabilitas.

### 10.2 Clone Repository

Jalankan:

```bash
git clone https://github.com/aishaclrss/GeoMedis-Surabaya.git
cd GeoMedis-Surabaya
```

Jika kode aplikasi berada di dalam subfolder, masuk ke direktori tersebut sesuai struktur repository.

### 10.3 Membuat Virtual Environment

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

### 10.4 Menginstal Dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 10.5 Konfigurasi Environment

Buat file `.env` berdasarkan `.env.example`.

Contoh konfigurasi lokal:

```env
PGHOST=localhost
PGPORT=5432
PGUSER=postgres
PGPASSWORD=isi_password_lokal
PGDATABASE=geomedis_surabaya
```

Nilai konfigurasi harus disesuaikan dengan lingkungan pengguna.

**Keamanan:** file `.env` tidak boleh dimasukkan ke GitHub publik. Jangan menggunakan kredensial contoh sebagai password produksi.

### 10.6 Menyiapkan Database

1. Buat database `geomedis_surabaya`.
2. Aktifkan ekstensi PostGIS.
3. Jalankan SQL aktivasi PostGIS.
4. Jalankan SQL pembuatan tabel dan indeks.
5. Jalankan SQL fungsi dan view.
6. Impor dataset sesuai prosedur proyek.
7. Periksa jumlah fitur, SRID, geometri, dan metadata.
8. Jalankan QA akhir.

Urutan eksekusi harus mengikuti skrip yang tersedia pada folder `02. SQL`.

### 10.7 Menjalankan Aplikasi

Jalankan aplikasi melalui entrypoint yang digunakan proyek:

```bash
shiny run --reload app.py
```

Alamat lokal dan port mengikuti informasi yang ditampilkan oleh Shiny pada terminal.

---

## 11. Endpoint Publikasi GeoMedis

**Aplikasi WebGIS**

https://azelsva-geomedicsurabaya.share.connect.posit.cloud/

**Halaman layanan WMS/WFS**

https://azelsva-geomedicsurabaya.share.connect.posit.cloud/wms-wfs

**Endpoint WMS**

```text
https://azelsva-geomedicsurabaya.share.connect.posit.cloud/geoserver/Geomedis/wms
```

**Endpoint WFS**

```text
https://azelsva-geomedicsurabaya.share.connect.posit.cloud/geoserver/Geomedis/wfs
```

Contoh permintaan WMS GetCapabilities:

```text
https://azelsva-geomedicsurabaya.share.connect.posit.cloud/geoserver/Geomedis/wms?service=WMS&request=GetCapabilities
```

Contoh permintaan WFS GetCapabilities:

```text
https://azelsva-geomedicsurabaya.share.connect.posit.cloud/geoserver/Geomedis/wfs?service=WFS&request=GetCapabilities
```

Contoh permintaan WFS GetFeature:

```text
https://azelsva-geomedicsurabaya.share.connect.posit.cloud/geoserver/Geomedis/wfs?service=WFS&version=2.0.0&request=GetFeature&typeNames=Geomedis:rumah_sakit&outputFormat=application/json
```

Endpoint publik dapat diuji melalui browser dan QGIS Desktop.

---

## 12. Pengujian dan Evaluasi Sistem

Evaluasi dilakukan untuk menilai kualitas basis data, performa layanan, kemudahan penggunaan, serta kesiapan infrastruktur informasi geospasial.

### 12.1 Pengujian Fungsional

Pengujian meliputi:

- Halaman peta dan pemilihan lokasi.
- Dashboard persebaran rumah sakit.
- Katalog rumah sakit dan filter kelas.
- Pencarian rute dan alternatif perjalanan.
- Ekspor CSV, GeoJSON, dan PDF.
- Layanan WMS dan WFS.

### 12.2 Pengujian Usability

System Usability Scale (SUS) digunakan untuk mengevaluasi persepsi kemudahan penggunaan aplikasi.

Pengujian melibatkan pengguna di luar kelompok dengan lima skenario tugas dan sepuluh butir pernyataan SUS.

Perhitungan skor mengikuti rumus standar SUS:

- Butir ganjil: jawaban dikurangi 1.
- Butir genap: 5 dikurangi jawaban.
- Jumlah kontribusi dikalikan 2,5.

Skor berada pada rentang 0–100 dan bukan persentase keberhasilan.

### 12.3 Pengujian Kinerja OGC

Pengujian layanan dilakukan melalui:

- WMS GetMap.
- WFS GetFeature.

Setiap layer diuji secara berulang untuk memperoleh median, persentil ke-95 (P95), waktu maksimum, dan jumlah permintaan gagal.

Ambang respons yang digunakan dalam evaluasi praktikum adalah 5 detik. Interpretasi hasil harus mempertimbangkan kondisi pengujian dan karakteristik setiap layer.

### 12.4 Quality Assurance Database

QA akhir terdiri atas sembilan pemeriksaan:

1. Jumlah tabel spasial.
2. Keberadaan Primary Key.
3. Indeks spasial GiST.
4. Kesesuaian SRID dan tipe geometri.
5. Kesesuaian jumlah fitur dengan metadata.
6. Geometri NULL, kosong, atau tidak valid.
7. Pencatatan dataset dalam metadata.
8. Kelengkapan elemen metadata.
9. Pencatatan endpoint WMS.

Pengujian dilakukan pada basis data utama dan basis data hasil pemulihan apabila proses backup dan restore telah selesai.

### 12.5 Evaluasi Infrastruktur Informasi Geospasial

Evaluasi IIG mencakup lima komponen:

- Kebijakan.
- Kelembagaan.
- Teknologi.
- Sumber Daya Manusia.
- Standar.

Setiap komponen dinilai berdasarkan indikator, bukti implementasi, dan bobot penilaian sesuai rubrik yang digunakan pada praktikum.

Hasil akhir dicantumkan setelah skor dan pembobotan diverifikasi.

---

## 13. Backup dan Pemulihan

Untuk menjaga keberlanjutan sistem, proyek menyediakan mekanisme backup dan pemulihan basis data.

Backup database dilakukan menggunakan PostgreSQL `pg_dump` dengan format custom.

Contoh:

```bash
pg_dump -Fc -d geomedis_surabaya -f backup.dump
```

Pemulihan database dilakukan menggunakan `pg_restore` ke database pengujian terpisah.

Contoh:

```bash
pg_restore --no-owner --no-privileges -d geomedis_restore_test backup.dump
```

Sebelum restore, pastikan ekstensi PostGIS tersedia pada database tujuan.

Setelah pemulihan, lakukan verifikasi tabel, jumlah fitur, indeks, fungsi, metadata, dan QA akhir.

Backup GeoServer dilakukan dengan menyalin Data Directory aktual sesuai lokasi konfigurasi server. Kredensial dan informasi sensitif tidak boleh dibagikan dalam repository publik.

---

## 14. Keterbatasan Sistem

GeoMedis Surabaya memiliki beberapa keterbatasan yang perlu diperhatikan:

1. Klasifikasi ketimpangan masih didasarkan pada jumlah rumah sakit, belum memperhitungkan kapasitas tempat tidur dan jumlah penduduk.
2. Estimasi waktu perjalanan menggunakan faktor penyesuaian dan penalti, bukan pengukuran antrean kendaraan secara langsung.
3. Hasil routing bergantung pada ketersediaan layanan OSRM dan kualitas jaringan jalan.
4. Informasi cuaca bergantung pada ketersediaan Open-Meteo API.
5. Data yang digunakan memiliki perbedaan tahun dan sumber, sehingga pembaruan berkala diperlukan.
6. Ketersediaan endpoint publik bergantung pada layanan hosting dan konfigurasi deployment.

Keterbatasan tersebut menjadi dasar pengembangan lanjutan agar sistem dapat memberikan informasi aksesibilitas yang lebih komprehensif.

---

## 15. Pengembangan Selanjutnya

Pengembangan GeoMedis Surabaya dapat diarahkan pada:

- Integrasi kepadatan penduduk dan kapasitas rumah sakit.
- Pengembangan analisis closest facility dan service area.
- Pemanfaatan data lalu lintas aktual.
- Pengembangan sistem pembaruan data berkala.
- Penguatan metadata dan katalog geospasial.
- Pengembangan interoperabilitas layanan OGC.
- Peningkatan performa aplikasi dan layanan geospasial.

---

## 16. Lisensi dan Atribusi

GeoMedis Surabaya merupakan proyek akademik yang dikembangkan untuk keperluan pembelajaran dan penerapan Infrastruktur Informasi Geospasial.

Penggunaan kode, dataset, dan hasil analisis harus memperhatikan lisensi perangkat lunak serta ketentuan atribusi sumber data masing-masing.

Pengguna yang memanfaatkan kembali data dari Kementerian Kesehatan RI, BIG, dan OpenStreetMap wajib mengikuti ketentuan penggunaan dari penyedia data tersebut.

---

## 17. Kontak dan Kontributor

**Kelompok 7 — Teknik Geomatika ITS**

- Yurizka Salsabillah
- Aisha Clarissa Suwono
- Devya Laksmi Wardhani
- Avisa Azalia

Institut Teknologi Sepuluh Nopember  
Surabaya, Jawa Timur, Indonesia  
2026

---

<p align="center">
  **GeoMedis Surabaya**
  <br/>
  *Geospatial Information for Better Healthcare Accessibility.*
</p>
