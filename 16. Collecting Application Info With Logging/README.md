# Analisis README: 16 - Mengumpulkan Info Aplikasi dengan Logging

## 1. Ringkasan Dokumen

Dokumen ini secara formal memperkenalkan **logging terstruktur** ke dalam aplikasi, menggantikan penggunaan `print()` (yang terlihat di dokumen sebelumnya) dengan modul `logging` standar Python.

Tujuannya adalah untuk mendemonstrasikan bagaimana:
1.  Meng-konfigurasi *logger* untuk aplikasi (`tutorial`) di dalam file `development.ini`.
2.  Meng-instansiasi dan menggunakan *logger* tersebut di dalam kode aplikasi (`views.py`) untuk mencatat informasi *runtime*.

> **Catatan Analisis:** Dokumen ini kembali ke basis kode **Dokumen 09 (View Classes)**, bukan Dokumen 15. Ini adalah cabang tutorial yang berfokus pada penambahan logging ke aplikasi `view_class` yang lebih sederhana.

## 2. Analisis Arsitektur dan Perubahan Kunci

Perubahan ini mengilustrasikan bagaimana Pyramid mengintegrasikan infrastruktur *logging* standar Python ke dalam alur kerja konfigurasi berbasis `.ini`.

### 🧠 1. `development.ini`: Konfigurasi *Logger*

* **Perubahan Kritis:** Penambahan beberapa bagian konfigurasi *logging* standar Python (`[loggers]`, `[handlers]`, `[formatters]`, dll.) ke `development.ini`.
* **Analisis:**
    * Ini adalah perubahan paling fundamental. Konfigurasi ini dibaca oleh `pserve` saat startup dan digunakan untuk mengatur sistem *logging* di seluruh aplikasi.
    * **`[logger_tutorial]`:** Bagian ini adalah kunci. Ini mendefinisikan *logger* baru yang khusus untuk aplikasi kita.
    * **`qualname = tutorial`:** Ini menginstruksikan *logger* ini untuk menangkap setiap pesan yang berasal dari modul mana pun di dalam *package* `tutorial` (misalnya, `tutorial.views`).
    * **`level = DEBUG`:** Ini adalah pengaturan krusial. Ini mengizinkan pesan level `DEBUG` (level terendah) dari *package* `tutorial` untuk diproses. Ini penting karena *logger* `root` diatur ke `INFO`, yang jika tidak di-override, akan membuang pesan `DEBUG` kita.
    * **Pemisahan Konfigurasi:** Ini sekali lagi menunjukkan pemisahan konsep. *Level* *logging* (misalnya, `DEBUG` untuk *development* atau `INFO` untuk *production*) dapat diubah di file `.ini` tanpa menyentuh kode Python.

### 🧠 2. `tutorial/views.py`: Emisi Pesan *Log*

* **Perubahan Kritis:** Modul ini sekarang mengimpor `logging` dan membuat *logger* di tingkat modul: `log = logging.getLogger(__name__)`.
* **Analisis:**
    * Ini adalah idiom standar Python. Variabel `__name__` akan secara otomatis bernilai `tutorial.views`.
    * Ketika kode di dalam `views.py` memanggil `log.debug(...)`, pesan tersebut dikirim ke sistem *logging* dengan nama `tutorial.views`.
    * Sistem *logging*, yang dikonfigurasi oleh `.ini`, melihat bahwa `tutorial.views` cocok dengan `qualname = tutorial` dari `[logger_tutorial]`.
    * Karena *level* `[logger_tutorial]` adalah `DEBUG`, pesan tersebut diteruskan ke *handler* (`console`), dan akhirnya dicetak ke terminal.

## 3. Analisis Dampak pada Pengujian

* **Unit Test & Functional Test (`TutorialViewTests`, `TutorialFunctionalTests`):**
    * **Tidak ada perubahan.** Semua tes yang ada tetap lolos.
    * **Analisis:** Penambahan *logging* adalah operasi *non-invasif*. Itu tidak mengubah **kontrak data** dari *view* (yang divalidasi oleh *unit test*) atau **konten respons** (yang divalidasi oleh *functional test*). Ini menunjukkan bahwa *logging* dapat ditambahkan atau dihapus tanpa merusak logika bisnis inti atau tes yang ada.

## 4. Kesimpulan Analisis

Dokumen ini memformalkan praktik *logging* dalam aplikasi. Ini beralih dari `print()` (yang tidak dapat dikonfigurasi dan sulit dikelola) ke sistem *logging* terstruktur yang kuat.

Analisis ini menunjukkan bahwa Pyramid tidak menciptakan sistem *logging* sendiri, melainkan **mengadopsi dan mengintegrasikan** sistem `logging` standar Python. Ini memungkinkan *developer* untuk menggunakan *tooling* Python yang sudah dikenal dan mengelola *output* *log* (level, format, dan *handler*) secara eksternal melalui file `development.ini`.