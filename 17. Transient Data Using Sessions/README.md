# Analisis README: 17 - Data Transien Menggunakan Session

## 1. Ringkasan Dokumen

Dokumen ini memperkenalkan **manajemen *state*** ke dalam aplikasi. Tujuannya adalah untuk mendemonstrasikan cara menyimpan data di antara beberapa permintaan (request) dari pengguna yang sama, sebuah konsep yang dikenal sebagai **session**.

Tutorial ini mengimplementasikan *session* menggunakan `SignedCookieSessionFactory` bawaan Pyramid, yang menyimpan data *session* dalam *cookie* yang ditandatangani secara kriptografis di sisi klien. Fungsionalitas ini didemonstrasikan dengan membuat penghitung (counter) jumlah *view* yang akan bertambah setiap kali halaman dimuat ulang.

> **Catatan Analisis:** Dokumen ini kembali mengambil basis kode dari **Dokumen 09 (View Classes)**, yang menunjukkan bahwa tutorial ini memiliki beberapa "cabang" yang independen untuk mengajarkan konsep-konsep yang berbeda.

## 2. Analisis Arsitektur dan Perubahan Kunci

Perubahan arsitektur utama adalah **aktivasi *session factory*** di level konfigurasi, yang kemudian memungkinkan **penggunaan objek `request.session`** di dalam *view*.

### 🧠 1. `tutorial/__init__.py`: Konfigurasi *Session Factory*

* **Perubahan Kritis:** Logika *bootstrap* di `main` telah dimodifikasi secara signifikan.
* **Analisis:**
    1.  **Impor:** `SignedCookieSessionFactory` diimpor dari `pyramid.session`.
    2.  **Inisialisasi *Factory*:** Sebuah instansi *factory* dibuat (`my_session_factory = ...`) dan diberikan sebuah *secret key* (kunci rahasia: `'itsaseekreet'`). Kunci ini **sangat penting** dan digunakan untuk menandatangani *cookie* secara kriptografis, mencegah perusakan data (*tampering*) oleh pengguna.
    3.  **Injeksi Konfigurasi:** Instansi *factory* ini kemudian diinjeksikan ke dalam `Configurator` saat dibuat (`session_factory=my_session_factory`).
* **Hasil:** Dengan mengkonfigurasi *session factory* ini, Pyramid secara otomatis menambahkan objek `session` ke setiap objek `request` yang masuk.

### 🧠 2. `tutorial/views.py`: Penggunaan *Session*

* **Perubahan Kritis:** Sebuah *method* `@property` baru bernama `counter` ditambahkan ke `TutorialViews`.
* **Analisis:**
    * **Akses ke *Session*:** *Method* ini mengakses `self.request.session` (yang di-*inject* oleh `__init__`).
    * **Logika *Stateful*:** *Method* ini menerapkan logika *stateful* klasik. Ia memeriksa apakah kunci `counter` *sudah ada* di dalam *session*.
        * Jika ya, ia menambah nilainya (`+= 1`).
        * Jika tidak (kunjungan pertama), ia menginisialisasinya ke `1`.
    * **Enkapsulasi:** Dengan menempatkan logika ini di dalam `@property`, *view* `home` dan `hello` tidak perlu tahu tentang *session*. *Template* mereka dapat dengan mudah memanggil `${view.counter}` untuk mendapatkan nilai saat ini sekaligus memicu pembaruan nilai tersebut.

### 🧠 3. `tutorial/home.pt`: Presentasi Data *Session*

* *Template* diperbarui untuk menampilkan nilai *counter* dengan memanggil properti *view* yang baru: `<p>Count: ${view.counter}</p>`.

## 3. Analisis Dampak pada Pengujian

* **Unit Test & Functional Test (`TutorialViewTests`, `TutorialFunctionalTests`):**
    * **Tidak Ada Perubahan Tes:** Dokumen ini mencatat bahwa tes yang ada (dari DokDkumen 09) masih lolos tanpa modifikasi.
    * **Analisis:** Ini adalah poin yang sangat penting. Tes yang ada lolos karena **kontrak yang ada tidak rusak**. *Method* `home` dan `hello` masih mengembalikan *dictionary* yang sama (`{'name': '...'}`) seperti sebelumnya. Fungsionalitas *session* ditambahkan melalui *property* baru (`counter`) yang tidak dipanggil oleh tes unit, dan tes fungsional tidak memiliki asersi untuk memeriksa *string* "Count:" yang baru. Ini menunjukkan bagaimana fungsionalitas dapat ditambahkan ke *view class* tanpa merusak tes yang ada untuk *method* lain.

## 4. Kesimpulan Analisis

Dokumen ini mendemonstrasikan fondasi dari aplikasi web yang interaktif: **kemampuan untuk mengingat data antar-permintaan**.

Analisis ini menunjukkan arsitektur *pluggable* Pyramid yang elegan untuk *session*:
1.  **Konfigurasi:** Sebuah *session factory* (dalam hal ini, berbasis *cookie*) dikonfigurasi secara terpusat di `__init__.py`.
2.  **Akses:** *Framework* secara otomatis membuat data *session* tersedia melalui `request.session`.
3.  **Penggunaan:** *View* dapat memperlakukan `request.session` seperti *dictionary* Python standar untuk menyimpan data transien.

Ini adalah pergeseran dari aplikasi yang murni *stateless* (tidak menyimpan status) menjadi aplikasi *stateful* (menyimpan status).