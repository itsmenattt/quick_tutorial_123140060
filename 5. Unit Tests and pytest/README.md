# Analisis README: 05 - Unit Tests dan pytest

## 1. Ringkasan Dokumen

Dokumen ini mengintroduksi **unit testing** ke dalam proyek. Tujuannya adalah untuk memvalidasi logika komponen aplikasi (khususnya *view callables*) secara terisolasi. Ini adalah langkah penting untuk memastikan kualitas kode dan mencegah regresi, sekaligus menunjukkan alur kerja *development* yang lebih efisien daripada me-*refresh* *browser* secara manual.

---

## 2. Analisis Infrastruktur dan Dependensi

Perubahan infrastruktur utama adalah penambahan *tooling* untuk pengujian:

* **Manajemen Dependensi (`setup.py`):** `pytest` ditambahkan sebagai dependensi *development*. Ini melanjutkan praktik baik dari dokumen sebelumnya dengan memisahkan *tooling* pengujian dari dependensi produksi (`install_requires`) menggunakan `extras_require['dev']`.
* **Test Runner (`pytest`):** Proyek ini sekarang memiliki *runner* tes formal. Perintah `pytest` digunakan untuk menemukan dan menjalankan tes secara otomatis.
* **Test Module (`tutorial/tests.py`):** Sebuah file baru dibuat untuk menampung *test suite*, sesuai dengan konvensi penemuan tes standar Python.

---

## 3. Analisis Teknis: Pola Unit Test

Analisis `tutorial/tests.py` mengungkapkan pola pengujian unit yang fundamental untuk Pyramid:

* **Pemisahan (Isolation):** Tes ini **tidak menjalankan server web** atau membuat permintaan HTTP. Ini adalah perbedaan kunci dari *functional testing*. *View* diuji sebagai fungsi Python biasa.
* **Simulasi (Mocking):** Karena *view* (`hello_world`) memerlukan argumen `request`, tes ini menggunakan `pyramid.testing.DummyRequest()` untuk membuat objek *request* palsu yang ringan. Ini adalah *test double* yang memenuhi kontrak API minimal.
* **Eksekusi Langsung:** *View* dieksekusi secara langsung (`hello_world(request)`).
* **Validasi:** Tes kemudian secara langsung memeriksa atribut dari objek `Response` yang dikembalikan (misalnya, `response.status_code`) menggunakan *assertions* dari *framework* `unittest`.

---

## 4. Peran `pyramid.testing`

Pustaka `pyramid.testing` adalah komponen kunci untuk pengujian Pyramid:

* **`DummyRequest`:** Menyediakan objek minimalis yang berperilaku seperti *request* sungguhan untuk *view* sederhana.
* **`testing.setUp` / `tearDown`:** Dokumen ini secara eksplisit mencatat bahwa *helper* ini (yang membuat *mock* `Configurator`) tidak esensial untuk *unit test* sederhana ini. Mereka baru diperlukan untuk *integration test* yang lebih kompleks—misalnya, jika *view* Anda bergantung pada komponen lain yang terdaftar dalam konfigurasi (seperti *renderer* atau *permission*).

---

## 5. Kesimpulan Analisis

Dokumen ini secara efektif memisahkan **pengujian logika bisnis** dari **pengujian infrastruktur aplikasi**. Tes di `tutorial/tests.py` hanya memvalidasi logika `hello_world` dan tidak peduli tentang *routing*, *server*, atau *middleware* (seperti `debugtoolbar`). Ini mendemonstrasikan bagaimana membangun *safety net* yang cepat dan efisien untuk memverifikasi "unit" kode individual, yang merupakan praktik rekayasa perangkat lunak yang fundamental.