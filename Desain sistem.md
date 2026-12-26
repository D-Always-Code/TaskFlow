# TASKFLOW
## Design Direction & Design System v1.1

**Product:** Personal Task Management Application  
**Design Style:** Modern Professional  
**Accent Color:** Orange  
**Layout Density:** Balanced  
**Typography:** Modern Sans-serif  
**Default Theme:** Light  
**Supported Themes:** Light & Dark

---

## 1. Design Philosophy

TaskFlow menggunakan pendekatan Modern Professional Interface.

Desain mengutamakan kemudahan penggunaan, konsistensi visual, dan pengalaman pengguna yang intuitif. Antarmuka harus terasa modern dan profesional tanpa menjadi terlalu formal atau monoton.

Prinsip desain:

1. Clarity: informasi mudah dibaca dan dipahami.
2. Consistency: seluruh halaman memiliki bahasa visual yang sama.
3. Simplicity: menghindari elemen yang tidak diperlukan.
4. Efficiency: pengguna dapat mengelola tugas dengan cepat.
5. Accessibility: nyaman digunakan pada berbagai perangkat.

## 2. Visual Direction

Karakter visual:
- Modern dan profesional.
- Minimal tetapi tidak terlalu kosong.
- Orange sebagai identitas visual.
- Layout seimbang antara informasi dan whitespace.
- Komponen sederhana dengan hierarki yang jelas.
- Fokus pada pengalaman pengguna, bukan dekorasi.

Referensi prinsip desain: Linear, Todoist, dan Things 3. Referensi digunakan sebagai inspirasi, bukan untuk menyalin tampilan.

## 3. Color System

### 3.1 Primary Accent

| Token | Hex | Penggunaan |
|---|---|---|
| Primary | #D97745 | Tombol utama dan aksen |
| Primary Hover | #C56535 | Hover |
| Primary Soft | #FBEDE5 | Background aksen |
| Primary Dark | #A94F2A | Aksen kontras |

Orange harus digunakan secara terukur untuk mempertahankan hierarki visual.

### 3.2 Light Theme

| Token | Hex | Penggunaan |
|---|---|---|
| Background | #F8F7F4 | Background halaman |
| Surface | #FFFFFF | Panel dan komponen |
| Surface Muted | #F1F0EC | Area sekunder |
| Text Primary | #262522 | Teks utama |
| Text Secondary | #77746E | Teks sekunder |
| Border | #E8E5DF | Garis pembatas |

### 3.3 Dark Theme

| Token | Hex | Penggunaan |
|---|---|---|
| Background | #191918 | Background halaman |
| Surface | #222220 | Panel |
| Surface Muted | #2C2B28 | Area sekunder |
| Text Primary | #F2F0EB | Teks utama |
| Text Secondary | #AAA69E | Teks sekunder |
| Border | #393833 | Garis pembatas |
| Primary | #E58A57 | Aksen orange |

Dark Theme harus dirancang secara khusus, bukan hanya membalik warna Light Theme.

### 3.4 Status Colors

| Status | Warna |
|---|---|
| To Do | Neutral Gray |
| In Progress | Muted Blue |
| Done | Muted Green |
| High Priority | Muted Red |
| Medium Priority | Muted Orange |
| Low Priority | Neutral Gray |

Warna status digunakan sebagai indikator yang konsisten, bukan dekorasi.

## 4. Typography

### 4.1 Font

Gunakan modern sans-serif.

Rekomendasi utama:
- Inter

Alternatif:
- Plus Jakarta Sans
- Geist Sans

Gunakan satu keluarga font utama secara konsisten.

### 4.2 Hierarchy

| Element | Size | Weight |
|---|---:|---:|
| Page Heading | 28–32px | 700 |
| Section Heading | 20–24px | 600 |
| Card Heading | 16–18px | 600 |
| Body | 14–15px | 400 |
| Secondary | 12–13px | 400 |
| Button | 14px | 600 |

Utamakan keterbacaan dan konsistensi ukuran.

## 5. Layout & Spacing

### Main Layout
- Sidebar kiri sekitar 240px.
- Main content di sebelah kanan.
- Padding konten utama sekitar 32px pada desktop.
- Layout fleksibel dan responsif.
- Tidak semua bagian harus dibungkus dalam card.

