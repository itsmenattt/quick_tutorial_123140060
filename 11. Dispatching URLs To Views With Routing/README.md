# Analisis README: 11 - Dispatch URL ke View dengan Routing

## 1. Ringkasan Dokumen

Dokumen ini secara fundamental meningkatkan kemampuan aplikasi dengan memperkenalkan **rute dinamis**. Jika Dokumen 10 berfokus pada pembacaan *query string* (bagian `?key=value` dari URL), dokumen ini berfokus pada penangkapan **segmen dari path URL** itu sendiri.

Tujuannya adalah untuk beralih dari rute statis (seperti `/plain`) ke rute berbasis pola (seperti `/howdy/{first}/{last}`), yang memungkinkan URL untuk membawa data secara langsung dalam strukturnya.

## 2. Analisis Arsitektur dan Perubahan Kunci

Perubahan ini berpusat pada bagaimana *routes* didefinisikan di `tutorial/__init__.py` dan bagaimana data tersebut diakses di `tutorial/views.py`.

### 🧠 1. `tutorial/__init__.py`: Definisi Rute Dinamis

* **Perubahan Kritis:** Metode `config.add_route` telah dimodifikasi untuk menyertakan "pola pengganti" (replacement patterns) yang ditandai dengan kurung kurawal.
* **Analisis:** Baris `config.add_route('home', '/howdy/{first}/{last}')` memberi tahu Pyramid untuk mencocokkan URL seperti `/howdy/jane/doe`. Ketika sebuah kecocokan ditemukan:
    1.  Bagian `jane` akan ditangkap dan disimpan dengan kunci `first`.
    2.  Bagian `doe` akan ditangkap dan disimpan dengan kunci `last`.
* Rute-rute statis sebelumnya (`/` dan `/plain`) telah dihapus, menyederhanakan aplikasi menjadi satu *endpoint* dinamis.

### 🧠 2. `tutorial/views.py`: Mengakses Data Rute via `matchdict`

* **Perubahan Kritis:** *View* tidak lagi membaca dari `self.request.params` (yang untuk *query strings*). Sebaliknya, ia sekarang mengakses `self.request.matchdict`.
* **Analisis:** `request.matchdict` adalah *dictionary* yang secara otomatis diisi oleh *router* Pyramid dengan nilai-nilai yang ditangkap dari segmen URL dinamis.
* *Method* `home` sekarang mengambil nilai `first` dan `last` dari `matchdict` ini dan meneruskannya ke *renderer* *template*.
* *View* `plain` telah dihapus, karena fungsionalitasnya telah digantikan oleh *view* `home` yang baru dan lebih kuat.

### 🧠 3. `tutorial/home.pt`: Mengonsumsi Data Dinamis

* *Template* telah diperbarui untuk me-*render* variabel `first` dan `last` yang baru, memvalidasi bahwa data yang diambil dari path URL berhasil diteruskan melalui *view* ke *template*.

## 3. Analisis Dampak pada Pengujian

Strategi pengujian di `tutorial/tests.py` harus beradaptasi untuk menangani *path* dinamis ini, yang selanjutnya menyoroti perbedaan antara pengujian unit dan fungsional.

* **Unit Test (`TutorialViewTests`):**
    * Tes ini **tidak dapat** memanggil `inst.home()` dengan `DummyRequest` yang kosong karena kode *view* sekarang mengharapkan `request.matchdict` untuk diisi.
    * **Analisis:** Untuk menguji *view* ini secara terisolasi (tanpa menjalankan *router*), tes unit sekarang harus **mensimulasikan hasil dari *routing***. Ini dilakukan dengan mengisi `request.matchdict` secara manual sebelum memanggil *view*:
        * `request.matchdict['first'] = 'First'`
        * `request.matchdict['last'] = 'Last'`
    * Tes kemudian memvalidasi bahwa *view* mengembalikan *dictionary* Python yang berisi nilai-nilai yang disimulasikan ini.

* **Functional Test (`TutorialFunctionalTests`):**
    * **Analisis:** Tes fungsional **tidak perlu mensimulasikan apa pun**. Ia menguji keseluruhan sistem.
    * Tes ini sekarang memanggil *path* URL yang konkret dan dinamis: `self.testapp.get('/howdy/Jane/Doe', ...)`.
    * `webtest` mengirimkan permintaan ini ke aplikasi Pyramid, yang menjalankan *router*-nya, mencocokkan pola, mengisi `matchdict`, mengeksekusi *view*, me-*render* *template*, dan mengembalikan HTML akhir.
    * Asersi (`assertIn(b'Jane', res.body)`) kemudian memvalidasi bahwa konten dinamis dari URL tersebut berhasil di-*render* di dalam *body* HTML.

## 4. Kesimpulan Analisis

Dokumen ini adalah langkah penting dalam membangun aplikasi web yang nyata. Ia beralih dari penanganan *query string* sederhana ke **pemetaan URL yang kuat dan berbasis pola**.

Ini mengklarifikasi alur kerja Pyramid: *developer* mendefinisikan pola URL di `__init__.py`, dan *view* di `views.py` mengakses data yang ditangkap dari pola tersebut melalui `request.matchdict`. Ini adalah fondasi untuk membuat *endpoint* RESTful (misalnya, `/users/{id}`) dan halaman yang bersih dan dapat dibaca manusia.