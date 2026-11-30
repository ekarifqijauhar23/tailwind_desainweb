# MODUL PRAKTIKUM PERTEMUAN 10 — FRAMEWORK CSS: TAILWIND CSS
**Mata Kuliah:** Desain Web  
**Topik:** Framework CSS: Tailwind CSS (Utility-First, Responsive Prefixes, Komponen Custom, & Perbandingan Bootstrap vs Tailwind)  
**Studi Kasus:** *Kopi Nusantara — Katalog & Landing Page Bisnis Digital*

---

## 1. Tujuan Praktikum
Setelah menyelesaikan praktikum ini, mahasiswa diharapkan mampu:
1. Menerapkan pendekatan **utility-first** Tailwind CSS untuk membangun antarmuka web modern tanpa menulis CSS panjang dari nol.
2. Menggunakan **responsive prefixes** (`sm:`, `md:`, `lg:`, `xl:`) dengan prinsip *mobile-first* untuk membuat tata letak yang adaptif di berbagai ukuran layar.
3. Merancang **komponen custom** yang reusable menggunakan `@layer components` dan `@apply` serta konfigurasi *design tokens* (`theme.extend`).
4. Menganalisis perbedaan teknis dan arsitektural antara **Bootstrap** dan **Tailwind CSS** melalui studi kasus komponen nyata.

---

## 2. Struktur Folder Project
```text
project-pertemuan-10-tailwind-kopi-nusantara/
├── index.html                              # Halaman utama Kopi Nusantara (Tailwind CSS)
├── perbandingan-bootstrap-vs-tailwind.html # Demo perbandingan komponen Bootstrap vs Tailwind
├── MODUL_PRAKTIKUM_PERTEMUAN_10.md         # Panduan praktikum lengkap & tantangan mahasiswa
├── README.md                               # Ringkasan cara menjalankan project
└── assets/                                 # Ilustrasi SVG produk kopi lokal (offline-ready)
    ├── kopi-gayo.svg
    ├── kopi-toraja.svg
    ├── kopi-kintamani.svg
    └── kopi-flores.svg
```

---

## 3. Cara Menjalankan Project
1. Buka folder `project-pertemuan-10-tailwind-kopi-nusantara` di **Visual Studio Code**.
2. Disarankan menggunakan ekstensi **Live Server** (klik kanan `index.html` → *Open with Live Server*) atau buka langsung `index.html` di browser (Chrome / Edge).
3. Pastikan perangkat terhubung ke internet saat pertama kali membuka agar **Tailwind Play CDN** (`https://cdn.tailwindcss.com`) dapat memuat utility classes secara dinamis. File praktikum ini sudah memasang CDN tersebut. Untuk memasang Tailwind dari nol, atau untuk proyek yang akan dipublikasikan, ikuti langkah di `README.md` (Play CDN untuk belajar, Tailwind CSS 4 CLI untuk produksi).
4. Buka juga `perbandingan-bootstrap-vs-tailwind.html` untuk mempelajari perbedaan struktur kode dan hasil visual antara Bootstrap dan Tailwind CSS.

---

## 4. Langkah Praktikum Terpandu

### Langkah 1: Eksplorasi Konfigurasi Tema (`tailwind.config`)
Buka `index.html` dan temukan blok `<script>` konfigurasi Tailwind:
- Perhatikan bagaimana warna brand `kopi` (`50` s.d. `950`) dan font `Plus Jakarta Sans` & `Playfair Display` didaftarkan ke `theme.extend`.
- **Tugas:** Ubah warna utama tombol atau aksen dari `bg-kopi-700` menjadi `bg-emerald-700` pada salah satu elemen dan amati betapa cepatnya perubahan tema dilakukan langsung di HTML.

### Langkah 2: Memahami Utility-First Approach
Periksa bagian **Hero Section** di `index.html`:
- Amati penggunaan utility spacing (`px-6 py-16 md:py-24`), tipografi (`text-4xl md:text-6xl font-bold leading-tight`), dan flexbox/grid (`grid grid-cols-1 lg:grid-cols-12 gap-10 items-center`).
- **Tugas:** Ubah jarak antar elemen (*gap*) pada grid hero dari `gap-10` menjadi `gap-16`, lalu amati perubahan proporsi ruang kosong (*whitespace*).

