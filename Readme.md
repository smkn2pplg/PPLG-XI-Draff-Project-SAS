Berikut adalah opsi proyek terapan nyata untuk siswa **SMK PPLG (Pengembangan Perangkat Lunak dan Gim)** menggunakan **Java** (GUI Swing/JavaFX, OOP lanjutan, pemodelan UML/ERD, dan pustaka eksternal seperti JDBC) yang terintegrasi dengan **Basis Data relasional (SQL)** serta memuat unsur teks, grafis, atau multimedia.

---

## Opsi Proyek Terapan & Portofolio Siswa SMK PPLG

| No | Judul Proyek | Fokus Basis Data & SQL | Fokus Java (OOP Lanjutan, GUI & Library) | Unsur Teks, Grafis & Multimedia |
| --- | --- | --- | --- | --- |
| **1** | **Sistem Kasir & Inventori Kafe/UMKM** | Relasi `produk`, `kategori`, `transaksi`, `detail_transaksi`; `JOIN`, transaksi atomik (`COMMIT`/`ROLLBACK`), dan laporan rekap harian. | Inheritance (`ProdukMakanan`, `ProdukMinuman`), `interface` pembayaran/cetak struk, JDBC, dan pustaka cetak PDF/struk. | Teks struk & nota, ikon/foto menu pada katalog GUI, serta suara notifikasi saat transaksi berhasil. |
| **2** | **Aplikasi Peminjaman Alat & Aset Bengkel/Lab** | Relasi `barang`, `peminjam`, `peminjaman`, `pengembalian`; query status ketersediaan dan perhitungan denda keterlambatan. | Encapsulation & polymorphism (`AlatElektronik`, `AlatUkur`), validasi form GUI, dan pustaka ekspor laporan (CSV/Excel/PDF). | Label status visual/grafis kondisi alat, pratinjau foto aset, serta laporan teks riwayat peminjaman. |
| **3** | **Manajemen Perpustakaan & Katalog Buku Digital** | Relasi `anggota`, `buku`, `rak`, `sirkulasi`; pencarian multi-kriteria (`LIKE`, `JOIN`) dan statistik peminjaman bulanan. | Abstract class/interface peminjaman, desain antarmuka tabel & form GUI, serta pustaka *barcode* atau grafik statistik. | Sampul buku (grafis), ringkasan teks & sinopsis, serta grafik batang jumlah koleksi per kategori. |
| **4** | **Sistem Absensi & Jadwal Piket Kelas / Ekstrakurikuler** | Relasi `siswa`, `kelas`/`ekskul`, `jadwal`, `absensi`; rekap kehadiran (`COUNT`, `GROUP BY`) dan filter rentang tanggal. | Hierarki kelas (`Siswa`, `Pengurus`), event handling GUI, dan pustaka tanggal/waktu (`java.time`) serta ekspor rekap. | Indikator warna/grafis status hadir/izin/alpa, rekap teks harian, dan audio/bel pengingat jadwal. |
| **5** | **Aplikasi Booking Lapangan / Studio Musik & Latihan** | Relasi `ruangan_lapangan`, `penyewa`, `jadwal_booking`, `pembayaran`; pengecekan bentrok jam (`BETWEEN` / validasi slot waktu). | OOP lanjutan untuk aturan tarif (`TarifReguler`, `TarifMember`), kalender/slot GUI, dan pustaka format tanggal/PDF. | Denah/foto studio atau lapangan, daftar jadwal teks, dan efek suara konfirmasi *booking*. |

---

## Alur Pemodelan & Implementasi yang Disarankan

Susunan tahapan pelaksanaan:

1. **Pemodelan Perangkat Lunak & Basis Data:**
* Buat *Use Case Diagram* dan *Class Diagram* (menunjukkan pewarisan, antarmuka, dan relasi antarobjek).
* Rancang *Entity Relationship Diagram* (ERD) ternormalisasi (minimal 3NF) lalu tulis skrip DDL (`CREATE TABLE`, `PRIMARY KEY`, `FOREIGN KEY`) dan DML (`INSERT`, `SELECT`, `UPDATE`, `DELETE`, `JOIN`, agregasi).


