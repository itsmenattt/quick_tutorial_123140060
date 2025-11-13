# Analisis README: 02 - Aplikasi sebagai Python Package

## 1. Ringkasan Dokumen

Dokumen ini adalah langkah evolusi dari Dokumen 01. Tujuan utamanya bukanlah untuk mengubah logika aplikasi, melainkan untuk **mengemas ulang** aplikasi file-tunggal tersebut ke dalam **struktur proyek Python standar** yang dapat didistribusikan dan dikelola.

Ini adalah transisi dari "skrip" menjadi "proyek" yang dapat diinstal.

## 2. Analisis Arsitektur dan Struktur

Perubahan arsitektural adalah inti dari dokumen ini. Aplikasi `app.py` (yang isinya tidak berubah) kini dibungkus dalam struktur *packaging* Python.

### 🧠 Pergeseran Konsep Kunci

* **Proyek vs. Package:** Dokumen ini memperkenalkan dua konsep yang berbeda:
    * **Proyek:** Direktori `package` (direktori *root*) yang berisi file `setup.py` untuk mengelola metadata dan dependensi proyek.
    * **Package:** Direktori `tutorial` yang berisi file `__init__.py` dan kode sumber aplikasi (`app.py`).

* **Manajemen Dependensi Eksplisit:**
    * Pengenalan `setup.py` adalah perubahan paling kritis. File ini secara formal **mendeklarasikan dependensi proyek** (`pyramid` dan `waitress`) melalui parameter `install_requires`.
    * Ini adalah peningkatan besar dari Dokumen 01, di mana dependensi hanya diasumsikan *telah terinstal* di lingkungan. Sekarang, dependensi dikelola oleh proyek itu sendiri.

* **Inisialisasi Package:**
    * Penambahan file `tutorial/__init__.py` (meskipun kosong) adalah mekanisme standar Python untuk menandai direktori `tutorial` sebagai *Python package* yang dapat diimpor.

### ⚙️ Analisis Proses Development

* **Instalasi "Editable" (`pip install -e .`):**
    * Perintah ini adalah kunci dari alur kerja *development*. Perintah ini mendaftarkan proyek `tutorial` ke dalam *virtual environment* Python.
    * Mode `-e` (editable) berarti Python akan menjalankan kode langsung dari direktori sumber. Ini memungkinkan *developer* untuk membuat perubahan pada file `tutorial/app.py` dan melihat hasilnya secara instan tanpa perlu menginstal ulang *package* setiap saat.

## 3. Analisis Eksekusi dan Observasi

* **Logika Aplikasi Tetap Sama:** Logika di dalam `tutorial/app.py` **identik** dengan Dokumen 01. Hal ini secara efektif menunjukkan bahwa logika aplikasi yang baik dapat **didekopel** (dipisahkan) dari bagaimana ia distrukturkan atau dikemas.

* **Observasi Kritis (Anti-Pattern):**
    * Dokumen ini dengan jujur mengakui bahwa metode eksekusi saat ini (`python tutorial/app.py`) adalah praktik yang buruk (*anti-pattern*) untuk menjalankan modul di dalam sebuah *package*.
    * **Analisis:** Ini adalah pengakuan penting. Ini menyiratkan bahwa meskipun `setup.py` telah diperkenalkan, proyek ini belum memanfaatkan mekanisme *entry point* yang seharusnya. Ini adalah "langkah perantara" yang sengaja dibuat untuk tujuan tutorial, yang mengindikasikan bahwa cara yang lebih baik untuk menjalankan server akan diperkenalkan di dokumen selanjutnya.

## 4. Kesimpulan Analisis

Dokumen ini berhasil menunjukkan langkah pertama dalam **profesionalisasi proyek Python**. Ia memindahkan kode dari skrip yang terisolasi menjadi *package* yang terkelola dependensinya dan terintegrasi dengan lingkungan *development*, sambil tetap mempertahankan logika aplikasi inti yang sama.