### Langkah 3: Uji Coba Responsive Prefixes (Mobile-First)
Ingat prinsip Tailwind: **class tanpa prefix berlaku untuk mobile (semua layar)**, sedangkan `md:` berlaku untuk layar `>= 768px`, dan `lg:` berlaku untuk `>= 1024px`.
- Buka **DevTools Browser** (`F12` atau `Ctrl+Shift+I`), aktifkan **Toggle Device Toolbar** (`Ctrl+Shift+M`).
- Uji tampilan pada lebar `375px` (Mobile), `768px` (Tablet), dan `1280px` (Desktop).
- Amati perubahan jumlah kolom pada `#katalog`:
  `grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6`
- **Tugas:** Ubah layout tablet (`sm:` / `md:`) menjadi 2 kolom dan desktop (`lg:`) menjadi 3 kolom, lalu amati responsivitasnya.

### Langkah 4: Komponen Custom dengan `@layer components` & `@apply`
Temukan blok `<style type="text/tailwindcss">` di dalam `<head>` pada `index.html`:
- Di sana terdapat komponen custom: `.btn-primary`, `.btn-outline`, `.card-kopi`, dan `.badge-roast`.
- **Tugas:** Buat satu class komponen custom baru bernama `.badge-promo` (misalnya berwarna merah marun/emas dengan huruf kapital kecil dan rounded-full) lalu terapkan pada salah satu kartu produk kopi.

### Langkah 5: State Variants (`hover:`, `focus:`, `group-hover:`)
Amati kartu produk `.card-kopi`:
- Kartu menggunakan class `group` pada container luar dan `group-hover:scale-105` pada gambar SVG di dalamnya.
- **Tugas:** Tambahkan efek `hover:-translate-y-1` pada `.card-kopi` agar kartu sedikit terangkat saat kursor diarahkan.

### Langkah 6: Analisis Perbandingan Bootstrap vs Tailwind
Buka file `perbandingan-bootstrap-vs-tailwind.html` di browser dan baca kode sumbernya di VS Code.
- Bandingkan bagaimana **Bootstrap** menggunakan class komponen siap pakai (`.btn .btn-primary`, `.card .card-body`) versus **Tailwind** yang menyusun gaya langsung dari utility atomik (`px-5 py-2.5 rounded-xl bg-amber-700 ...`).

---

## 5. Tantangan Mandiri (Tugas Praktikum)
Kerjakan tantangan berikut untuk dikumpulkan:
1. **Tambah 1 Produk Baru:** Duplikasi salah satu kartu produk di `#katalog` dan buat varian baru (misal: *Java Preanger Arabika*) dengan harga, deskripsi singkat, dan badge roast level berbeda.
2. **Buat Section Promo Banner Responsif:** Di bawah section `#katalog`, buat sebuah banner promo *Diskon 20% Pembelian Paket Nusantara* menggunakan utility classes Tailwind dengan syarat:
   - Pada mobile (`< 768px`): teks dan tombol tersusun vertikal (`flex-col text-center`).
   - Pada desktop (`>= 768px`): teks di kiri, tombol CTA di kanan (`md:flex-row md:justify-between md:text-left`).
3. **Refleksi Singkat:** Tuliskan 1 paragraf jawaban di komentar HTML atau dokumen terpisah mengenai: *"Menurut Anda, kapan tim web lebih tepat menggunakan Tailwind CSS dibanding Bootstrap?"*

---

## 6. Rubrik Penilaian
| Kriteria | Bobot | Indikator |
|---|---|---|
| Penerapan Utility-First | 30% | Penggunaan class spacing, typography, color, dan layout yang tepat & rapi |
| Responsivitas (Mobile-First) | 25% | Tampilan proporsional di Mobile (375px), Tablet (768px), dan Desktop (1280px) |
| Komponen Custom (`@apply`) | 25% | Mampu membuat & menggunakan class komponen custom yang konsisten |
| Kerapian Kode & Kreativitas | 20% | Struktur HTML semantik, produk tambahan & banner promo berjalan baik |