2. **Arsitektur Java & Pemanfaatan Pustaka:**
* Pisahkan lapisan kode (`model`, `dao`/`repository`, `service`, dan `ui`/`controller`) agar mudah dirawat dan dijelaskan saat sidang/wawancara portofolio.
* Gunakan pustaka JDBC (misalnya MySQL Connector/J atau SQLite JDBC) serta pustaka pendukung antarmuka, grafik, laporan, atau audio sesuai kebutuhan proyek.


3. **Antarmuka GUI & Multimultimedia:**
* Bangun antarmuka desktop yang jelas (form input, tabel data, pencarian, dan pesan validasi) dengan elemen visual/grafis, teks terstruktur, atau umpan balik suara/gambar yang relevan.


4. **Dokumentasi Portofolio:**
* Sertakan tangkapan layar aplikasi, diagram UML & ERD, cuplikan *query* SQL utama, serta repositori kode (Git) beserta panduan menjalankan aplikasi.

---
# MINI JURNAL PORTOFOLIO PROYEK APLIKASI

> **Petunjuk Pengisian:** Ganti seluruh teks di dalam tanda kurung siku `[...]` sesuai dengan detail proyek masing-masing. Pastikan seluruh gambar diagram dan tangkapan layar sudah disimpan di dalam folder repositori agar tampil rapi di GitHub/GitLab.

## 1. Identitas Proyek & Siswa

| Keterangan | Detail |
| :--- | :--- |
| **Judul Aplikasi** | `[Nama Aplikasi]` |
| **Nama Siswa** |  `[I Made Budi¹ (Ketua / Database & Backend)]` |
|  | `[Ni Luh Sari² (Anggota / UI & Dokumentasi)]` |
|  | `[Komang Adi² (Anggota / Logika OOP & Testing)]`  | 
| **Kelas / Konsentrasi** | `[Kelas, misal: XI PPLG 1 - Pengembangan Perangkat Lunak dan Gim]` |
| **Mata Pelajaran** | `Basis Data & Pemrograman Berbasis Teks, Grafis, dan Multimedia (Java)` |
| **Periode Pengerjaan** | `[Tanggal Mulai] s.d. [Tanggal Selesai]` |
| **Tautan Repositori Git** | `[https://github.com/username/nama-repositori]` |

## 2. Ringkasan Masalah & Solusi

* **Latar Belakang Masalah:**

  `[Jelaskan masalah nyata di lingkungan sekitar/sekolah/UMKM yang ingin diselesaikan melalui aplikasi ini.]`

* **Solusi yang Ditawarkan:**

  `[Jelaskan secara singkat bagaimana aplikasi Java dan Basis Data ini menyelesaikan masalah tersebut.]`

* **Implementasi Unsur Teks, Grafis, dan Multimedia:**

  * **Teks:** `[Contoh: Cetak struk/nota, tabel data, ringkasan laporan, pesan validasi.]`
  * **Grafis:** `[Contoh: Ikon tombol, foto produk/aset, grafik rekapitulasi, indikator warna status.]`
  * **Multimedia:** `[Contoh: Efek suara notifikasi transaksi/pengingat atau pratinjau media pendukung.]`

## 3. Pemodelan Perangkat Lunak (UML) & Basis Data (ERD)

### A. Diagram UML (*Use Case* & *Class Diagram*)

* **Aktor & Fitur Utama (*Use Case*):**

  * **`[Aktor 1]`**: `[Daftar fitur yang dapat diakses oleh aktor 1]`
  * **`[Aktor 2]`**: `[Daftar fitur yang dapat diakses oleh aktor 2]`

* **Penerapan Pemrograman Berorientasi Objek (OOP) Lanjutan:**

  * **Superclass / Abstract Class / Interface:** `[Nama kelas/interface dan perannya]`
  * **Subclass / Implementasi:** `[Nama kelas turunan dan perilaku khusus/overriding-nya]`

* **Visual Diagram UML:**

  *(Catatan: Simpan file gambar di folder `docs/` pada repositori)*

  ```markdown
  ![Use Case Diagram](docs/use-case-diagram.png)
  ![Class Diagram](docs/class-diagram.png)
  ```

