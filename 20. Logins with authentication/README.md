# Analisis README: 20 - Login dengan Autentikasi

## 1. Ringkasan Dokumen

Dokumen ini menambahkan lapisan fundamental keamanan ke aplikasi: **Autentikasi** (Authentication). Fokusnya adalah pada proses mengidentifikasi siapa pengguna dan mengelola *state* "login" mereka.

Tujuan utamanya adalah untuk mendemonstrasikan bagaimana:
1.  Mengkonfigurasi "kebijakan keamanan" (*security policy*) yang *pluggable* di Pyramid.
2.  Membuat *view* `login` dan `logout` yang fungsional.
3.  Menggunakan `bcrypt` untuk *hashing* *password* (praktik terbaik keamanan).
4.  Membuat bagian lain dari aplikasi (misalnya, *template*) "sadar" akan status *login* pengguna.

> **Catatan Analisis:** Dokumen ini kembali mengambil basis kode dari **Dokumen 09 (View Classes)**, bukan dari cabang database atau form.

## 2. Analisis Arsitektur: Kebijakan Keamanan (Security Policy)

Perubahan arsitektural terbesar adalah pengenalan infrastruktur keamanan yang eksplisit.

### 🧠 1. `tutorial/security.py` (Modul Baru)

* Ini adalah komponen inti baru yang **mendefinisikan kebijakan autentikasi**.
* **Penyimpanan Pengguna:** Sebuah *dictionary* global `USERS` bertindak sebagai *database* pengguna palsu. Yang terpenting, *password* **tidak** disimpan sebagai teks biasa, melainkan sebagai *hash* yang aman menggunakan `bcrypt` (dihasilkan oleh *helper* `hash_password`).
* **`SecurityPolicy` (Class):** Ini adalah inti dari logika.
    * Ia diinisialisasi dengan `AuthTktCookieHelper` bawaan Pyramid, yang merupakan implementasi untuk mengelola status *login* melalui *cookie* yang ditandatangani secara kriptografis.
    * Ia mengimplementasikan *method* yang diperlukan oleh *interface* keamanan Pyramid:
        * `identity`: Memeriksa *cookie* yang masuk, memverifikasinya, dan mengembalikan informasi pengguna jika valid.
        * `authenticated_userid`: *Helper* yang mengekstrak ID pengguna dari `identity`.
        * `remember`: Menghasilkan *header* HTTP (`Set-Cookie`) untuk **memulai *session* *login*** pengguna.
        * `forget`: Menghasilkan *header* HTTP (`Set-Cookie`) untuk **menghapus *session* *login*** pengguna.

### 🧠 2. Konfigurasi (`setup.py`, `.ini`, `__init__.py`)

* **`setup.py`:** Menambahkan `bcrypt` sebagai dependensi inti baru untuk penanganan *password* yang aman.
* **`development.ini`:** Menambahkan satu baris kunci: `tutorial.secret = 98zd`. Ini adalah kunci rahasia yang digunakan oleh `AuthTktCookieHelper` untuk menandatangani *cookie*. Memisahkannya ke `.ini` adalah praktik yang baik.
* **`tutorial/__init__.py`:**
    * Mengimpor `SecurityPolicy`.
    * Membaca `tutorial.secret` dari *settings*.
    * Menginisialisasi kebijakan (`SecurityPolicy(secret=...)`).
    * **Aktivasi Kritis:** Mendaftarkan kebijakan ini ke aplikasi menggunakan `config.set_security_policy(...)`. Mulai saat ini, setiap permintaan akan diproses melalui kebijakan ini.
    * Menambahkan *route* baru untuk `/login` dan `/logout`.

## 3. Analisis Alur Kerja Tampilan (View Workflow)

Logika *view* di `tutorial/views.py` diperbarui secara signifikan untuk *menggunakan* kebijakan keamanan.

* **`TutorialViews.__init__`:** Konstruktor *class* sekarang secara otomatis memeriksa status *login* pengguna pada *setiap* permintaan dengan memanggil `request.authenticated_userid`. Hasilnya (nama pengguna atau `None`) disimpan di `self.logged_in`.
* **`login` (View Baru):** Ini adalah *view* yang kompleks yang menangani logika *login* (pola *self-posting form*).
    * **Jika `GET`:** Hanya me-*render* *template* `login.pt` (form login).
    * **Jika `POST`:**
        1.  Mengekstrak `login` dan `password` dari form.
        2.  Memvalidasi kredensial menggunakan `check_password` (membandingkan *hash* `bcrypt`).
        3.  **Jika Gagal:** Mengatur pesan *error* dan me-*render* ulang form `login.pt`.
        4.  **Jika Berhasil:** Memanggil `remember(request, login)`. Ini memberi tahu kebijakan keamanan untuk menghasilkan *header* *cookie* *login*.
        5.  Melakukan **redirect** (`HTTPFound`) kembali ke halaman yang sebelumnya coba diakses pengguna (`came_from`), sambil melampirkan *header* *login* yang baru.
* **`logout` (View Baru):** *View* ini jauh lebih sederhana.
    1.  Memanggil `forget(request)` untuk mendapatkan *header* *cookie* *logout*.
    2.  Melakukan **redirect** (`HTTPFound`) ke halaman utama, sambil melampirkan *header* *logout*.
* **`home.pt` (Template yang Diperbarui):** *Template* ini sekarang "sadar-autentikasi". Ia menggunakan `tal:condition="view.logged_in is None"` untuk menampilkan tautan "Log In" atau "Logout" secara kondisional.

## 4. Kesimpulan Analisis

Dokumen ini secara efektif membangun sistem **autentikasi** yang lengkap dari awal. Ini menunjukkan filosofi Pyramid: *framework* menyediakan "kaitan" (`config.set_security_policy`) dan *tools* (`AuthTktCookieHelper`), tetapi *developer*-lah yang mendefinisikan *logika* kebijakan (bagaimana memuat pengguna dan memvalidasi *password*).

Dengan memisahkan **definisi kebijakan** (`security.py`) dari **eksekusi kebijakan** (`views.py`), aplikasi ini mendapatkan sistem keamanan yang bersih, dapat diuji, dan kuat.