# Analisis README: 18 - Form dan Validasi dengan Deform

## 1. Ringkasan Dokumen

Dokumen ini mengganti penanganan form manual (yang terlihat di Dokumen 15) dengan *library* form pihak ketiga yang canggih, **Deform**. Tujuan utamanya adalah untuk mendemonstrasikan bagaimana Pyramid berintegrasi dengan *library* eksternal untuk mengelola tugas-tugas kompleks seperti:

1.  **Definisi Skema:** Mendefinisikan struktur data form menggunakan **Colander**.
2.  **Render Form:** Menghasilkan HTML form secara otomatis dari skema.
3.  **Validasi:** Memvalidasi data yang di-*submit* berdasarkan skema.
4.  **Penanganan Error:** Me-*render* ulang form dengan pesan *error* jika validasi gagal.

> **Catatan Analisis:** Dokumen ini tampaknya mengambil basis kode dari **Dokumen 09 (View Classes)**, tetapi kemudian merombak total *routes* dan *views* untuk membuat aplikasi "Wiki" mini. Ini adalah perubahan fungsional terbesar dalam seri ini.

## 2. Analisis Arsitektur dan Perubahan Kunci

Dokumen ini memperkenalkan aplikasi multi-halaman (CRUD mini) dan mendelegasikan semua logika form ke Deform.

### 🧠 1. `setup.py`: Dependensi Baru

* `deform` ditambahkan ke `install_requires`. Ini adalah dependensi inti karena aplikasi sekarang bergantung padanya untuk fungsi-fungsi utama. Deform, pada gilirannya, membawa `colander` sebagai dependensinya sendiri.

### 🧠 2. `tutorial/__init__.py`: *Routing* dan Aset Statis

* **Routing Aplikasi:** *Routes* lama (`/` dan `/howdy`) diganti sepenuhnya dengan *routing* bergaya CRUD untuk wiki: `wiki_view` (`/`), `wikipage_add` (`/add`), `wikipage_view` (`/{uid}`), dan `wikipage_edit` (`/{uid}/edit`).
* **Aset Statis Deform:** Baris `config.add_static_view('deform_static', 'deform:static/')` ditambahkan.
* **Analisis:** Ini adalah contoh lain dari penanganan aset statis (seperti Dokumen 13), tetapi kali ini untuk *package* **pihak ketiga**. Ini memberi tahu Pyramid untuk menyajikan file CSS dan JS yang *dibutuhkan oleh Deform* (yang berada di dalam *package* `deform`) di bawah URL `/deform_static/`.

### 🧠 3. `tutorial/views.py`: Logika Form yang Didelegasikan

Ini adalah inti dari tutorial. *Class* `TutorialViews` lama dibuang dan diganti dengan `WikiViews`.

* **`pages` (Database Palsu):** Sebuah *dictionary* global digunakan sebagai database *in-memory* sederhana untuk menyimpan halaman-halaman wiki.
* **`WikiPage` (Skema Colander):**
    * Ini adalah *class* yang mendefinisikan **skema data** untuk form. Ia mendeklarasikan bahwa form tersebut harus memiliki *field* `title` (String) dan `body` (String).
    * `widget=deform.widget.RichTextWidget()`: Ini menunjukkan kekuatan Deform. Hanya dengan satu baris, *field* `body` diinstruksikan untuk di-*render* sebagai editor teks kaya (WYSIWYG), bukan sebagai `<textarea>` biasa.
* **`WikiViews` (View Class):**
    * **`wiki_form` (@property):** *Method* ini bertindak sebagai *factory* untuk objek form Deform, mengikat skema `WikiPage` ke `deform.Form`.
    * **`reqts` (@property):** *Helper* ini memanggil `self.wiki_form.get_widget_resources()` untuk mendapatkan daftar aset CSS/JS yang *diperlukan* oleh *widget* form (terutama untuk `RichTextWidget`).
    * **`wikipage_add` & `wikipage_edit` (Logika Form):** Kedua *method* ini mengimplementasikan **pola pemrosesan form standar**:
        1.  **Jika `GET`:** Panggil `form.render()` untuk menghasilkan HTML form yang kosong (atau diisi dengan data yang ada, seperti dalam `wikipage_edit`).
        2.  **Jika `POST` (tombol 'submit' ditekan):**
            a.  Tangkap data dari `self.request.POST.items()`.
            b.  Panggil `form.validate(controls)` untuk memvalidasi data berdasarkan skema `WikiPage`.
            c.  **Jika Gagal (Blok `try...except`):** Tangkap `deform.ValidationFailure`. *Render* ulang form menggunakan `e.render()`, yang secara otomatis akan menampilkan form dengan data yang diisi sebelumnya dan pesan *error* validasi.
            d.  **Jika Berhasil:** Lakukan logika bisnis (menyimpan ke *database* palsu `pages`), lalu lakukan **redirect** (`HTTPFound`) ke halaman *view* untuk mencegah pengiriman ulang form ganda.

### 🧠 4. `tutorial/wikipage_addedit.pt` (Template Form):

* *Template* ini tidak lagi berisi HTML untuk *field* form.
* **Injeksi Aset:** Ia secara dinamis memuat semua CSS/JS yang diperlukan oleh Deform dengan me-*loop* melalui `${view.reqts['css']}` dan `${view.reqts['js']}`.
* **Render Form:** Seluruh form di-*render* hanya dengan satu baris: `${structure: form}`. Deform menangani pembuatan semua label, *input*, *widget*, dan pesan *error*.

## 3. Kesimpulan Analisis

Dokumen ini mendemonstrasikan bagaimana filosofi "agnostik" Pyramid memungkinkan integrasi yang mulus dengan *library* pihak ketiga yang kuat seperti Deform.

Dengan mendefinisikan **skema data (`Colander`)**, *developer* mendapatkan fungsionalitas rendering dan validasi form yang kompleks hampir "secara gratis". *View* di `views.py` bertindak sebagai "kontroler" yang mengelola alur *Get-Validate-Post/Redirect*, mendelegasikan semua detail rendering HTML dan validasi *error* ke Deform. Ini adalah pola arsitektur yang sangat bersih dan dapat diskalakan untuk menangani form.