### B. *Entity Relationship Diagram* (ERD) & Desain Basis Data

* **Daftar Entitas & Relasi:**

  `[Jelaskan tabel utama dan kardinalitas relasinya, misal: tabel_induk (1) --- (N) tabel_anak]`

* **Tingkat Normalisasi:**

  `[Misal: Sudah melalui tahap normalisasi hingga 3NF]`

* **Visual ERD:**

  *(Catatan: Simpan file gambar ERD di folder `docs/` pada repositori)*

  ```markdown
  ![Entity Relationship Diagram](docs/erd.png)
  ```

## 4. Cuplikan *Query* SQL Utama

### A. Pembuatan Tabel & Relasi (DDL)

```sql
-- Ganti dengan query CREATE TABLE utama pada proyekmu
CREATE TABLE [nama_tabel_utama] (
    id_[entitas] INT PRIMARY KEY AUTO_INCREMENT,
    [nama_kolom_1] VARCHAR(100) NOT NULL,
    [nama_kolom_2] DECIMAL(12, 2) NOT NULL DEFAULT 0
);

CREATE TABLE [nama_tabel_relasi] (
    id_[relasi] INT PRIMARY KEY AUTO_INCREMENT,
    id_[entitas] INT NOT NULL,
    [tanggal_transaksi] DATETIME DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_[nama_constraint] FOREIGN KEY (id_[entitas])
        REFERENCES [nama_tabel_utama](id_[entitas])
        ON UPDATE CASCADE
        ON DELETE RESTRICT
);
```

### B. Manipulasi & Pengambilan Data Laporan (DML)

```sql
-- Ganti dengan query SELECT JOIN / agregasi / pencarian yang digunakan di aplikasi
SELECT 
    u.[nama_kolom_1],
    COUNT(r.id_[relasi]) AS jumlah_data
FROM [nama_tabel_utama] u
JOIN [nama_tabel_relasi] r ON u.id_[entitas] = r.id_[entitas]
GROUP BY u.[nama_kolom_1];
```

* **Penjelasan Query:**

  `[Jelaskan fungsi query di atas dan pada bagian/fitur Java mana query tersebut dijalankan.]`

## 5. Struktur Proyek Java & Pemanfaatan Pustaka (*Library*)

### A. Struktur Direktori Kode Sumber

```text
[nama-folder-proyek]/
├── database/
│   └── schema.sql              # Skrip DDL & data awal database
├── docs/
│   ├── use-case-diagram.png    # Gambar Use Case Diagram
│   ├── class-diagram.png       # Gambar Class Diagram
│   └── erd.png                 # Gambar ERD
├── screenshots/
│   ├── 01-halaman-utama.png    # Tangkapan layar menu utama
│   ├── 02-form-transaksi.png   # Tangkapan layar form input
│   └── 03-laporan-data.png     # Tangkapan layar tabel/laporan
├── src/
│   ├── model/                  # Kelas entitas, inheritance, dan interface
│   ├── dao/                    # Kelas akses database (JDBC CRUD)
│   ├── service/                # Logika bisnis dan validasi
│   └── ui/                     # Antarmuka pengguna (Swing / JavaFX)
└── MINI_JURNAL_PORTOFOLIO.md
```

### B. Pustaka (*Library*) Eksternal yang Digunakan

| Nama Pustaka (*Library*) | Versi | Fungsi dalam Aplikasi |
| :--- | :--- | :--- |
| `[Misal: MySQL Connector/J atau SQLite JDBC]` | `[Versi]` | `[Koneksi dan eksekusi query SQL dari Java]` |
| `[Misal: iText / Apache POI / JFreeChart]` | `[Versi]` | `[Ekspor laporan PDF/Excel atau pembuatan grafik]` |
| `[Pustaka lainnya jika ada]` | `[Versi]` | `[Fungsi pustaka]` |

## 6. Tangkapan Layar (*Screenshot*) Aplikasi

### 1. Halaman Utama / Login

* **Deskripsi:** `[Jelaskan komponen GUI yang tampil dan navigasi yang tersedia.]`

```markdown
![Halaman Utama](screenshots/01-halaman-utama.png)
```

### 2. Halaman Input & Pengelolaan Data