### Spacing Scale

Gunakan kelipatan 4px:

| Token | Value |
|---|---:|
| XS | 4px |
| SM | 8px |
| MD | 12px |
| LG | 16px |
| XL | 24px |
| 2XL | 32px |
| 3XL | 48px |
| 4XL | 64px |

## 6. Navigation & Components

### Sidebar
- Logo TaskFlow.
- Dashboard.
- My Tasks.
- Board.
- Categories.
- Settings dan Profile di area bawah.
- Active state menggunakan aksen orange secara halus.
- Navigasi mobile harus tetap mudah dijangkau.

### Dashboard
Menampilkan:
- Greeting dan tanggal.
- Total tasks.
- To Do, In Progress, Done.
- Upcoming deadlines.
- Recent tasks.

Gunakan informasi aktual dari database. Hindari statistik dekoratif.

### Task List
- Judul tugas menjadi fokus utama.
- Status dan priority menggunakan label ringkas.
- Deadline terlihat jelas.
- Search dan filter mudah ditemukan.
- Aksi edit dan delete tidak mendominasi.

### Kanban
- Tiga kolom: To Do, In Progress, Done.
- Task card memiliki informasi yang cukup.
- Drag-and-drop menyediakan feedback visual.
- Perubahan status tersimpan ke backend.
- Data harus sinkron dengan List View.

### Buttons
- Primary: orange solid.
- Secondary: neutral.
- Tertiary: ghost atau text button.
- Destructive: muted red.

Sediakan hover, focus, active, dan disabled state.

### Forms
- Label jelas.
- Ukuran input konsisten.
- Validasi ditampilkan dekat field.
- Placeholder tidak menggantikan label.
- Form tetap nyaman pada mobile.

## 7. Shape & Elevation

- Border radius umum: 8–12px.
- Input dan button: sekitar 8px.
- Task card: 10–12px.
- Border tipis untuk memisahkan area.
- Shadow digunakan secara terbatas.
- Hindari card berulang yang tidak memiliki fungsi.

## 8. Interaction & Motion

- Transisi sederhana 150–200ms.
- Hover dan active state konsisten.
- Drag-and-drop memiliki visual feedback.
- Modal dan dropdown memiliki interaksi intuitif.
- Hindari animasi dekoratif berlebihan.
- Hormati preferensi reduced motion.

## 9. Responsive Design

Desktop:
- Sidebar terlihat.
- Dashboard dan Kanban memanfaatkan ruang layar.

Tablet:
- Sidebar dapat diperkecil.
- Layout menyesuaikan lebar.

Mobile:
- Navigasi ringkas.
- Task list mudah digunakan.
- Kanban mendukung horizontal scrolling.
- Form dan modal nyaman untuk layar sentuh.

## 10. Accessibility

- Kontras teks memadai.
- Status tidak dibedakan hanya dengan warna.
- Keyboard navigation didukung.
- Focus state terlihat.
- Tombol memiliki label yang jelas.
- Ukuran interaksi nyaman untuk sentuhan.

## 11. Anti AI Slop Rules

Hindari:
- Gradient berlebihan.
- Glassmorphism tanpa alasan.
- Semua komponen berbentuk card.
- Shadow besar dan berulang.
- Terlalu banyak warna aksen.
- Emoji sebagai ikon utama.
- Grafik dekoratif tanpa fungsi.
- Dummy statistics pada aplikasi produksi.
- Animasi yang tidak memiliki tujuan.
- Layout generik yang sama untuk seluruh halaman.

Setiap halaman harus memiliki komposisi yang mengikuti kebutuhan kontennya.

## 12. Implementation Rules

1. Gunakan design tokens sebagai sumber utama style.
2. Gunakan reusable components untuk elemen berulang.
3. Pastikan konsistensi Light dan Dark Theme.
4. Gunakan data backend yang sebenarnya.
5. Periksa responsivitas setiap halaman.
6. Pertahankan stack React, TypeScript, Inertia, dan Tailwind.
7. Jangan mengubah identitas visual tanpa alasan dan persetujuan.
8. Utamakan usability daripada dekorasi.

---

**Final Principle:** TaskFlow harus terasa seperti produk produktivitas modern yang profesional, sederhana, mudah digunakan, dan memiliki identitas orange yang khas.