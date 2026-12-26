# **PRODUCT REQUIREMENTS DOCUMENT (PRD)**

## **TaskFlow — Personal Task Management Application**

Updated

Version 1.1

27 Desember 2026

## **1. Informasi Proyek**

| Informasi          | Keterangan            |
| ------------------ | --------------------- |
| Nama aplikasi      | TaskFlow              |
| Jenis aplikasi     | Personal Task Manager |
| Platform           | Web Application       |
| Backend            | Laravel Rust 0.4      |
| Frontend           | React 19, TypeScript  |
| Framework frontend | Inertia 3             |
| Styling            | Tailwind CSS 4        |
| Build tool         | Vite                  |
| Database           | MariaDB               |
| Status             | Pengembangan          |

## **2. Latar Belakang**

Pengelolaan tugas merupakan aktivitas yang sering dilakukan dalam kehidupan sehari-hari, baik untuk kebutuhan akademik, pekerjaan, maupun aktivitas pribadi. Namun, pencatatan tugas secara manual atau menggunakan berbagai aplikasi yang terpisah dapat menyulitkan pengguna dalam mengatur prioritas, memantau perkembangan, dan memastikan tugas diselesaikan sesuai tenggat waktu.

TaskFlow dikembangkan sebagai aplikasi pengelolaan tugas pribadi berbasis web yang memungkinkan pengguna mencatat, mengatur, memantau, dan menyelesaikan tugas melalui satu tempat terpusat.

Pengembangan TaskFlow juga menjadi sarana pembelajaran teknologi Rust melalui framework Laravel Rust, sekaligus menghasilkan proyek yang dapat dikembangkan dan ditampilkan sebagai bagian dari portofolio GitHub.

## **3. Visi dan Tujuan Produk**

### **3.1 Visi**

Menjadi aplikasi pengelolaan tugas pribadi yang sederhana, intuitif, dan efektif untuk membantu pengguna mengelola produktivitas sehari-hari.

### **3.2 Tujuan**

1. Mempermudah pengguna mencatat dan mengelola tugas.
2. Membantu pengguna menentukan prioritas pekerjaan.
3. Memudahkan pemantauan perkembangan tugas.
4. Menyediakan tampilan pengelolaan tugas dalam bentuk daftar dan Kanban Board.
5. Menampilkan ringkasan produktivitas melalui Dashboard.
6. Membangun aplikasi dengan arsitektur yang dapat dikembangkan untuk kebutuhan berikutnya.

## **4. Target Pengguna**

Target pengguna utama TaskFlow adalah individu yang membutuhkan aplikasi untuk mengelola aktivitas dan pekerjaan pribadi.

Contoh pengguna:

- Mahasiswa yang mengelola tugas kuliah dan proyek.
- Pekerja yang mengatur pekerjaan harian.
- Individu yang ingin mengelola aktivitas pribadi.

Untuk versi awal, TaskFlow difokuskan pada penggunaan individu (*Personal Task Manager*).

## **5. Ruang Lingkup Produk**

### **5.1 Fitur yang Dikembangkan**

Versi pertama TaskFlow mencakup:

1. Authentication.
2. Dashboard.
3. Task Management.
4. Category Management.
5. List View.
6. Kanban Board.
7. Search dan Filter.
8. Pengaturan tema Light dan Dark.
9. Profile dan Settings dasar.

### **5.2 Fitur di Luar Ruang Lingkup**

Fitur berikut belum menjadi bagian dari versi pertama:

- Team Collaboration.
- Workspace bersama.
- Scrum dan Sprint Management.
- AI Assistant.
- Habit Tracking.
- Time Tracking.
- Integrasi kalender eksternal.
- Notifikasi kompleks.

Fitur tersebut dapat dipertimbangkan untuk pengembangan versi selanjutnya.

## **6. Kebutuhan Fungsional**

### **6.1 Authentication**

Sistem harus menyediakan:

| ID    | Fitur              | Deskripsi                                         |
| ----- | ------------------ | ------------------------------------------------- |
| FR-01 | Register           | Pengguna dapat membuat akun baru.                 |
| FR-02 | Login              | Pengguna dapat masuk menggunakan akun terdaftar.  |
| FR-03 | Logout             | Pengguna dapat keluar dari akun.                  |
| FR-04 | Session Management | Sistem mengelola sesi autentikasi pengguna.       |
| FR-05 | Route Protection   | Halaman privat hanya dapat diakses setelah login. |

### **6.2 Task Management**

