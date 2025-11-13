# Analisis README: 07 - Penanganan Web Dasar dengan Views

## 1. Ringkasan Dokumen

Dokumen ini menandai refaktor arsitektur besar pertama dalam seri ini. Tujuan utamanya adalah untuk **mendekopel (memisahkan) logika *view* dari logika *bootstrap* aplikasi**.

Ini dicapai dengan memindahkan *view callable* (fungsi yang menangani permintaan) keluar dari `tutorial/__init__.py` ke dalam modul khusus `tutorial/views.py`. Dokumen ini juga memperkenalkan metode **konfigurasi deklaratif** (`@view_config`) sebagai alternatif dari metode **konfigurasi imperatif** (`config.add_view`) yang digunakan sebelumnya.

## 2. Analisis Arsitektur dan Perubahan Kunci

Perubahan ini sangat penting untuk skalabilitas dan keterbacaan proyek.

### 🧠 1. `tutorial/__init__.py`: Refaktor menjadi "Pabrik" Murni

* Logika *view* (fungsi `hello_world`) telah **dihapus** sepenuhnya dari file ini.
* Pendaftaran *view* secara imperatif (`config.add_view(...)`) juga telah **dihapus**.
* **Peran Baru:** `__init__.py` sekarang bertindak murni sebagai "pabrik" aplikasi. Tanggung jawabnya kini adalah:
    1.  Membuat `Configurator`.
    2.  Mendefinisikan *routes* secara terpusat (misalnya, `config.add_route('home', '/')`).
    3.  **Menjalankan pemindaian (`config.scan('.views')`)** untuk menemukan dan menghubungkan *view* secara otomatis.

### 🧠 2. `tutorial/views.py`: Modul View Khusus (BARU)

* Ini adalah file baru yang sekarang menampung semua *view callable* (misalnya, `home` dan `hello` yang baru).
* **Ko-lokasi (Co-location):** Logika *view* (fungsi) dan konfigurasinya (dekorator) sekarang berada di satu tempat. Ini adalah peningkatan besar untuk pemeliharaan.

### 🧠 3. Konfigurasi Deklaratif (`@view_config`) vs. Imperatif

* **Imperatif (Lama):** Dalam `__init__.py`, kita secara manual *memberi tahu* `config` untuk mendaftarkan *view*: `config.add_view(hello_world, route_name='hello')`.
* **Deklaratif (Baru):** Dalam `views.py`, kita *menandai* fungsi `home` dengan dekorator `@view_config(route_name='home')`.
* **Analisis:** Dekorator `@view_config` tidak mendaftarkan *view* itu sendiri. Ia hanya **melampirkan metadata** ke fungsi tersebut. Ketika `config.scan('.views')` dieksekusi di `__init__.py`, *scanner* Pyramid akan memeriksa modul `views.py`, menemukan semua fungsi dengan dekorator `@view_config`, dan kemudian secara internal menjalankan `config.add_view` atas nama kita. Ini adalah pola yang jauh lebih bersih dan dapat diskalakan.

### 🧠 4. Pembaruan Logika Aplikasi dan Pengujian

* **Logika:** Aplikasi diperluas dari satu *view* menjadi dua (`home` di `/` dan `hello` di `/howdy`), yang saling tertaut.
* **Pengujian:** `tutorial/tests.py` diperbarui secara signifikan untuk mencerminkan perubahan ini:
    * **Unit Test (`TutorialViewTests`):** Sekarang mengimpor *view* dari `.views` dan menguji kedua fungsi (`test_home` dan `test_hello`) secara terpisah. Tes ini juga diperluas untuk memeriksa konten *body* HTML (`assertIn(b'Visit', ...)`).
    * **Functional Test (`TutorialFunctionalTests`):** Sekarang menguji kedua *endpoint* (`/` dan `/howdy`) untuk memvalidasi bahwa *routing* *end-to-end* dan pemetaan *view* berfungsi untuk kedua *route* tersebut.

## 3. Kesimpulan Analisis

Refaktor ini adalah langkah kunci untuk membangun aplikasi yang "benar". Dengan memisahkan *view* ke dalam modulnya sendiri dan menggunakan `config.scan`, proyek ini sekarang memiliki **struktur yang dapat diskalakan**.

*Developer* sekarang dapat menambahkan *view* baru di `views.py` (atau bahkan file *view* lainnya) hanya dengan menambahkan fungsi dan dekorator, tanpa pernah menyentuh file `__init__.py` lagi. Ini adalah perwujudan dari filosofi Pyramid tentang **pemisahan konsep** dan **konfigurasi yang dapat diperluas**.