# Analisis README: 10 - Penanganan Request dan Response

## 1. Ringkasan Dokumen

Dokumen ini merupakan langkah penting yang memindahkan aplikasi dari "situs statis" menjadi "layanan dinamis". Fokus utamanya adalah mendemonstrasikan bagaimana *view* berinteraksi dengan objek inti **Request** dan **Response**.

Tutorial ini secara spesifik mengajarkan dua konsep fundamental:
1.  **Membaca Data Masuk:** Menginspeksi objek `request` untuk mengambil data yang dikirim oleh pengguna (parameter kueri URL).
2.  **Mengontrol Respons Keluar:** Secara manual membuat objek `Response` untuk mengontrol alur (HTTP redirect) dan format (misalnya, `text/plain`).

## 2. Analisis Arsitektur dan Perubahan Kunci

Perubahan paling signifikan terjadi di `tutorial/views.py`, yang mengubah secara drastis cara kerja *view*.

### 🧠 1. `tutorial/views.py`: *View* sebagai Kontroler Dinamis

*Class* `TutorialViews` telah di-refaktor secara ekstensif untuk mendemonstrasikan logika penanganan permintaan.

* **Penggunaan `self.request`:** Konstruktor `__init__` (dari Dokumen 09) sekarang menjadi krusial. Objek `self.request` yang disimpan digunakan secara aktif di semua *method* untuk mengakses data.

* **Method `home` (Kontrol Alur):**
    * *View* ini tidak lagi me-*render* data. Sebaliknya, ia mengembalikan `HTTPFound(location='/plain')`.
    * **Analisis:** Ini adalah demonstrasi **kontrol alur sisi server**. Alih-alih merespons, *view* ini memerintahkan *browser* klien untuk membuat permintaan baru ke *endpoint* lain (`/plain`). Ini adalah pola umum untuk, misalnya, mem-POST formulir dan kemudian me-redirect ke halaman sukses.

* **Method `plain` (Respons Dinamis):**
    * **Membaca Input:** *View* ini secara aktif membaca *query string* menggunakan `self.request.params.get('name', 'No Name Provided')`. `request.params` adalah API **WebOb** yang dengan mudah menggabungkan parameter `GET` dan `POST` ke dalam satu koleksi.
    * **Logika Dinamis:** *View* ini mengembalikan nilai *default* ('No Name Provided') jika parameter `name` tidak ditemukan, yang menunjukkan logika bersyarat berdasarkan input.
    * **Respons Manual (Non-Template):** *View* ini **sengaja tidak menggunakan `renderer`**. Sebaliknya, ia membuat objek `Response` secara manual.
    * **Analisis:** Ini adalah poin arsitektural yang krusial. Dengan tidak menggunakan *renderer*, *developer* mendapatkan kontrol penuh atas respons HTTP. Ini penting untuk *endpoint* API yang perlu mengembalikan `text/plain`, `application/json`, atau `application/xml`, di mana *templating* HTML tidak diperlukan. *View* ini secara eksplisit mengatur `content_type` dan *body* respons.

### 🧠 2. `tutorial/__init__.py`: Pembaruan *Routing*

* *Route* `'hello'` (`/howdy`) telah diganti dengan *route* `'plain'` (`/plain`).
* **Analisis:** Ini adalah perubahan sederhana untuk mendukung *view* baru. Arsitektur "pabrik" (`main`) dan pemindaian (`config.scan`) tetap tidak berubah, membuktikan fleksibilitasnya.

## 3. Analisis Dampak pada Pengujian

Pergeseran ke logika dinamis dan respons manual ini berdampak langsung pada `tutorial/tests.py`, yang sekarang harus memvalidasi logika baru ini.

* **Unit Test (`TutorialViewTests`):**
    * **`test_home`:** Asersi diubah untuk memvalidasi bahwa *view* mengembalikan respons **HTTP 302 Found** (`self.assertEqual(response.status, '302 Found')`). Ini menguji logika *redirect*.
    * **`test_plain_without_name`:** Menjalankan *view* `plain` dengan `DummyRequest` kosong dan memvalidasi bahwa *body* berisi nilai *default* (`b'No Name Provided'`).
    * **`test_plain_with_name`:** Ini adalah tes unit yang paling canggih sejauh ini. Ia **memanipulasi *mock request*** sebelum memanggil *view* (`request.GET['name'] = 'Jane Doe'`).
    * **Analisis:** Ini menunjukkan bagaimana *unit test* dapat secara efektif memvalidasi logika *view* yang dinamis dengan mensimulasikan berbagai kondisi input (parameter ada vs. tidak ada) secara terisolasi.

* **Functional Test (`TutorialFunctionalTests`):**
    * **`test_plain_without_name`:** Memanggil *endpoint* `GET /plain` dan memverifikasi *body* respons untuk nilai *default*.
    * **`test_plain_with_name`:** Memanggil *endpoint* `GET /plain?name=Jane%20Doe` (dengan *query string* URL-encoded).
    * **Analisis:** Tes fungsional memvalidasi **keseluruhan tumpukan** secara *end-to-end*: *routing* mencocokkan `/plain`, `webtest` meneruskan *query string*, `request.params` berhasil mem-parsing-nya, *view* `plain` memprosesnya, dan *body* respons dinamis yang benar dikirim kembali.

## 4. Kesimpulan Analisis

Dokumen ini secara efektif menyelesaikan transisi dari aplikasi "Hello, World" statis menjadi aplikasi web dinamis yang fungsional.

*Developer* sekarang telah diperkenalkan pada siklus **Request-Process-Response** yang lengkap: membaca data dari `request` (didukung oleh **WebOb**), menerapkan logika bisnis, dan menghasilkan respons yang spesifik—baik itu `HTTPFound` untuk mengontrol alur, atau `Response` manual untuk mengirimkan tipe konten kustom.