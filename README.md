# Database-Laundry-KOS
Project UAS Database Laundry KOS Nayaka &amp; Aurel

# Sistem Manajemen Basis Data Laundry Kos (Oracle SQL & PL/SQL)

Repositori ini berisi implementasi skema basis data relasional, otomatisasi aturan bisnis menggunakan PL/SQL trigger, data uji sintetis, kueri analitik bisnis, *view*, *indexing*, serta skenario pengujian transaksi untuk studi kasus operasional **Laundry Kosan**.

Proyek ini disusun untuk memenuhi tugas akhir mata kuliah **INF209 – Basis Data** (Tahun Akademik 2025/2026).

---

## 📋 Informasi Proyek & Tim Penyusun

* **Mata Kuliah:** INF209 – Basis Data
* **Target DBMS:** Oracle Database 19c / 21c / 26ai (kompatibel dengan Oracle SQL Developer & Oracle FreeSQL)
* **Anggota Kelompok & Kontribusi:**
  * **Nayaka Fiqih Maheswara Prabumulia** (2025071039) — *Perancangan skema DDL, otomatisasi PL/SQL compound trigger & validasi, pengujian transaksi, serta dokumentasi teknis*
  * **Rafli Aurelio** (2025071027) — *Penyusunan data sintetis DML, kueri pertanyaan bisnis (BQ-01 s.d. BQ-05), view pelaporan, dan pengujian skenario*

> **Catatan Privasi & Keamanan:** Seluruh data pelanggan, nomor telepon, alamat kos, karyawan, dan transaksi di dalam repositori ini merupakan **data sintetis** yang dibuat khusus untuk keperluan pengujian akademik. Tidak ada data pribadi nyata, kata sandi, maupun *connection string* berkredensial yang disertakan.

---

## 🏗️ Arsitektur & Struktur Tabel (3NF)

Basis data terdiri dari **8 tabel utama** yang telah dinormalisasi hingga bentuk normal ketiga (**3NF**) dengan *identity primary key*, *foreign key*, serta batasan integritas (`CHECK`, `UNIQUE`, `NOT NULL`):

| No | Nama Tabel | Deskripsi & Fungsi Utama |
| :--- | :--- | :--- |
| 1 | `PELANGGAN` | Menyimpan profil penghuni kos (`id_pelanggan`, `nama_pelanggan`, `no_hp` unik, `alamat_kos`, `tgl_daftar`). |
| 2 | `KARYAWAN` | Menyimpan data staf operasional seperti kasir dan operator cuci beserta status keaktifan (`Y`/`N`). |
| 3 | `LAYANAN` | Katalog jenis layanan laundry (`KG` atau `PCS`), harga satuan, dan estimasi lama pengerjaan (hari). |
| 4 | `PROMO` | Daftar kode promo aktif, persentase potongan (`0–100%`), serta periode berlaku. |
| 5 | `ORDER_LAUNDRY` | Header transaksi order yang menghubungkan pelanggan, karyawan, dan promo opsional, lengkap dengan tanggal estimasi, status pengerjaan, dan `total_biaya`. |
| 6 | `DETAIL_ORDER` | Tabel penghubung (*junction*) M:N antara `ORDER_LAUNDRY` dan `LAYANAN`, menyimpan kuantitas, `harga_saat_order`, dan `subtotal`. |
| 7 | `PEMBAYARAN` | Mencatat riwayat pembayaran per order (mendukung pembayaran penuh maupun DP/cicilan via `TUNAI`, `QRIS`, atau `TRANSFER`). |
| 8 | `LOG_STATUS` | Jejak audit (*audit trail*) otomatis setiap kali order dibuat atau mengalami perubahan status pengerjaan. |

---

## ⚙️ Otomatisasi Bisnis (PL/SQL Triggers)

Tiga trigger utama diimplementasikan untuk menjaga integritas dan konsistensi alur operasional:

1. **`trg_hitung_total_order` (*Compound Trigger*):**
   * Bekerja pada event `INSERT`, `UPDATE`, dan `DELETE` di tabel `DETAIL_ORDER`.
   * Menggunakan pola *compound trigger* (`AFTER EACH ROW` & `AFTER STATEMENT`) untuk menghindari error *mutating table* (`ORA-04091`), menghitung ulang total `subtotal`, menerapkan potongan promo dari `PROMO`, dan memperbarui `total_biaya` di `ORDER_LAUNDRY`.
