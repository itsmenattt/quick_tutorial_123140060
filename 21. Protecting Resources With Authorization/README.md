# Analisis README: 21 - Melindungi Sumber Daya dengan Otorisasi

## 1. Ringkasan Dokumen

Dokumen ini adalah bagian kedua dan terakhir dari implementasi keamanan. Jika Dokumen 20 berfokus pada **Autentikasi** (Authentication - *Siapa Anda?*), dokumen ini berfokus pada **Otorisasi** (Authorization - *Apa yang boleh Anda lakukan?*).

Tujuannya adalah untuk mendemonstrasikan bagaimana Pyramid menggunakan **Access Control Lists (ACL)** untuk melindungi *view* tertentu. Dalam contoh ini, *view* `hello` (`/howdy`) akan diamankan sehingga hanya pengguna yang diautentikasi dengan izin "edit" yang dapat mengaksesnya.

## 2. Analisis Arsitektur: Kebijakan Otorisasi (ACL)

Perubahan ini mengaktifkan *framework* otorisasi Pyramid dengan menghubungkan *permission* (izin) ke *resources* (sumber daya) dan *views*.

### 🧠 1. `tutorial/resources.py` (Modul Baru)

* **Tujuan:** Modul ini mendefinisikan "Sumber Daya" (Resources) aplikasi dan ACL yang terkait dengannya.
* **`Root` (Resource Class):**
    * Ini adalah *class* yang akan mewakili *node* akar (root) dari pohon sumber daya aplikasi.
    * **`__acl__` (Atribut Kritis):** Ini adalah **Access Control List** (Daftar Kontrol Akses). Ini adalah inti dari logika otorisasi.
    * **Analisis ACL:**
        * `(Allow, Everyone, 'view')`: Pernyataan ini mengizinkan **siapa saja** (termasuk pengguna anonim) untuk memiliki izin `'view'`.
        * `(Allow, 'group:editors', 'edit')`: Pernyataan ini mengizinkan pengguna yang termasuk dalam grup `'group:editors'` untuk memiliki izin `'edit'`.
* **Analisis:** ACL ini mendefinisikan *kebijakan* untuk sumber daya `Root`. Ia tidak tahu apa-apa tentang *view* atau *routes*. Ia hanya menyatakan "pada sumber daya ini, inilah izin-izin yang ada".

### 🧠 2. `tutorial/security.py`: Menghubungkan Pengguna ke Grup

* **Perubahan Kritis:** *Dictionary* `GROUPS` baru ditambahkan, dan *method* `effective_principals` serta `permits` diimplementasikan di `SecurityPolicy`.
* **`GROUPS = {'editor': ['group:editors']}`:**
    * **Analisis:** Ini adalah pemetaan krusial. Ini menghubungkan *userid* (`'editor'`) ke *principal* (identitas keamanan) dari `'group:editors'`.
* **`effective_principals(self, request)`:**
    * **Tujuan:** *Method* ini dipanggil oleh Pyramid pada setiap permintaan untuk menentukan *semua* principal keamanan yang dimiliki pengguna saat ini.
    * **Logika:** Ia *selalu* menyertakan `Everyone`. Jika pengguna diautentikasi (misalnya, *userid* adalah `'editor'`), ia menambahkan `Authenticated` dan *userid* (`'u:editor'`). Kemudian, ia mencari di `GROUPS` dan juga menambahkan grup pengguna (misL, `'group:editors'`).
    * **Hasil:** Pengguna anonim memiliki principal `[Everyone]`. Pengguna 'editor' memiliki principal `[Everyone, Authenticated, 'u:editor', 'group:editors']`.
* **`permits(self, request, context, permission)`:**
    * **Tujuan:** Ini adalah *method* pemeriksaan izin utama, yang dipanggil oleh Pyramid (misalnya, oleh *view predicate* `permission=...`).
    * **Logika:** Ia mengambil *principal* efektif pengguna (dari `effective_principals`) dan ACL dari *konteks* (`context.__acl__`, yang berasal dari `Root`), dan bertanya: "Apakah salah satu dari *principal* pengguna ini cocok dengan izin (`permission`) yang diminta pada ACL ini?"

### 🧠 3. `tutorial/__init__.py`: Aktivasi *Root Factory*

* **Perubahan Kritis:** `Configurator` sekarang diinisialisasi dengan `root_factory='.resources.Root'`.
* **Analisis:** Ini adalah penghubung utama. Ini memberi tahu Pyramid bahwa untuk setiap permintaan, ia harus membuat instansi dari `resources.Root` dan menggunakannya sebagai **konteks** (sumber daya) untuk permintaan tersebut. Ini berarti ACL yang didefinisikan di `Root` sekarang akan menjadi ACL *default* untuk aplikasi.

### 🧠 4. `tutorial/views.py`: Penegakan Izin

* **`@view_config(route_name='hello', permission='edit')`:**
    * **Perubahan Kritis:** *View* `hello` sekarang memiliki argumen `permission='edit'`.
    * **Analisis:** Ini adalah **penegakan** (enforcement). Ketika permintaan masuk ke *route* `hello`, Pyramid akan melakukan hal berikut *sebelum* menjalankan *view*:
        1.  Memanggil `security_policy.permits(request, context, 'edit')`.
        2.  *Method* `permits` akan memeriksa *principal* pengguna (misalnya, `['group:editors']`) terhadap ACL konteks (dari `Root`) untuk izin `'edit'`.
        3.  Jika cocok (pengguna 'editor' memiliki `'group:editors'`), *view* dieksekusi.
        4.  Jika tidak cocok (pengguna anonim), Pyramid akan menghentikan eksekusi dan mencari **Forbidden View** (Tampilan Terlarang).
* **`@forbidden_view_config(renderer='login.pt')`:**
    * **Perubahan Kritis:** Dekorator ini ditambahkan ke *method* `login`.
    * **Analisis:** Ini memberi tahu Pyramid: "Jika terjadi kegagalan otorisasi (pemeriksaan `permission` gagal), **jangan** tampilkan halaman '403 Forbidden'. Sebaliknya, jalankan *view* ini (yaitu, `login`)". Ini secara otomatis mengarahkan pengguna yang tidak sah ke halaman *login* untuk diautentikasi.

## 4. Kesimpulan Analisis

Dokumen ini melengkapi tumpukan keamanan Pyramid dengan mengimplementasikan **Otorisasi berbasis ACL**.

Arsitekturnya sekarang sepenuhnya memisahkan ketiga komponen keamanan:
1.  **Autentikasi (Dokumen 20):** Kebijakan (`SecurityPolicy`) yang mengidentifikasi pengguna dan mengelola *cookie* (`remember`/`forget`).
2.  **Definisi Otorisasi:** Sumber daya (`resources.Root`) yang mendefinisikan *izin* (`'edit'`, `'view'`) dan *siapa* yang memilikinya (`Everyone`, `'group:editors'`) melalui `__acl__`.
3.  **Penegakan Otorisasi:** *View* (`views.py`) yang *menuntut* izin tertentu menggunakan `permission='edit'`.

Sistem ini sangat fleksibel karena `__acl__` dapat ditempatkan pada objek apa pun, tidak hanya *root*, memungkinkan izin yang terperinci di seluruh aplikasi.