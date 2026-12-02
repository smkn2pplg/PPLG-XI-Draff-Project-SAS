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

Agar proyek siap dijadikan **portofolio**, arahkan siswa menyusunnya secara bertahap:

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

Agar proyek siap dijadikan **portofolio**, arahkan siswa menyusunnya secara bertahap:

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