* **Deskripsi:** `[Jelaskan alur input data, elemen grafis/multimedia, dan penanganan kesalahan (validasi).]`

```markdown
![Form Transaksi](screenshots/02-form-transaksi.png)
```

### 3. Halaman Data & Laporan

* **Deskripsi:** `[Jelaskan bagaimana hasil query database ditampilkan, difilter, atau dicetak.]`

```markdown
![Laporan Data](screenshots/03-laporan-data.png)
```

## 7. Panduan Menjalankan Aplikasi

### Prasyarat Sistem

* **Java Development Kit (JDK):** `[Misal: JDK 17 atau lebih baru]`
* **Sistem Manajemen Basis Data (DBMS):** `[Misal: MySQL 8.0 / MariaDB / SQLite]`
* **IDE / Build Tool:** `[Misal: NetBeans / IntelliJ IDEA / VS Code / Maven]`

### Langkah Instalasi & Eksekusi

1. **Clone repositori ini ke komputer lokal:**

   ```bash
   git clone [https://github.com/username/nama-repositori.git]
   cd [nama-repositori]
   ```

2. **Siapkan basis data:**

   * Buat database baru dengan nama `[nama_database]`.
   * Import berkas skrip SQL yang tersedia di folder `database/schema.sql`:

     ```bash
     mysql -u [username] -p [nama_database] < database/schema.sql
     ```

3. **Konfigurasi koneksi database:**

   * Buka berkas konfigurasi koneksi di `[src/config/DatabaseConfig.java atau path file koneksi]`.
   * Sesuaikan `URL`, `USER`, dan `PASSWORD` dengan pengaturan server lokal.

4. **Jalankan aplikasi:**

   * Buka proyek menggunakan IDE atau jalankan melalui terminal sesuai konfigurasi proyek (`Main.java`).

## 8. Evaluasi & Rencana Pengembangan

* **Kendala yang Dihadapi & Solusinya:**

  `[Tuliskan 1–2 masalah teknis yang ditemui saat pengerjaan (misal: error koneksi JDBC, validasi input, layout GUI) dan bagaimana cara menyelesaikannya.]`

* **Rencana Pengembangan Selanjutnya:**

  `[Tuliskan ide pengembangan fitur ke depan apabila proyek ini dilanjutkan.]`

---

## Lampiran: Rubrik Penilaian Proyek & Portofolio Siswa SMK PPLG