2. **`trg_cek_batas_pembayaran`:**
   * Bekerja `BEFORE INSERT OR UPDATE` pada tabel `PEMBAYARAN`.
   * Mencegah total akumulasi pembayaran melebihi `total_biaya` order (`ORA-20001`).
3. **`trg_order_status_log`:**
   * Bekerja `AFTER INSERT OR UPDATE` pada kolom `status_order` di tabel `ORDER_LAUNDRY`.
   * Mencatat perubahan status ke `LOG_STATUS` dan memblokir perubahan status menjadi `DIAMBIL` jika order belum lunas (`ORA-20002`).

---

## 📊 Kueri Bisnis, View & Optimasi Index

* **Business Questions (`BQ-01` – `BQ-05`):**
  * `BQ-01`: Analisis layanan paling laris dan pendapatan kotor per bulan.
  * `BQ-02`: Daftar 5 pelanggan dengan total belanja terbesar.
  * `BQ-03`: Pemantauan order yang melewati `tgl_estimasi` tetapi belum berstatus `SELESAI` atau `DIAMBIL`.
  * `BQ-04`: Daftar order belum lunas beserta rincian sisa tagihan.
  * `BQ-05`: Pelanggan dengan total transaksi di atas rata-rata seluruh pelanggan.
* **Reporting View (`v_ringkasan_tagihan_order`):** Menyajikan ringkasan status order, total biaya, total pembayaran masuk, sisa tagihan, serta label status pembayaran (`LUNAS` / `BELUM_LUNAS`).
* **Indexing:** Penambahan index pada kolom *foreign key* dan filter pencarian (`idx_order_pelanggan`, `idx_order_status_est`, `idx_bayar_order`, `idx_log_order_waktu`) untuk mempercepat proses *join* dan penyaringan laporan.

---

## 🚀 Cara Menjalankan & Menguji Skrip

1. **Prasyarat:**
   * Siapkan skema/user baru yang bersih pada **Oracle Database 19c, 21c, atau 26ai** (dapat dijalankan melalui Oracle SQL Developer, SQL*Plus, atau Oracle FreeSQL).
2. **Langkah Eksekusi Berurutan:**
   * Buka berkas skrip SQL utama (`Project UAS Database Laundry KOS Nayaka & Aurel_3.sql`).
   * Jalankan blok **DDL** (pembuatan 8 tabel beserta *constraint*).
   * Kompilasi seluruh **PL/SQL Trigger** (`trg_hitung_total_order`, `trg_cek_batas_pembayaran`, `trg_order_status_log`) dan pastikan tidak ada error kompilasi (`SHOW ERRORS`).
   * Jalankan blok **Seed Data & DML** untuk mengisi data pelanggan, karyawan, layanan, promo, order, detail order, pembayaran, dan pembaruan status order #1 hingga `COMMIT`.
   * Jalankan blok **Business Queries (`BQ-01` s.d. `BQ-05`)**, pembuatan **View**, serta pembuatan **Index**.
3. **Pengujian Transaksi & Uji Negatif:**
   * **Kontrol Transaksi:** Jalankan blok `SAVEPOINT` (`sp_awal_order_1`, `sp_setelah_update_status`), `ROLLBACK TO SAVEPOINT`, dan `ROLLBACK` pada bagian akhir skrip untuk memverifikasi pemulihan data sebelum–sesudah tanpa merusak data utama.
   * **Uji Negatif (Opsional):** Hapus tanda komentar (`--`) pada bagian uji negatif untuk memverifikasi pencegahan status `DIAMBIL` sebelum lunas (`ORA-20002`) dan pembatasan kelebihan bayar (`ORA-20001`).

---

## 📁 Struktur Berkas Repositori

```text
├── Project UAS Database Laundry KOS Nayaka & Aurel_3.sql   # Skrip lengkap DDL, Trigger, Seed DML, Query, View, Index & Uji Transaksi
└── README.md                                               # Dokumentasi proyek & panduan reproduksi skema
```
````[cite: 8, 9]

> **Catatan kecil sebelum Anda mengunggah file `.sql` ke GitHub:** Pada file `Project UAS Database Laundry KOS Nayaka & Aurel_3.sql`, masih terdapat komentar santai (`-- Tambahan karena error astagafirullah`) serta definisi ulang `trg_hitung_total_order` di tengah bagian DML dan dua blok uji transaksi `SAVEPOINT` di bagian paling bawah[cite: 9]. Sebaiknya rapikan komentar dan hapus duplikasi tersebut di file `.sql`-nya agar repositori terlihat lebih profesional saat diperiksa dosen[cite: 8].
