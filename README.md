# PROJECT PRAKTIKUM PERTEMUAN 10 — FRAMEWORK CSS: TAILWIND CSS

**Studi Kasus:** Kopi Nusantara (Landing Page & Katalog Produk)

## Isi Folder
- `index.html` — Halaman utama dengan Tailwind CSS (Utility-First, Responsive Prefixes, Komponen Custom)
- `perbandingan-bootstrap-vs-tailwind.html` — Halaman demo perbandingan Bootstrap vs Tailwind CSS
- `MODUL_PRAKTIKUM_PERTEMUAN_10.md` — Modul panduan praktikum lengkap, langkah kerja, & tugas mandiri
- `assets/*.svg` — Aset ilustrasi produk kopi lokal (offline-ready)

---

## Cara Menjalankan Project
1. Buka folder ini di **Visual Studio Code**.
2. Jalankan menggunakan ekstensi **Live Server** atau buka langsung `index.html` di browser (Chrome/Edge).
3. Buka **DevTools (`F12`)** → **Toggle Device Toolbar (`Ctrl+Shift+M`)** untuk menguji responsive prefixes (`sm:`, `md:`, `lg:`).
4. Ikuti langkah-langkah praktikum pada file `MODUL_PRAKTIKUM_PERTEMUAN_10.md`.

---

## Langkah-Langkah Pertama Kali Menerapkan Tailwind CSS

### Metode A: Cara Tercepat untuk Belajar & Praktikum (Play CDN)
Cocok untuk pemula karena **tidak perlu instalasi Node.js/npm** (digunakan pada `index.html` di project ini):

1. **Siapkan File HTML Dasar**
   Buat file `index.html` dengan struktur HTML5 standar (`<!DOCTYPE html>`, `<head>`, `<body>`).
2. **Pasang Script Tailwind Play CDN di `<head>`**
   Tambahkan baris berikut sebelum tag penutup `</head>`:
   ```html
   <script src="https://cdn.tailwindcss.com"></script>
   ```
3. **Kustomisasi Tema (Opsional)**
   Jika ingin menambah warna brand atau font sendiri, tambahkan konfigurasi di bawah script CDN:
   ```html
   <script>
     tailwind.config = {
       theme: {
         extend: {
           colors: { brand: '#6f4225' }
         }
       }
     }
   </script>
   ```
4. **Langsung Tulis Utility Class di HTML**
   Tata elemen langsung melalui atribut `class="..."`:
   ```html
   <button class="bg-amber-800 hover:bg-amber-900 text-white px-6 py-3 rounded-xl font-semibold">
     Pesan Sekarang
   </button>
   ```
5. **Jalankan di Browser**
   Buka `index.html` menggunakan **Live Server** di VS Code atau buka langsung di browser.

---

### Metode B: Instalasi produksi (Tailwind CSS 4 + CLI)
Dipakai saat website akan dipublikasikan. CLI memindai file proyek dan hanya menulis class yang benar-benar dipakai. Praktikum Kopi Nusantara **tidak** memakai jalur ini.

Perintah di bawah mengikuti dokumentasi resmi Tailwind CLI. `npx tailwindcss init` dan direktif `@tailwind` adalah cara Tailwind 3, jangan dipakai di proyek baru.

1. **Pasang Node.js 20 atau lebih baru**, lalu buka terminal baru. Cek dengan `node -v` dan `npm -v`. Keduanya harus menampilkan nomor versi.
2. **Siapkan folder dan `package.json`:**
   ```bash
   mkdir kopi-nusantara
   cd kopi-nusantara
   npm init -y
   ```
3. **Pasang Tailwind CSS dan CLI-nya:**
   ```bash
   npm install tailwindcss @tailwindcss/cli
   ```
4. **Buat `src/input.css`.** Baris pertama wajib. Blok `@theme` hanya jika ingin warna merek seperti di praktikum:
   ```css
   @import "tailwindcss";

   @theme {
     --color-kopi-700: #6f4225;
     --color-kopi-900: #3e2514;
   }
   ```
5. **Hubungkan hasil kompilasi dari `<head>` `index.html`:**
   ```html
   <link href="./dist/output.css" rel="stylesheet">
   ```
6. **Jalankan watch dan biarkan terminal ini terbuka:**
   ```bash
   npx @tailwindcss/cli -i ./src/input.css -o ./dist/output.css --watch
   ```
7. **Tulis class utuh, simpan, lalu segarkan browser:**
   ```html
   <h1 class="text-3xl font-bold text-kopi-700">Kopi Nusantara</h1>
   ```
   Berhasil jika `dist/output.css` muncul dan judul tampil besar berwarna cokelat.

Jika class baru tidak muncul: pastikan perintah `--watch` masih berjalan, `href` mengarah ke `./dist/output.css`, dan nama class ditulis utuh (jangan digabung lewat JavaScript, misalnya `"bg-" + warna`).

---

### Alur Berpikir Saat Mendesain dengan Tailwind (Workflow)
Biasakan urutan berikut setiap kali menyusun satu komponen atau section:
1. **Container & Layout:** Tentukan wadah dan susunan (`max-w-7xl mx-auto`, `flex`, atau `grid grid-cols-1 md:grid-cols-3`).
2. **Spacing:** Atur `p-*` (padding), `m-*` (margin), dan `gap-*` (jarak antar item).
3. **Tipografi & Warna:** Atur `text-lg`, `font-bold`, `text-slate-800`, `bg-white`.
4. **Border & Shadow:** Percantik dengan `rounded-2xl`, `border`, `shadow-sm`.
5. **Responsif (Mobile-First):** Uji di lebar HP dulu tanpa prefix, lalu tambahkan `sm:`, `md:`, `lg:` untuk tablet/desktop.
6. **Interaksi & Ekstraksi:** Tambahkan `hover:` / `transition`, dan pindahkan pola berulang ke `@layer components` dengan `@apply`.

> **Tips VS Code:** Pasang ekstensi **Tailwind CSS IntelliSense** di VS Code untuk mendapatkan *autocomplete* dan *preview* warna/ukuran saat mengetik class.