| Aspek Penilaian (Bobot) | Skor 4 — Sangat Baik | Skor 3 — Baik | Skor 2 — Cukup | Skor 1 — Kurang |
| :--- | :--- | :--- | :--- | :--- |
| **1. Pemodelan Perangkat Lunak & Basis Data (20%)** | Diagram UML (*Use Case* & *Class Diagram*) dan ERD jelas, konsisten, dan ternormalisasi (3NF). Skrip DDL/DML (`PRIMARY KEY`, `FOREIGN KEY`, relasi, dan `JOIN`/agregasi) berjalan tanpa *error*. | UML dan ERD cukup lengkap dan sesuai alur aplikasi; tabel dan relasi berjalan dengan sedikit kekurangan minor pada batasan/normalisasi. | Diagram atau struktur tabel masih parsial/kurang konsisten dengan aplikasi; masih ada relasi atau *query* yang kurang tepat. | Tidak ada diagram/ERD yang jelas atau basis data tidak terhubung/tidak sesuai dengan kebutuhan aplikasi. |
| **2. Implementasi Java: OOP Lanjutan & Struktur Kode (25%)** | Menerapkan pewarisan/*inheritance*, *abstract class*/*interface* atau *polymorphism*, enkapsulasi, serta pemisahan *package* (`model`, `dao`/akses data, logika, `ui`) secara rapi dan modular. | Menerapkan OOP lanjutan dan pemisahan kelas dengan baik, meskipun beberapa bagian logika masih tercampur pada kelas antarmuka/utama. | Menggunakan kelas dan objek dasar, namun penerapan OOP lanjutan atau pemisahan tanggung jawab kode masih terbatas. | Kode menumpuk pada satu/sedikit kelas prosedural tanpa struktur yang terorganisasi. |
| **3. GUI, Pustaka (*Library*) & Teks/Grafis/Multimedia (25%)** | Antarmuka GUI (Swing/JavaFX) rapi, responsif, dan tervalidasi; pustaka eksternal (JDBC, grafik/laporan/audio, dll.) berfungsi baik; unsur teks, grafis, dan multimedia terintegrasi bermakna. | GUI berfungsi dengan baik dan memuat unsur teks, grafis, atau multimedia serta pustaka pendukung, meski tampilan atau validasi input masih bisa diperhalus. | GUI dasar dan koneksi pustaka berjalan untuk alur utama, tetapi unsur grafis/multimedia atau penanganan *error* masih minim. | GUI tidak berjalan optimal, pustaka gagal dimuat, atau tidak memenuhi unsur teks/grafis/multimedia. |
| **4. Integrasi CRUD & Fungsionalitas Utama (15%)** | Seluruh fitur utama (tambah, baca, ubah, hapus, pencarian/filter, dan rekap data) tersinkronisasi penuh dengan basis data dan menangani kasus input tidak valid secara aman. | Fitur utama berjalan lancar untuk data normal; beberapa kasus batas (*edge case*) atau pesan umpan balik pengguna belum lengkap. | Hanya sebagian fitur CRUD atau alur utama yang berfungsi; masih sering terjadi *crash* atau data tidak tersimpan. | Fitur utama belum berjalan atau gagal melakukan operasi baca/tulis data. |
| **5. Dokumentasi Mini Jurnal & Repositori Git (15%)** | Mini jurnal terisi lengkap dan akurat: tangkapan layar aplikasi, diagram UML & ERD, cuplikan *query* SQL utama, tautan repositori Git rapi, serta panduan menjalankan aplikasi jelas dan teruji. | Mini jurnal memuat sebagian besar komponen (tangkapan layar, diagram, SQL, Git, dan panduan jalan) dengan beberapa bagian yang masih ringkas. | Mini jurnal belum lengkap (ada bagian penting yang kosong atau kurang jelas, seperti *query* SQL, diagram, atau langkah menjalankan). | Tidak ada dokumentasi mini jurnal yang memadai atau repositori/panduan tidak dapat diikuti. |

### Rumus Nilai Akhir & Konversi Predikat

* **Skor Akhir (skala 0–100):** dihitung dengan rumus berikut:

> **Nilai Akhir** = ∑ (Skor Aspek [1–4] × 25 × Bobot Aspek)

*Contoh perhitungan:* jika skor kelima aspek adalah **4, 3, 4, 3, 4**, maka:
* Nilai Akhir = (100 × 0,20) + (75 × 0,25) + (100 × 0,25) + (75 × 0,15) + (100 × 0,15)
* Nilai Akhir = 20 + 18,75 + 25 + 11,25 + 15 = **90**

* **Rentang Predikat Acuan:**
  * **90 – 100:** Sangat Baik (A)
  * **80 – 89:** Baik (B)
  * **70 – 79:** Cukup (C)
  * **Nilai kurang dari 70:** Kurang (D)

### Lembar Penilaian Guru (Diisi Saat Evaluasi)

| Aspek Penilaian | Bobot | Skor (1–4) | Nilai Terbobot | Catatan / Masukan Guru |
| :--- | :---: | :---: | :---: | :--- |
| 1. Pemodelan Perangkat Lunak & Basis Data | 20% | `[ ]` | `[ ]` | `[Catatan]` |
| 2. Implementasi Java: OOP Lanjutan & Struktur Kode | 25% | `[ ]` | `[ ]` | `[Catatan]` |
| 3. GUI, Pustaka & Teks/Grafis/Multimedia | 25% | `[ ]` | `[ ]` | `[Catatan]` |
| 4. Integrasi CRUD & Fungsionalitas Utama | 15% | `[ ]` | `[ ]` | `[Catatan]` |
| 5. Dokumentasi Mini Jurnal & Repositori Git | 15% | `[ ]` | `[ ]` | `[Catatan]` |
| **Total Nilai Akhir** | **100%** | — | **`[ ]`** | **Predikat: `[A / B / C / D]`** |
