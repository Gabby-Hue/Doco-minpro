---
sidebar_position: 1
---

# Tech Stack Overview

Halaman ini menjelaskan secara lengkap teknologi yang digunakan dalam pengembangan Courtease, alasan pemilihannya, serta bagaimana setiap komponen saling terintegrasi. Tujuannya adalah memberikan pemahaman menyeluruh kepada pembaca mengenai fondasi teknis dari aplikasi ini.

Courtease menggunakan React sebagai library UI inti; Next.js (framework) dibangun di atas React untuk routing, rendering, dan optimasi.

## Frontend Technology

Courtease menggunakan teknologi modern untuk memastikan tampilan yang responsif, cepat, dan mudah dikembangkan.

### 1. Next.js 16


Next.js adalah framework React modern yang menjadi dasar utama pengembangan Courtease.
Alasan penggunaan Next.js:

#### a. App Router yang Terstruktur


- Courtease menggunakan App Router (app/) untuk memisahkan halaman, layout, dan komponen.
Struktur file menjadi lebih rapi dan mudah dipahami pengembang baru.

#### b. Server Components


- Next.js 19 memberikan performa lebih baik dengan memproses sebagian besar logika di server:
       - Mengurangi bundel JavaScript di client
      - Mengoptimalkan loading page
      - Cocok untuk aplikasi booking yang sering mengambil data

#### c. API Routes
Courtease tidak memakai backend terpisah. Semua endpoint ditempatkan dalam:
```tsx
app/api/*
```
Ini membuat arsitektur simpel karena frontend dan backend berada dalam satu proyek.

#### d. Optimasi Rendering

Next.js secara otomatis mengatur:

- Server-side rendering (SSR)
- Client-side rendering (CSR) bila dibutuhkan 
Sehingga seluruh halaman memuat lebih cepat dan lebih stabil.

### 2. Tailwind CSS
Tailwind CSS digunakan sebagai sistem styling utama untuk semua tampilan.

#### Alasan penggunaan Tailwind:

  - Menghilangkan kebutuhan membuat file CSS manual
  - Konsistensi desain lebih terjaga
  - Akses ke utilitas styling lengkap langsung di dalam komponen
  - Proses styling menjadi cepat dan mudah dikelola

#### Contoh di Courtease:
  - Navbar
  - Dashboard
  - Sports Tab
  - Button dan input

Semua dibangun dengan class Tailwind untuk efisiensi.

### 3. Shadcn/UI

Library komponen UI berbasis Tailwind yang sangat fleksibel.

#### Kelebahan Shadcn/UI:
  - Komponennya di-copy langsung ke dalam project, bukan package terpisah
  - Komponen mudah dimodifikasi sesuai desain Courtease
  - Memberikan tampilan modern, profesional, dan konsisten
  - Sangat baik untuk form, dialog, card, tabs, dan navigasi

#### Contoh penggunaan dalam Courtease:

  - Button utama
  - Input field
  - Dialog booking
  - Tabs untuk Sports Section

### 4. Supabase (Database Utama)

Supabase bertindak sebagai sistem database dan authentication.

#### Fitur Supabase yang digunakan:

#### a. PostgreSQL Database
 - Menyimpan data user, venue, booking, jadwal, dan forum
 - Query cepat dan stabil
 - Skalabilitas tinggi

#### b. Authentication
 - Login/registrasi
 - Session management
 - Token-based auth untuk API

#### c. Realtime
  - Digunakan untuk kemungkinan fitur update jadwal realtime (opsional).

#### d. File Storage
  - Jika nantinya venue memiliki gambar/asset, file disimpan melalui Supabase Storage.

#### Alasan memilih Supabase:
  - Cepat di-setup
  - Dashboard monitoring lengkap
  - Terintegrasi baik dengan Next.js
  - Alternatif modern dari Firebase namun dengan SQL (lebih fleksibel)

### 5. Node.js

Node.js digunakan sebagai:

  - Runtime untuk Next.js
  - Menjalankan server pengembangan
  - Package manager (via npm)

Node memberikan lingkungan stabil dan banyak dukungan library.

### 6. Docusaurus (Doco)

Digunakan untuk membuat dokumentasi resmi proyek Courtease.

#### Kenapa Docusaurus dipilih:

  - Format markdown sederhana
  - Mendukung sidebar otomatis
  - Tampilan profesional dan mudah diubah
  - Cocok untuk dokumentasi technical project sekolah/magang
  - SEO friendly dan bisa di-deploy kapan saja

#### Dalam dokumentasi Courtease, Docusaurus digunakan untuk memisahkan:

  - Penjelasan frontend
  - Penjelasan backend
  - Tutorial dan extra notes
  - Penjelasan arsitektur




The classic template will automatically be added to your project after you run the command:

```bash
npm init docusaurus@latest my-website classic
```

You can type this command into Command Prompt, Powershell, Terminal, or any other integrated terminal of your code editor.

The command also installs all necessary dependencies you need to run Docusaurus.

## Start your site

Run the development server:

```bash
cd my-website
npm run start
```

The `cd` command changes the directory you're working with. In order to work with your newly created Docusaurus site, you'll need to navigate the terminal there.

The `npm run start` command builds your website locally and serves it through a development server, ready for you to view at http://localhost:3000/.

Open `docs/intro.md` (this page) and edit some lines: the site **reloads automatically** and displays your changes.
