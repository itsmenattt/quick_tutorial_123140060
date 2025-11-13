# Analisis README: 09 - Mengorganisasi *View* dengan *View Classes*

## 1. Ringkasan Dokumen

Dokumen ini mengenalkan pola refaktor arsitektur baru untuk organisasi kode: **View Classes**. Tujuannya adalah untuk mengelompokkan *view callable* yang terkait secara logis ke dalam satu *class*, alih-alih menyimpannya sebagai fungsi yang berdiri sendiri di `tutorial/views.py`.

Perubahan ini meningkatkan **keterbacaan** dan **pemeliharaan** dengan memungkinkan *developer* untuk berbagi logika, *state*, atau konfigurasi *default* di antara beberapa *view*.

## 2. Analisis Arsitektur dan Perubahan Kunci

Perubahan inti terjadi secara eksklusif di `tutorial/views.py`, dengan dampak kecil namun penting pada `tutorial/tests.py`.

### 🧠 1. Refaktor `tutorial/views.py`: Fungsi menjadi *Class*

* **Sebelumnya:** `views.py` berisi dua fungsi terpisah (`home` dan `hello`).
* **Sekarang:** `views.py` berisi satu *class*, `TutorialViews`.
    * Fungsi-fungsi tersebut telah diubah menjadi *method* di dalam *class* ini (misalnya, `def home(self)` dan `def hello(self)`).
    * Sebuah `__init__(self, request)` telah ditambahkan. Ini adalah kontrak standar untuk *view class* di Pyramid. Ketika Pyramid menginstansiasi *class* ini untuk menangani permintaan, ia akan secara otomatis memasukkan (`inject`) objek `request` yang sedang aktif. *Class* kemudian menyimpannya sebagai `self.request` untuk digunakan oleh *method* lain.

### 🧠 2. Konfigurasi Terpusat dengan `@view_defaults`

* **Sebelumnya:** Setiap *view* (fungsi) memiliki dekorator `@view_config` sendiri yang menduplikasi konfigurasi:
    * `@view_config(route_name='home', renderer='home.pt')`
    * `@view_config(route_name='hello', renderer='home.pt')`
* **Sekarang:** Konfigurasi yang sama (`renderer='home.pt'`) ditarik ke atas ke tingkat *class* menggunakan dekorator `@view_defaults(renderer='home.pt')`.
* **Analisis:**
    * Ini adalah contoh **Prinsip DRY (Don't Repeat Yourself)**.
    * `@view_defaults` menetapkan parameter *default* untuk semua dekorator `@view_config` di dalam *class* tersebut.
    * Dekorator `@view_config` pada setiap *method* sekarang hanya perlu menentukan apa yang unik baginya (yaitu, `route_name='home'`). Ini membuat konfigurasi *view* jauh lebih bersih dan lebih mudah dikelola.

### 🧠 3. Cara Kerja *Scanning*

* **Tidak ada perubahan** di `tutorial/__init__.py`. `config.scan('.views')` tetap sama.
* **Analisis:** *Scanner* Pyramid cukup pintar untuk mendeteksi `@view_config` pada *method* di dalam *class*. Ia secara otomatis memahami bahwa ia perlu mendaftarkan *method* *class* (bukan fungsi sederhana) sebagai *view callable*.

## 3. Analisis Dampak pada Pengujian

* **Functional Test (`TutorialFunctionalTests`):**
    * **Tidak ada perubahan.** Tes ini sama sekali tidak terpengaruh.
    * **Analisis:** Ini adalah poin penting. Karena *functional test* berinteraksi dengan aplikasi melalui HTTP (via `webtest`), ia tidak peduli *bagaimana* *view* diimplementasikan (sebagai fungsi atau *class*). Selama *endpoint* `/` dan `/howdy` mengembalikan HTML yang diharapkan, tes ini lolos. Ini menunjukkan keunggulan pengujian *end-to-end* yang terdekopel.

* **Unit Test (`TutorialViewTests`):**
    * **Perubahan Diperlukan.** Tes ini gagal karena tidak bisa lagi memanggil `home(request)` secara langsung.
    * **Alur Tes Baru:**
        1.  Impor `TutorialViews` (bukan `home` atau `hello`).
        2.  Buat instansi *class* secara manual, dengan meneruskan `DummyRequest`: `inst = TutorialViews(request)`.
        3.  Panggil *method* pada instansi tersebut: `response = inst.home()`.
    * **Analisis:** *Unit test* secara inheren terikat erat dengan implementasi kode. Ketika kode di-refaktor dari fungsi menjadi *class*, tes unit yang memvalidasinya juga harus diperbarui untuk mencerminkan perubahan struktur tersebut.

## 4. Kesimpulan Analisis

Dokumen ini mendemonstrasikan langkah logis dalam skalabilitas proyek. Dengan beralih ke *View Classes*, proyek ini mendapatkan pola **Object-Oriented** untuk mengelompokkan *view* yang terkait.

Manfaat utamanya adalah **pengorganisasian kode** dan **konfigurasi terpusat** melalui `@view_defaults`, yang mengurangi duplikasi dan mempermudah pengelolaan *view* yang memiliki konfigurasi bersama (seperti *renderer* yang sama, *permission* yang sama, dll.).