Pengguna dapat melakukan pengelolaan tugas secara lengkap.

| ID    | Fitur           | Deskripsi                                              |
| ----- | --------------- | ------------------------------------------------------ |
| FR-06 | Create Task     | Membuat tugas baru.                                    |
| FR-07 | Read Task       | Melihat daftar dan detail tugas.                       |
| FR-08 | Update Task     | Mengubah informasi tugas.                              |
| FR-09 | Delete Task     | Menghapus tugas.                                       |
| FR-10 | Task Validation | Memvalidasi input tugas.                               |
| FR-11 | Task Ownership  | Pengguna hanya dapat mengakses tugas miliknya sendiri. |

### **6.3 Atribut Task**

Setiap tugas memiliki atribut berikut:

| Atribut     | Keterangan        | Ketentuan |
| ----------- | ----------------- | --------- |
| Title       | Nama tugas        | Wajib     |
| Description | Deskripsi tugas   | Opsional  |
| Status      | Status pengerjaan | Wajib     |
| Priority    | Tingkat prioritas | Wajib     |
| Due Date    | Tenggat waktu     | Opsional  |
| Category    | Kategori tugas    | Opsional  |
| Created At  | Waktu pembuatan   | Otomatis  |
| Updated At  | Waktu perubahan   | Otomatis  |

Status tugas:

- `todo` — Tugas belum dikerjakan.
- `in_progress` — Tugas sedang dikerjakan.
- `done` — Tugas telah selesai.

Prioritas tugas:

- `low` — Prioritas rendah.
- `medium` — Prioritas sedang.
- `high` — Prioritas tinggi.

### **6.4 Dashboard**

Dashboard menjadi halaman utama setelah pengguna berhasil login.

Informasi yang ditampilkan:

| Komponen           | Deskripsi                                   |
| ------------------ | ------------------------------------------- |
| Total Tasks        | Jumlah seluruh tugas pengguna.              |
| To Do              | Jumlah tugas yang belum dikerjakan.         |
| In Progress        | Jumlah tugas yang sedang dikerjakan.        |
| Completed          | Jumlah tugas yang telah selesai.            |
| Upcoming Deadlines | Daftar tugas dengan tenggat waktu terdekat. |
| Recent Tasks       | Tugas yang baru dibuat atau diperbarui.     |

Seluruh informasi harus bersumber dari database, bukan menggunakan angka atau data contoh yang dibuat secara statis.

### **6.5 List View**

List View menampilkan tugas dalam bentuk daftar.

Kemampuan:

- Melihat seluruh tugas.
- Melihat informasi utama tugas.
- Membuka detail tugas.
- Mengubah tugas.
- Menghapus tugas.
- Mengubah status tugas.
- Melihat prioritas dan deadline.

### **6.6 Kanban Board**

Kanban Board menampilkan tugas berdasarkan status pengerjaannya.

**To Do**

Mengerjakan laporan

High priority

**In Progress**

Belajar Rust

Medium priority

**Done**

Membuat PRD

Low priority

Ilustrasi struktur kolom Kanban Board.

Ketentuan:

- Terdapat tiga kolom status.
- Tugas ditampilkan sesuai statusnya.
- Pengguna dapat memindahkan tugas menggunakan drag-and-drop.
- Perubahan status harus tersimpan ke database.
- Perubahan pada Kanban harus tercermin pada List View dan Dashboard.

### **6.7 Category Management**

Pengguna dapat mengelola kategori tugas.

| ID    | Fitur           | Deskripsi                          |
| ----- | --------------- | ---------------------------------- |
| FR-12 | Create Category | Membuat kategori baru.             |
| FR-13 | Read Category   | Melihat kategori yang tersedia.    |
| FR-14 | Update Category | Mengubah nama atau warna kategori. |
| FR-15 | Delete Category | Menghapus kategori.                |

Ketentuan:

- Setiap kategori dimiliki oleh satu pengguna.
- Pengguna tidak dapat mengakses kategori pengguna lain.
- Kategori dapat memiliki warna sebagai identitas visual.
- Tugas tetap tersedia meskipun kategorinya dihapus.

### **6.8 Search dan Filter**

Sistem menyediakan pencarian dan penyaringan tugas.

Kemampuan:

- Mencari tugas berdasarkan judul.
- Filter berdasarkan status.
- Filter berdasarkan prioritas.
- Filter berdasarkan kategori.
- Mengurutkan tugas berdasarkan deadline.
- Mengurutkan tugas berdasarkan waktu pembuatan.

