# Analisis README: 06 - Functional Testing dengan WebTest

## 1. Ringkasan Dokumen

Dokumen ini memperkenalkan lapisan pengujian kedua dan yang sangat penting: **Functional Testing**. Berbeda dengan *Unit Testing* (Dokumen 05) yang menguji fungsi Python secara terisolasi, *Functional Testing* mensimulasikan permintaan web *end-to-end* untuk memvalidasi bahwa **seluruh tumpukan aplikasi** (termasuk *routing*, *view*, dan respons akhir) bekerja bersama dengan benar.

## 2. Analisis Arsitektur Pengujian

Perubahan paling signifikan terjadi dalam file `tutorial/tests.py` dengan penambahan *class* tes baru dan *tooling* pendukungnya.

### 🧠 1. Perbandingan Kunci: Unit Test vs. Functional Test

Dokumen ini sekarang memiliki dua jenis tes dalam satu file, yang menyoroti perbedaan fundamental dalam metodologi pengujian:

* **`TutorialViewTests` (Unit Test):**
    * **Apa yang diuji:** *Satu fungsi* (`hello_world`) secara terisolasi.
    * **Bagaimana:** Memanggil fungsi `hello_world()` secara langsung.
    * **Simulasi:** Menggunakan `pyramid.testing.DummyRequest()` (objek *mock* ringan).
    * **Validasi:** Memeriksa atribut objek Python (`response.status_code == 200`).

* **`TutorialFunctionalTests` (Functional Test - BARU):**
    * **Apa yang diuji:** *Seluruh aplikasi WSGI*, termasuk perutean.
    * **Bagaimana:** Menggunakan `self.testapp.get('/')` untuk *mensimulasikan* permintaan HTTP `GET` ke *path* `/`.
    * **Simulasi:** Menggunakan `webtest.TestApp`, yang membungkus **instansi aplikasi WSGI yang sebenarnya** (dibuat melalui `main({})`).
    * **Validasi:** Memeriksa **konten bodi respons mentah** (`b'<h1>Hello World!</h1>' in res.body`).

### 🧠 2. Alur Eksekusi Tes Fungsional

Analisis `TutorialFunctionalTests` menunjukkan alur *end-to-end*:

1.  **`setUp`:**
    * Tes ini mengimpor **pabrik aplikasi `main`** dari `tutorial/__init__.py`.
    * Ia **membuat instansi aplikasi WSGI yang sebenarnya** dengan memanggil `app = main({})`.
    * Aplikasi nyata ini kemudian dibungkus oleh `webtest.TestApp`, yang menyediakan antarmuka untuk membuat permintaan HTTP palsu ke aplikasi tersebut.
2.  **`test_hello_world`:**
    * Metode `self.testapp.get('/', status=200)` dieksekusi.
    * Secara internal, `webtest` meneruskan permintaan `GET /` ke aplikasi WSGI Pyramid.
    * Aplikasi Pyramid menerima permintaan ini, **menjalankan mekanisme *routing*-nya**, mencocokkan `/` dengan *route* `'hello'`, dan mengeksekusi *view* `hello_world`.
    * *View* mengembalikan `Response` object.
    * `webtest` menangkap respons ini dan mengembalikannya sebagai objek `res`.
    * Asersi `self.assertIn(b'<h1>Hello World!</h1>', res.body)` memverifikasi bahwa HTML yang dirender (sebagai **bytes**, yang ditunjukkan oleh `b''`) berisi *string* yang diharapkan.

### 🧠 3. Manajemen Dependensi (`setup.py`)

* `webtest` ditambahkan sebagai dependensi *development* baru di bawah `extras_require['dev']`.
* Ini adalah praktik yang konsisten untuk memisahkan *tooling* pengujian dari dependensi inti aplikasi, seperti yang terlihat pada `pytest` dan `pyramid_debugtoolbar`.

## 3. Kesimpulan Analisis

Dokumen ini secara efektif mendemonstrasikan bagaimana **menguji kontrak aplikasi dari perspektif pengguna (HTTP)**. Tidak seperti *unit test* yang hanya memvalidasi satu fungsi, *functional test* ini memvalidasi bahwa **keseluruhan sistem terintegrasi dengan benar**—bahwa *routing* dikonfigurasi, *view* terhubung, dan konten yang diharapkan benar-benar dirender ke dalam bodi respons. Ini adalah *safety net* yang jauh lebih kuat terhadap regresi.