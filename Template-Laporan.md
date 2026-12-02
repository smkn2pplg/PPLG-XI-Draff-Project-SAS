# MINI JURNAL PORTOFOLIO PROYEK APLIKASI

> **Petunjuk Pengisian:** Ganti seluruh teks di dalam tanda kurung siku `[...]` sesuai dengan detail proyek masing-masing. Pastikan seluruh gambar diagram dan tangkapan layar sudah disimpan di dalam folder repositori agar tampil rapi di GitHub/GitLab.

---

## 1. Identitas Proyek & Siswa

| Keterangan | Detail |
| :--- | :--- |
| **Judul Aplikasi** | `[Nama Aplikasi]` |
| **Nama Siswa** | `[Nama Lengkap Siswa]` |
| **NIS** | `[Nomor Induk Siswa]` |
| **Kelas / Konsentrasi** | `[Kelas, misal: XI PPLG 1 - Pengembangan Perangkat Lunak dan Gim]` |
| **Mata Pelajaran** | `Basis Data & Pemrograman Berbasis Teks, Grafis, dan Multimedia (Java)` |
| **Periode Pengerjaan** | `[Tanggal Mulai] s.d. [Tanggal Selesai]` |
| **Tautan Repositori Git** | `[https://github.com/username/nama-repositori]` |

---

## 2. Ringkasan Masalah & Solusi

* **Latar Belakang Masalah:**  
  `[Jelaskan masalah nyata di lingkungan sekitar/sekolah/UMKM yang ingin diselesaikan melalui aplikasi ini.]`

* **Solusi yang Ditawarkan:**  
  `[Jelaskan secara ringkas bagaimana aplikasi Java dan Basis Data ini menyelesaikan masalah tersebut.]`

* **Implementasi Unsur Teks, Grafis, dan Multimedia:**
  * **Teks:** `[Contoh: Cetak struk/nota, tabel data, ringkasan laporan, pesan validasi.]`
  * **Grafis:** `[Contoh: Ikon tombol, foto produk/aset, grafik rekapitulasi, indikator warna status.]`
  * **Multimedia:** `[Contoh: Efek suara notifikasi transaksi/pengingat atau pratinjau media pendukung.]`

---

## 3. Pemodelan Perangkat Lunak (UML) & Basis Data (ERD)

### A. Diagram UML (*Use Case* & *Class Diagram*)

* **Aktor & Fitur Utama (*Use Case*):**
  * **`[Aktor 1]`**: `[Daftar fitur yang dapat diakses oleh aktor 1]`
  * **`[Aktor 2]`**: `[Daftar fitur yang dapat diakses oleh aktor 2]`

* **Penerapan Pemrograman Berorientasi Objek (OOP) Lanjutan:**
  * **Superclass / Abstract Class / Interface:** `[Nama kelas/interface dan perannya]`
  * **Subclass / Implementasi:** `[Nama kelas turunan dan perilaku khusus/overriding-nya]`

* **Visual Diagram UML:**  
  ![Use Case Diagram](docs/use-case-diagram.png)  
  ![Class Diagram](docs/class-diagram.png)  
  *(Catatan: Simpan file gambar di folder `docs/` pada repositori)*

### B. *Entity Relationship Diagram* (ERD) & Desain Basis Data

* **Daftar Entitas & Relasi:**  
  `[Jelaskan tabel utama dan kardinalitas relasinya, misal: tabel_induk (1) --- (N) tabel_anak]`
* **Tingkat Normalisasi:**  
  `[Misal: Sudah melalui tahap normalisasi hingga 3NF]`

* **Visual ERD:**  
  ![Entity Relationship Diagram](docs/erd.png)  
  *(Catatan: Simpan file gambar ERD di folder `docs/` pada repositori)*

---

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

---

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
└── README.md / MINI_JURNAL_PORTOFOLIO.md
```

### B. Pustaka (*Library*) Eksternal yang Digunakan

| Nama Pustaka (*Library*) | Versi | Fungsi dalam Aplikasi |
| :--- | :--- | :--- |
| `[Misal: MySQL Connector/J atau SQLite JDBC]` | `[Versi]` | `[Koneksi dan eksekusi query SQL dari Java]` |
| `[Misal: iText / Apache POI / JFreeChart]` | `[Versi]` | `[Ekspor laporan PDF/Excel atau pembuatan grafik]` |
| `[Pustaka lainnya jika ada]` | `[Versi]` | `[Fungsi pustaka]` |

---

## 6. Tangkapan Layar (*Screenshot*) Aplikasi

### 1. Halaman Utama / Login
![Halaman Utama](screenshots/01-halaman-utama.png)
* **Deskripsi:** `[Jelaskan komponen GUI yang tampil dan navigasi yang tersedia.]`

### 2. Halaman Input & Pengelolaan Data
![Form Input Data](screenshots/02-form-transaksi.png)
* **Deskripsi:** `[Jelaskan alur input data, elemen grafis/multimedia, dan penanganan kesalahan (validasi).]`

### 3. Halaman Data & Laporan
![Halaman Laporan](screenshots/03-laporan-data.png)
* **Deskripsi:** `[Jelaskan bagaimana hasil query database ditampilkan, difilter, atau dicetak.]`

---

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

---

## 8. Evaluasi & Rencana Pengembangan

* **Kendala yang Dihadapi & Solusinya:**  
  `[Tuliskan 1–2 masalah teknis yang ditemui saat pengerjaan (misal: error koneksi JDBC, validasi input, layout GUI) dan bagaimana cara menyelesaikannya.]`

* **Rencana Pengembangan Selanjutnya:**  
  `[Tuliskan ide pengembangan fitur ke depan apabila proyek ini dilanjutkan.]`