### **6.9 Theme Settings**

Sistem menyediakan dua pilihan tema:

- Light Mode sebagai tema default.
- Dark Mode sebagai alternatif.

Pengaturan tema harus diterapkan secara konsisten pada seluruh halaman aplikasi.

### **6.10 Profile dan Settings**

Pengguna dapat mengakses halaman pengaturan dasar.

Fitur versi pertama:

- Melihat informasi akun.
- Mengubah informasi profil dasar.
- Mengatur preferensi tema.
- Logout.

## **7. Kebutuhan Database**

Database menggunakan MariaDB dengan nama database yang telah disiapkan, yaitu `db_taskflow`.

### **7.1 Tabel Users**

Menggunakan tabel `users` yang sudah tersedia dari migration awal Laravel Rust.

Tabel ini menyimpan informasi akun pengguna.

### **7.2 Tabel Categories**

| Kolom      | Tipe / Ketentuan     |
| ---------- | -------------------- |
| id         | Primary Key          |
| user_id    | Foreign Key ke users |
| name       | Nama kategori        |
| color      | Warna kategori       |
| created_at | Timestamp            |
| updated_at | Timestamp            |

### **7.3 Tabel Tasks**

| Kolom       | Tipe / Ketentuan                   |
| ----------- | ---------------------------------- |
| id          | Primary Key                        |
| user_id     | Foreign Key ke users               |
| category_id | Nullable Foreign Key ke categories |
| title       | Wajib                              |
| description | Nullable                           |
| status      | todo, in_progress, done            |
| priority    | low, medium, high                  |
| due_date    | Nullable                           |
| created_at  | Timestamp                          |
| updated_at  | Timestamp                          |

### **7.4 Relasi Database**

- Satu user dapat memiliki banyak task.
- Satu user dapat memiliki banyak category.
- Satu category dapat digunakan oleh banyak task.
- Satu task dimiliki oleh satu user.
- Satu task dapat memiliki satu kategori atau tanpa kategori.

Penghapusan kategori harus menggunakan mekanisme yang aman, sehingga task yang sebelumnya menggunakan kategori tersebut tidak ikut terhapus.

## **8. Business Rules**

Aturan bisnis yang harus diterapkan:

1. Pengguna wajib login untuk mengakses halaman privat.
2. Pengguna hanya dapat melihat dan mengelola data miliknya sendiri.
3. Judul tugas wajib diisi.
4. Status hanya boleh bernilai `todo`, `in_progress`, atau `done`.
5. Prioritas hanya boleh bernilai `low`, `medium`, atau `high`.
6. Deadline bersifat opsional.
7. Kategori bersifat opsional.
8. Penghapusan kategori tidak boleh menghapus tugas.
9. Perubahan status tugas harus konsisten pada seluruh tampilan.
10. Data Dashboard harus dihitung berdasarkan data aktual pengguna.
11. Validasi kepemilikan data harus dilakukan di backend.
12. Sistem tidak boleh mempercayai validasi frontend sebagai satu-satunya pengamanan.

## **9. UI/UX Design Reference**

Pengembangan antarmuka TaskFlow wajib mengacu pada dokumen terpisah bernama `desain sistem`.

Dokumen tersebut menjadi sumber utama dalam menentukan dan menerapkan identitas visual serta pengalaman pengguna TaskFlow.

Ketentuan implementasi:

1. AI coding agent wajib membaca dokumen `desain sistem` sebelum mengerjakan bagian UI/UX.
2. Seluruh halaman dan komponen harus mengikuti pedoman desain tersebut.
3. Konsistensi desain harus dijaga pada seluruh halaman, termasuk Dashboard, My Tasks, Board, Categories, Profile, dan Settings.
4. Jika terdapat kebutuhan desain yang belum dijelaskan, gunakan prinsip desain dalam dokumen tersebut sebagai acuan.
5. Jangan membuat Design System baru atau mengubah keputusan desain tanpa persetujuan pengguna.
6. Jangan mengabaikan pedoman desain hanya karena menggunakan komponen bawaan atau hasil generasi AI.

## **10. Arsitektur dan Teknologi**

### **10.1 Backend**

Backend menggunakan Laravel Rust 0.4 untuk menangani:

- Routing.
- Authentication.
- Database interaction.
- Business logic.
- Validasi data.
- Pengelolaan task dan category.
- Penyediaan data untuk frontend.

### **10.2 Frontend**

Frontend menggunakan:

