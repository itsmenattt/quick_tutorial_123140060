# Analisis README: 03 - Konfigurasi Aplikasi via `.ini`

## 1. Ringkasan Dokumen

Dokumen ini merupakan langkah evolusi yang krusial, menyelesaikan "PR" (Pekerjaan Rumah) atau *anti-pattern* yang disorot dalam Dokumen 02.

Tujuan utamanya adalah untuk **memisahkan konfigurasi dari kode** dan memperkenalkan **alur eksekusi standar Pyramid**. Ini dicapai dengan membuang skrip eksekusi manual dan mengadopsi tiga komponen inti:
1.  **`pserve`:** *Runner* aplikasi standar Pyramid.
2.  **`development.ini`:** File konfigurasi eksternal.
3.  **`Entry Point`:** Mekanisme *plugin* di `setup.py` untuk membuat aplikasi "dapat ditemukan" oleh *tooling*.

## 2. Analisis Arsitektur dan Perubahan Kunci

Dokumen ini merombak fondasi proyek untuk beralih dari "skrip" menjadi "aplikasi yang dapat dikonfigurasi".

### 🧠 Pergeseran Konsep Kunci

* **Dekopel (Pemisahan) Konfigurasi vs. Kode:**
    * **Sebelumnya (Dokumen 01 & 02):** Pengaturan *server* (seperti `host` dan `port`) di-*hardcode* di dalam file `.py`.
    * **Sekarang:** Pengaturan ini dipindahkan ke `development.ini` di bawah bagian `[server:main]`. Kode aplikasi (`__init__.py`) tidak lagi tahu (dan tidak perlu tahu) di *port* berapa ia akan berjalan. Ini adalah pemisahan konsep yang fundamental dan sangat penting untuk skalabilitas dan *deployment*.

* **Aplikasi sebagai "Pabrik" (Factory Pattern):**
    * Blok `if __name__ == '__main__'` telah **dihilangkan** seluruhnya.
    * Sebagai gantinya, `tutorial/__init__.py` sekarang mengekspos fungsi `main(global_config, **settings)`.
    * **Analisis:** Ini adalah pergeseran paradigma. Kode tidak lagi dijalankan sebagai skrip. Sebaliknya, ia adalah *package* yang menyediakan "pabrik" (fungsi `main`). *Tooling* eksternal (`pserve`) akan **memanggil pabrik ini** untuk *meminta* instansi aplikasi WSGI.

* **Aplikasi "Dapat Ditemukan" (Discoverability) via `entry_points`:**
    * Perubahan pada `setup.py` adalah penghubung teknisnya.
    * Penambahan `entry_points = {'paste.app_factory': ...}` adalah standar *setuptools* untuk mendaftarkan *plugin*.
    * **Analisis:** Baris `'main = tutorial:main'` memberitahu ekosistem Python: "Jika ada yang meminta *entry point* 'main' dari proyek ini, arahkan mereka ke fungsi `main` di dalam *package* `tutorial`."

## 3. Analisis Alur Eksekusi Baru (via `pserve`)

Cara aplikasi dijalankan sekarang sangat berbeda dan jauh lebih baik:

1.  *Developer* menjalankan `$VENV/bin/pserve development.ini --reload`.
2.  `pserve` (alat) mem-parsing `development.ini`.
3.  Ia melihat bagian `[app:main]` dan menemukan `use = egg:tutorial`.
4.  `pserve` bertanya kepada `setuptools`: "Apa *entry point* `paste.app_factory` utama untuk *package* `tutorial`?"
5.  `setuptools` (menggunakan info dari `setup.py`) menjawab: "Itu adalah `tutorial:main`."
6.  `pserve` kemudian mengimpor *package* `tutorial` dan **memanggil fungsi `main`** yang ada di `tutorial/__init__.py`.
7.  `pserve` juga mengambil semua pengaturan di `[app:main]` (jika ada) dan meneruskannya sebagai argumen `**settings` ke fungsi `main`.
8.  Fungsi `main` di `tutorial/__init__.py` berjalan, membuat `Configurator`, menambahkan rute/tampilan, dan mengembalikan aplikasi WSGI (`config.make_wsgi_app()`).
9.  `pserve` mengambil aplikasi WSGI yang sudah jadi ini.
10. `pserve` kemudian melihat ke bagian `[server:main]`, memuat `waitress`, dan memberitahunya untuk menyajikan aplikasi WSGI tersebut menggunakan konfigurasi `listen = localhost:6543`.
11. Opsi `--reload` membuat `pserve` mengawasi perubahan file, secara otomatis me-restart server saat ada perubahan kode, yang sangat meningkatkan produktivitas *development*.

## 4. Kesimpulan Analisis

Ini adalah transisi dari proyek **yang dikelola secara manual** menjadi proyek **yang dikelola oleh *framework* dan *tooling***.

Dengan memindahkan logika *bootstrap* ke dalam fungsi `main` (pabrik) dan memindahkan konfigurasi ke file `.ini`, proyek ini sekarang sepenuhnya terdekopel, lebih mudah dikelola, dan siap untuk skenario *deployment* yang berbeda (misalnya, memiliki `production.ini` terpisah) tanpa mengubah satu baris pun kode aplikasi.