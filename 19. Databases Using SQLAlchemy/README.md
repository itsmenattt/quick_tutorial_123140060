# Analisis README: 19 - Database Menggunakan SQLAlchemy

## 1. Ringkasan Dokumen

Ini adalah langkah arsitektural paling signifikan dalam seri ini, yang mengubah aplikasi wiki dari prototipe *in-memory* menjadi aplikasi web yang *persistent* (dapat menyimpan data).

Dokumen ini menggantikan *database* palsu (sebuah *dictionary* Python global) dengan **database SQL (SQLite)** yang dikelola oleh **SQLAlchemy ORM (Object-Relational Mapper)**. Ini adalah langkah krusial untuk membuat aplikasi "nyata" yang dapat menyimpan data secara permanen.

## 2. Analisis Arsitektur dan Perubahan Kunci

Perubahan ini menyentuh setiap lapisan aplikasi, mulai dari konfigurasi, definisi model data, logika *view*, hingga skrip *bootstrapping*.

### 🧠 1. Konfigurasi Database dan Transaksi

* **`setup.py` (Dependensi):** *File* ini sekarang menyertakan dependensi baru yang krusial:
    * `sqlalchemy`: *Library* ORM untuk berinteraksi dengan database.
    * `pyramid_tm`: *Add-on* Pyramid untuk **manajemen transaksi per-permintaan**.
    * `zope.sqlalchemy`: *Library* "perekat" yang mengintegrasikan `SQLAlchemy` dengan `pyramid_tm`.
* **`development.ini` (Konfigurasi):**
    * Sebuah `sqlalchemy.url` baru ditambahkan untuk mendefinisikan *string* koneksi database (menunjuk ke file SQLite). Ini memisahkan lokasi database dari kode.
    * `pyramid.includes = pyramid_tm` ditambahkan untuk **mengaktifkan *tween* manajemen transaksi**.
* **`tutorial/__init__.py` (Inisialisasi):**
    * Saat *startup*, *factory* `main` sekarang membaca `sqlalchemy.url` dari *settings*.
    * Ia membuat "engine" SQLAlchemy global dan **mengikatnya** ke `DBSession` dan `Base` yang diimpor dari modul `models`. Ini adalah langkah yang menghubungkan aplikasi ke database.

### 🧠 2. `tutorial/models.py`: Definisi Model Data (BARU)

Ini adalah modul baru yang mendefinisikan arsitektur data aplikasi.

* **Definisi Model ORM:** *Class* `Page` dibuat, mewarisi dari `Base` (deklaratif SQLAlchemy). *Class* ini mendefinisikan tabel `wikipages` dan kolom-kolomnya (`uid`, `title`, `body`). Ini adalah *Object-Relational Mapper*: *class* Python yang memetakan ke tabel database.
* **Manajemen Sesi:** Modul ini mendefinisikan `DBSession` (`scoped_session`) yang akan digunakan oleh seluruh aplikasi untuk berinteraksi dengan database.
* **Integrasi Transaksi:** `zope.sqlalchemy.register(DBSession)` memberi tahu `pyramid_tm` (yang diaktifkan di `.ini`) untuk secara otomatis mengelola *commit* dan *rollback* pada `DBSession` ini.

### 🧠 3. `tutorial/initialize_db.py`: Skrip *Console* (BARU)

* **Tujuan:** Ini adalah *script* utilitas yang berdiri sendiri untuk **menginisialisasi database** untuk pertama kalinya.
* **`setup.py` (Entry Point):** *Script* ini didaftarkan sebagai `console_scripts` di `setup.py`, yang membuatnya dapat dieksekusi dari *command line* sebagai `initialize_tutorial_db`.
* **Fungsionalitas:** *Script* ini memuat konfigurasi dari file `.ini`, terhubung ke database, dan memanggil `Base.metadata.create_all(engine)`. Perintah ini adalah yang **membuat tabel `wikipages`** di database SQLite. Ia juga menambahkan "Root page" pertama sebagai data awal.

### 🧠 4. `tutorial/views.py`: Refaktor Logika Persistensi

* *Dictionary* `pages` global telah **dihapus**.
* Semua logika *view* (CRUD) telah **ditulis ulang** untuk menggunakan SQLAlchemy:
    * **Membaca (List):** `pages = DBSession.query(Page).order_by(...)`
    * **Membaca (Satu):** `page = DBSession.query(Page).filter_by(uid=uid).one()`
    * **Membuat (Create):** `DBSession.add(Page(title=...))`
    * **Memperbarui (Update):** `page.title = ...` (ORM SQLAlchemy menangani `UPDATE` secara otomatis saat transaksi di-*commit*).
* **Implikasi Transaksi:** Perhatikan bahwa tidak ada `DBSession.commit()` di dalam *view*. Berkat `pyramid_tm`, jika *view* berhasil dieksekusi (tidak ada *error*), transaksi akan di-*commit* secara otomatis. Jika *view* gagal (misalnya, validasi Deform gagal), transaksi akan di-*rollback* secara otomatis.

## 3. Analisis Dampak pada Pengujian

*Database* nyata sangat memengaruhi pengujian. *Test suite* di `tutorial/tests.py` di-refaktor secara signifikan untuk mengelola *state* database.

* **`_initTestingDB` (Helper Baru):** Fungsi ini membuat **database SQLite in-memory** (`sqlite://`) khusus untuk pengujian. Ini adalah praktik terbaik: tes berjalan melawan mesin SQL nyata tetapi terisolasi, cepat, dan tidak meninggalkan file sisa.
* **`WikiViewTests` (Unit Test):**
    * `setUp` sekarang memanggil `_initTestingDB` untuk membuat database tes yang bersih untuk *setiap* tes.
    * `tearDown` memanggil `self.session.remove()` untuk membersihkan koneksi.
    * Tes unit sekarang memvalidasi logika *view* terhadap database *in-memory* ini.
* **`WikiFunctionalTests` (Functional Test):**
    * `setUp` sekarang menggunakan `get_app('development.ini')`. Ini penting karena memberi tahu tes untuk memuat aplikasi *lengkap*, termasuk koneksi ke file database `sqltutorial.sqlite` yang sebenarnya, sama seperti `pserve`.
    * Tes ini sekarang memvalidasi alur *end-to-end* terhadap database yang *persistent*.

## 4. Kesimpulan Analisis

Dokumen ini adalah langkah besar dalam profesionalisasi aplikasi. Dengan mengintegrasikan SQLAlchemy dan `pyramid_tm`, aplikasi ini sekarang memiliki lapisan persistensi yang kuat dan siap produksi.

Arsitektur ini menunjukkan pemisahan konsep yang jelas:
* **`models.py`** mendefinisikan *apa* datanya.
* **`views.py`** mendefinisikan *bagaimana* data digunakan.
* **`__init__.py`** dan **`.ini`** mengkonfigurasi *di mana* data disimpan dan *bagaimana* transaksi dikelola.
* **`initialize_db.py`** menyediakan utilitas untuk *bootstrapping* lingkungan.