- React 19.
- TypeScript.
- Inertia 3.
- Tailwind CSS 4.
- Vite.

Frontend bertanggung jawab untuk:

- Menampilkan halaman aplikasi.
- Mengelola interaksi pengguna.
- Formulir input.
- List View.
- Kanban Board.
- Search dan Filter.
- Theme switching.

### **10.3 Database**

MariaDB digunakan untuk menyimpan:

- Data pengguna.
- Data tugas.
- Data kategori.

### **10.4 Integrasi Frontend dan Backend**

Komunikasi antara frontend dan backend mengikuti pola integrasi yang sudah tersedia pada scaffold Laravel Rust dan Inertia.

Jangan mengganti arsitektur komunikasi atau menambahkan teknologi baru tanpa kebutuhan yang jelas dan persetujuan pengguna.

## **11. Non-Functional Requirements**

### **11.1 Security**

- Password harus disimpan menggunakan mekanisme hashing.
- Halaman privat dilindungi authentication.
- Validasi input dilakukan pada backend.
- Kepemilikan data diperiksa pada setiap operasi.
- Informasi sensitif tidak boleh diekspos ke frontend.

### **11.2 Performance**

- Pengambilan data dilakukan secara efisien.
- Hindari query database yang tidak diperlukan.
- Dashboard tidak boleh menghitung data secara berulang tanpa kebutuhan.
- Tampilan harus tetap responsif ketika jumlah tugas bertambah.

### **11.3 Maintainability**

- Struktur kode harus mudah dipahami.
- Gunakan komponen reusable jika memang diperlukan.
- Pisahkan tanggung jawab frontend dan backend.
- Hindari abstraksi berlebihan.
- Pertahankan konsistensi penamaan dan struktur proyek.

### **11.4 Compatibility**

- Aplikasi dapat digunakan melalui browser modern.
- Tampilan mendukung desktop, tablet, dan mobile.

## **12. Responsive Design**

Aplikasi harus mendukung tiga kategori perangkat:

| Perangkat | Ketentuan                                                |
| --------- | -------------------------------------------------------- |
| Desktop   | Sidebar dan area kerja utama ditampilkan secara optimal. |
| Tablet    | Navigasi dapat dibuat lebih ringkas.                     |
| Mobile    | Navigasi dan konten disesuaikan dengan layar kecil.      |

Ketentuan tambahan:

- List View tetap nyaman digunakan pada layar kecil.
- Kanban Board mendukung horizontal scrolling.
- Form dan modal tidak boleh terpotong.
- Tombol dan kontrol harus nyaman digunakan melalui sentuhan.

Detail visual dan aturan responsivitas mengikuti dokumen `desain sistem`.

## **13. Accessibility**

Aplikasi harus memperhatikan:

- Kontras warna yang cukup.
- Label pada setiap input.
- Navigasi keyboard.
- Focus state yang terlihat.
- Nama aksesibel untuk tombol berbasis ikon.
- Informasi status tidak hanya dibedakan menggunakan warna.
- Alternatif interaksi selain drag-and-drop.

## **14. UI States**

Setiap fitur yang berinteraksi dengan backend harus memperhatikan kondisi antarmuka berikut:

1. Loading State — Saat data sedang dimuat.
2. Empty State — Saat belum terdapat data.
3. Error State — Saat terjadi kesalahan.
4. Success State — Saat operasi berhasil.
5. Validation State — Saat input tidak memenuhi ketentuan.
6. Disabled State — Saat kontrol tidak dapat digunakan.

Tujuannya agar pengguna selalu memperoleh umpan balik yang jelas ketika berinteraksi dengan aplikasi.

## **15. Implementation Plan**

Pengembangan dilakukan secara bertahap. PRD ini menjadi panduan global, sedangkan setiap tahap memiliki instruksi implementasi tersendiri untuk AI coding agent.

| Tahap | Fokus Implementasi     | Hasil yang Diharapkan                          |
| ----- | ---------------------- | ---------------------------------------------- |
| 1     | Project Inspection     | Memahami struktur dan kondisi proyek saat ini. |
| 2     | Database & Migration   | Tabel tasks dan categories beserta relasinya.  |
| 3     | Authentication         | Register, login, logout, dan proteksi halaman. |
| 4     | Task Management        | CRUD task dan validasi backend.                |
| 5     | Dashboard              | Statistik dan ringkasan tugas aktual.          |
| 6     | List View              | Pengelolaan tugas dalam bentuk daftar.         |
| 7     | Kanban Board           | Tampilan kolom status dan drag-and-drop.       |
| 8     | Category Management    | Pengelolaan kategori tugas.                    |
| 9     | Search & Filter        | Pencarian, filter, dan sorting.                |
| 10    | UI Refinement          | Penyempurnaan UI, responsive, dan tema.        |
| 11    | Testing & Finalization | Pengujian, perbaikan bug, dan dokumentasi.     |

**Aturan pelaksanaan:**

- Jangan mengimplementasikan seluruh PRD sekaligus.
- Setiap tahap dikerjakan secara terpisah.
- AI coding agent wajib memeriksa kode yang sudah ada sebelum melakukan perubahan.
- Pertahankan fitur yang sudah berjalan.
- Jangan mengubah stack teknologi tanpa persetujuan.
- Setelah setiap tahap, lakukan pemeriksaan hasil dan pengujian.
- Perubahan yang stabil dapat disimpan melalui Git commit.

## **16. Testing Requirements**

Pengujian dilakukan untuk memastikan setiap fitur bekerja sesuai kebutuhan.

| Area            | Pengujian                                  |
| --------------- | ------------------------------------------ |
| Authentication  | Register, login, logout, session.          |
| Authorization   | Akses data antar pengguna.                 |
| Task            | CRUD, validasi, status, prioritas.         |
| Category        | CRUD dan relasi dengan task.               |
| Dashboard       | Ketepatan perhitungan statistik.           |
| List View       | Tampilan dan interaksi data.               |
| Kanban          | Perpindahan status dan sinkronisasi data.  |
| Search & Filter | Ketepatan hasil pencarian dan penyaringan. |
| Responsive      | Desktop, tablet, mobile.                   |
| Theme           | Light dan Dark Mode.                       |

Automated testing dijalankan melalui Rust testing tools dan frontend checks sesuai konfigurasi proyek.

GitHub Actions digunakan untuk menjalankan Continuous Integration (CI), meliputi:

- Rust formatting.
- Clippy.
- Rust tests.
- Frontend type checking.
- Frontend lint/check.
- Frontend build.

## **17. Definition of Done**

TaskFlow versi pertama dinyatakan selesai apabila:

- Register dan login berjalan.
- Logout berjalan.
- Halaman privat terlindungi.
- Pengguna hanya dapat mengakses tugas miliknya.
- CRUD task berjalan.
- Status dan prioritas berjalan.
- Deadline dapat diatur.
- Kategori dapat dikelola.
- Dashboard menampilkan data aktual.
- List View berjalan.
- Kanban Board berjalan.
- Drag-and-drop memperbarui status di database.
- Search dan Filter berjalan.
- Light dan Dark Mode berjalan.
- Responsive pada desktop, tablet, dan mobile.
- UI mengikuti dokumen `desain sistem`.
- Pengujian utama berhasil.
- GitHub Actions menunjukkan seluruh pemeriksaan berhasil.
- README tersedia.
- Screenshot aplikasi tersedia untuk portofolio GitHub.

## **18. Future Development**

Setelah versi pertama selesai, TaskFlow berpotensi dikembangkan menjadi aplikasi produktivitas yang lebih luas.

| Versi | Fokus Pengembangan                       |
| ----- | ---------------------------------------- |
| v1.0  | Personal Task Manager                    |
| v1.1  | Penyempurnaan UX dan fitur produktivitas |
| v2.0  | Advanced Productivity                    |
| v3.0  | Team Collaboration dan Scrum             |
| v4.0  | Smart Productivity dan AI Assistant      |

Fitur lanjutan akan ditentukan berdasarkan evaluasi penggunaan dan kebutuhan pengembangan berikutnya.

## **19. Prinsip Pengembangan**

Seluruh proses pengembangan TaskFlow mengikuti prinsip berikut:

1. **Sederhana:** Utamakan fitur penting sebelum menambahkan fitur kompleks.
2. **Terstruktur:** Setiap implementasi mengikuti tahapan yang sudah ditentukan.
3. **Konsisten:** Pertahankan konsistensi arsitektur dan desain.
4. **Terukur:** Setiap tahap harus memiliki hasil yang dapat diperiksa.
5. **Maintainable:** Kode harus mudah dipahami dan dikembangkan.
6. **User-Oriented:** Setiap fitur harus memberikan manfaat nyata bagi pengguna.
7. **Portfolio-Ready:** Hasil akhir harus layak dipublikasikan sebagai proyek portofolio.
