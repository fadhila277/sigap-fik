# SIGAP FIK — Mobile Web Prototype & Interactive App

Aplikasi web mobile-first untuk **SIGAP FIK (Sistem Integrasi Gerbang Administrasi & Peminjaman)** Fakultas Ilmu Komputer UPN "Veteran" Jakarta yang memusatkan pengajuan surat administrasi, tracking status real-time, unggah revisi, komunikasi terintegrasi per tiket, serta peminjaman fasilitas dan inventaris kampus dalam balutan warna oren ikonik FIK.

---

### User Review & Critical Decisions

> [!IMPORTANT]
> Seluruh keputusan desain dan cakupan produk berikut telah dikonfirmasi berdasarkan jawaban Anda pada tahap klarifikasi awal dan dokumen PRD SIGAP FIK.

- **Cakupan Peran (Confirmed)**: Menyediakan seluruh peran dalam satu aplikasi (**Mahasiswa**, **Admin/TU**, dan **Pimpinan**) dengan **Role & Persona Switcher** instan serta tetap mempertahankan alur registrasi, login, dan verifikasi kode email kampus secara penuh.
- **Kelengkapan Fitur (Confirmed)**: **MVP Lengkap (F01–F12)** meliputi Katalog & Pengajuan Surat Dinamis, Tracking 8 Status & Riwayat, Dashboard Antrean Admin + Pengingat H+1/H+3/H+7, Revisi pada Tiket yang Sama (dengan jeda timer internal TU), Unduh Surat Selesai, Notifikasi Aplikasi & Simulasi Email, Percakapan Terintegrasi per Tiket, Peminjaman Fasilitas + Validasi Konflik/Kapasitas/Stok, Persetujuan Pimpinan, Manajemen Inventaris, dan Kalender Operasional TU.
- **Identitas Visual (Confirmed)**: Bersih dan modern — kanvas putih terang dengan warna aksen **Oren Ikonik FIK** (`#EA580C` / `#F97316`) yang disiplin dan kontras tinggi.
- **Penyajian Layar (Confirmed)**: **Bingkai HP (`390×844`) di tengah layar desktop** lengkap dengan panel pendamping kendali demo (Role Switcher cepat, Info Jam Operasional TU, & Reset Data), dan **layar penuh edge-to-edge** saat dibuka pada perangkat mobile.

---

### 1. Overview & Core Concept

- **What It Does**: Menggantikan alur terpecah (Google Forms, Excel/Spreadsheet, dan WhatsApp pribadi) menjadi satu gerbang layanan mobile terpadu. Mahasiswa dapat mengecek syarat sebelum mengajukan, memantau posisi tiket dari `Menunggu Diproses` hingga `Selesai`, membalas pesan admin di tiket yang sama, mengunggah revisi tanpa mengulang dari awal, mengunduh surat jadi, serta memesan ruangan/peralatan dengan pengecekan benturan jadwal dan stok otomatis.
- **Target Audience / Persona**:
  - **Mahasiswa** (mewakili persona *Andini* – surat riset, *Dika* – pengurus HIMA S1 SI / peminjaman fasilitas, *Putri* – surat bukti aktif dengan tenggat).
  - **Admin/TU FIK** (mewakili *Bu Fitri* – pengelola antrean surat, pemeriksa dokumen & ketersediaan fasilitas, pengatur kalender dan inventaris).
  - **Pimpinan Fakultas** (Wakil Dekan / pimpinan berwenang untuk menyetujui atau menolak permohonan fasilitas beserta alasannya).
- **Key Value**: Transparansi status end-to-end, pemisahan waktu tunggu revisi mahasiswa dari SLA internal TU (3–4 hari kerja), komunikasi yang terkunci ke nomor tiket unik, dan pencegahan benturan jadwal maupun kelebihan kapasitas fasilitas.

---

### 2. User Experience & Visual Design

- **Key User Flows**:
  1. **Autentikasi & Verifikasi Kampus (F01)**: Registrasi email `@upnvj.ac.id` / `@mahasiswa.upnvj.ac.id`, validasi kode verifikasi 6 digit, penolakan akun nonaktif, dan login berbasis peran — ditambah *Role Switcher* cepat pada desktop companion bar maupun menu Akun untuk berpindah aktor seketika saat demo.
  2. **Alur Pengajuan Surat & Tracking (F02, F03, F05, F06, F08)**:
     - Pilih 1 dari 4 kelompok layanan New FIK (*Administrasi Kemahasiswaan*, *Riset/KP/Magang*, *Proposal*, *Tugas Akhir/Skripsi*) → centang **Checklist Persyaratan** → isi formulir dinamis → unggah PDF (validasi maksimal 100 MB) → dapatkan nomor tiket unik (mis. `SGP-SUR-2026-014`).
     - Pantau status 8 tahap dan estimasi 3–4 hari kerja (`Mendekati Estimasi` di hari kerja ke-3, `Terlambat dari Estimasi` lewat hari kerja ke-4).
     - Saat `Perlu Revisi`, waktu TU dijeda dan mahasiswa mengunggah file revisi (`v2`) di tiket yang sama serta berdiskusi di tab **Percakapan**.
     - Saat `Selesai`, mahasiswa menerima notifikasi dan dapat melihat pratinjau serta mengunduh surat resmi (terkunci login).
  3. **Alur Peminjaman Fasilitas & Persetujuan (F11, F12)**:
     - Pilih ruangan/peralatan dari inventaris nyata PRD (*Selasar*, *Ruang Kelas*, *Digi Lab*, *Ruang Podcast*, *Radio*, *Speaker*, *Mikrofon*, *TV*, *Bangku Cadangan*), tanggal, jam, jumlah peserta/unit, dan kategori pemohon (*Ormawa*, *KSM*, atau *Mahasiswa / Kegiatan Lainnya*).
     - Sistem langsung memvalidasi konflik jam pada tanggal tersebut, batas kapasitas ruangan, dan sisa stok inventaris; unggah surat pendukung → masuk antrean Admin → diteruskan ke `Menunggu Persetujuan Pimpinan` → Pimpinan menyetujui (`Disetujui`) atau menolak (`Ditolak` dengan alasan wajib).
  4. **Operasional Admin/TU (F04, F07, F09, F10, F12)**:
     - Antrean terfilter (Status, Jenis Layanan, Pemohon, Rentang Tanggal) dengan penanda jelas untuk pengajuan `Menunggu Diproses` dan pengingat `H+1`, `H+3`, `H+7`.
     - Kelola **Kalender Hari Libur & Jam Operasional TU** (Senin–Kamis 08.00–16.00 istirahat 12.00–13.00; Jumat 08.00–16.30 istirahat 11.30–13.00) serta kelola **Inventaris Fasilitas** (ubah stok/kapasitas atau nonaktifkan fasilitas).

- **Visual Identity & Theme**:
  - *Aesthetic Direction*: Modern Campus Utility — bersih, terstruktur, cepat dipindai satu tangan, dengan kehangatan khas FIK UPNVJ.
  - *Color Palette & Mood (Aturan 60-30-10)*:
    - **60% Kanvas Dominan**: Putih bersih (`#FFFFFF`) dan Abu-abu Alabaster dingin (`#F8FAFC`) untuk latar gulir konten.
    - **30% Permukaan Struktural**: Kartu putih dengan hairline border (`#E2E8F0`), permukaan sekunder (`#F1F5F9`), teks utama Slate Gelap (`#0F172A`), dan teks sekunder (`#475569`).
    - **10% Aksen Oren Ikonik FIK**: Oren Primer (`#EA580C`) untuk CTA utama, tab aktif, dan indikator utama; Oren Hangat (`#F97316`) untuk sorotan gradien/ikon; Tint Oren Lembut (`#FFF7ED`) dengan tepi `#FED7AA` untuk kartu sorotan aktif; serta warna semantik berpasangan teks+ikon (Hijau Zamrud untuk *Selesai/Disetujui*, Kuning Amber untuk *Mendekati Estimasi/Menunggu*, Merah Bata untuk *Terlambat/Ditolak*).
  - *Typography & Hierarchy*:
    - Display & Judul Layar: `Plus Jakarta Sans` (SemiBold 600 / Bold 700, `text-wrap: balance`).
    - Teks Isi & Formulir: `DM Sans` (Regular 400 / Medium 500, nyaman dibaca di layar mobile).
    - Kode Tiket, Tanggal, & Angka Antrean: `JetBrains Mono` dengan `tabular-nums` agar sejajar rapi.
  - *Component Styling & Layout (Mobile-Touch Ergonomics)*:
    - **Zona Jangkauan Jempol**: Navigasi utama berupa *Fixed Bottom Tab Bar* (4 tab kontekstual per peran, tinggi 64px) dengan target sentuh minimum `44×44px`; *Sticky Top App Bar* ringkas (`52px`) agar gabungan elemen fixed selalu di bawah batas 15% tinggi layar.
    - **Bottom Sheet Interaktif**: Formulir ubah status, catatan revisi wajib, penolakan pimpinan, dan pratinjau unduhan surat tampil sebagai *Bottom Sheet* (`rounded-t-3xl` dengan *drag handle*).
    - **Disiplin Anti-Slop & Zero-Pill**: Metadata daftar (nomor tiket, tanggal pengajuan, program studi, waktu estimasi) ditampilkan sebagai teks rapi tanpa kapsul pil bertumpuk, dipisahkan karakter `·`. Tanpa garis aksen tebal di sisi kiri (`border-l-4`), tanpa titik status berkedip, dan maksimal 1 tingkat elevasi kartu.

- **Interactive Feedback & Motion**:
  - Transisi halaman dan kemunculan *Bottom Sheet* menggunakan kurva halus `cubic-bezier(0.16, 1, 0.3, 1)` berdurasi `150ms–200ms` (hanya properti `transform` dan `opacity`).
  - Umpan balik instan berupa *toast* konfirmasi untuk setiap pengiriman tiket, unggah revisi, pesan baru, dan pembaruan status, plus *empty state* informatif ketika hasil filter kosong.

---

### 3. Key Product Decisions & Trade-Offs

- **Decision 1: Penyimpanan State Lintas Peran di Klien + `localStorage`**
  - *Chosen Approach*: Menggunakan state aplikasi reaktif terpusat yang tersimpan ke `localStorage` dengan data awal realistis sesuai persona PRD (*Andini*, *Dika*, *Putri*, *Bu Fitri*, dan *Pimpinan*) serta tombol *Reset Data Demo*.
  - *Why*: Sesuai catatan PRD §5.8.2 bahwa prototipe tidak mewajibkan backend produksi selama dua alur utama dapat didemonstrasikan secara utuh. Dengan state terpusat, pengajuan yang dibuat oleh Mahasiswa langsung masuk ke antrean Admin dan dapat diteruskan ke Pimpinan secara real-time saat berpindah peran.
  - *Alternatives Considered*: Backend database penuh atau data statis terpisah per halaman. Data statis akan memutus alur end-to-end (mis. revisi dari Admin tidak muncul di Mahasiswa), sedangkan backend database menambah kompleksitas tanpa diminta oleh pengguna.

- **Decision 2: Bingkai HP Simetris dengan Panel Pendamping Kontekstual di Desktop**
  - *Chosen Approach*: Pada viewport `md`/`lg`, aplikasi menampilkan bingkai smartphone `390×844` di area utama yang didampingi panel kontrol ringkas (Switcher Peran & Persona cepat, Status Jam Operasional TU langsung, serta Pintasan Skenario Uji PRD seperti P1–P3) agar desktop tidak kosong melompong; sedangkan pada layar `< 768px`, bingkai otomatis dilepas menjadi tampilan mobile layar penuh (`100dvh`).
  - *Why*: Memenuhi permintaan eksplisit pengguna sekaligus menjaga ergonomi presentasi dan *usability testing* di desktop maupun ponsel nyata.

- **Decision 3: Simulasi Waktu & Hari Kerja untuk Menguji Pengingat & Keterlambatan (F09–F10)**
  - *Chosen Approach*: Menyertakan data tiket contoh yang sudah berada di Hari Kerja ke-3 (`Mendekati Estimasi`), Hari Kerja ke-5 (`Terlambat dari Estimasi`), serta status `Menunggu Diproses` H+1/H+3/H+7, sekaligus fungsi perhitungan hari kerja dinamis yang mengecualikan Sabtu–Minggu, daftar hari libur dari Kalender Admin (F10), dan menjeda durasi selama status `Perlu Revisi`.
  - *Why*: Membuat aturan bisnis kompleks di PRD (estimasi 3–4 hari kerja, jeda revisi, dan pengingat admin) benar-benar terlihat dan dapat diuji langsung.

---

### 4. Technical Architecture & Data Strategy

- **Architecture & Component Diagram**:

```
┌─────────────────────────────────────────────────────────────────────────┐
│  Desktop Companion Shell (lg+) / Full-Screen Mobile Viewport (< md)     │
│  ┌───────────────────────────────┐  ┌────────────────────────────────┐  │
│  │  Demo Control Panel (lg+)     │  │  Mobile App Shell (390×844)    │  │
│  │  • Role & Persona Switcher    │  │  ┌──────────────────────────┐  │  │
│  │  • Live TU Operational Status │  │  │ Top App Bar (52px)       │  │  │
│  │  • Scenario Quick-Jumps       │  │  │ Back/Brand · Title · Notif│  │  │
│  │  • Reset Seed Data            │  │  └──────────────────────────┘  │  │
│  └───────────────────────────────┘  │  ┌──────────────────────────┐  │  │
│                                     │  │ Scrollable View Router   │  │  │
│  ┌───────────────────────────────┐  │  │ • Auth & Email Verif     │  │  │
│  │  Central Reactive Store       │  │  │ • Home / Dashboard       │  │  │
│  │  (React Context + localStorage│  │  │ • Katalog & Form Surat   │  │  │
│  │  ──────────────────────────── │  │  │ • Peminjaman Fasilitas   │  │  │
│  │  • Users & Active Session     │◄─┼─►│ • Detail Tiket + Revisi  │  │  │
│  │  • Service Catalog (4 Groups) │  │  │   + Chat + Unduh Surat   │  │  │
│  │  • Letter & Facility Tickets  │  │  │ • Admin Queue & Kalender │  │  │
│  │  • Facility Inventory         │  │  │ • Admin Inventaris       │  │  │
│  │  • TU Calendar & Holidays     │  │  │ • Pimpinan Approval      │  │  │
│  │  • Notifications & Email Log  │  │  └──────────────────────────┘  │  │
│  └───────────────────────────────┘  │  ┌──────────────────────────┐  │  │
│                                     │  │ Bottom Tab Bar (64px)    │  │  │
│                                     │  │ Role-Specific 4 Tabs     │  │  │
│                                     │  └──────────────────────────┘  │  │
│                                     └────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────┘
```

- **Data Model & State**:
  - **Users & Auth**: Akun per pengguna (`id`, `name`, `email`, `nim/nip`, `prodi`, `role: mahasiswa | admin | pimpinan`, `organization`, `isActive`, `isVerified`), plus kode verifikasi email 6 digit.
  - **Tickets (Surat & Fasilitas)**: Nomor unik (`SGP-SUR-...` / `SGP-FAS-...`), pemohon, kategori layanan / fasilitas, kategori pemohon (*Ormawa*, *KSM*, *Mahasiswa*), payload form dinamis, daftar lampiran & versi revisi (`v1`, `v2`), status (8 status resmi PRD), log riwayat perubahan status + timestamp, waktu tunggu revisi terpisah (`revisionPausedAt`, `revisionWaitMs`), thread percakapan per tiket, dan file surat selesai (khusus surat).
  - **Facility Inventory**: Daftar 9 fasilitas/peralatan awal sesuai tabel PRD §5.7 (*Selasar*, *Ruang Kelas*, *Digi Lab*, *Ruang Podcast*, *Radio*, *Speaker*, *Mikrofon*, *TV*, *Bangku Cadangan*) dengan `maxCapacity` / `stockCount` dan toggle `isActive`.
  - **TU Schedule & Holidays**: Jadwal Senin–Kamis & Jumat (jam buka, tutup, istirahat) serta array tanggal libur nasional/fakultas untuk kalkulasi hari kerja dan penanda estimasi.
  - **Notifications**: Daftar notifikasi in-app dan log simulasi email kampus yang tertaut ke nomor tiket terkait.

- **Interactive Component & State Mapping**:
  - **Katalog & Formulir Surat**: Memilih layanan memuat checklist syarat wajib dan field dinamis yang sesuai; tombol kirim aktif setelah checklist terpenuhi dan file PDF $\le 100\text{ MB}$ tervalidasi.
  - **Booking Fasilitas**: Perubahan tanggal, jam, fasilitas, atau jumlah peserta/unit memicu validator benturan jadwal (memeriksa tiket berstatus aktif/`Disetujui`/`Menunggu Persetujuan Pimpinan`) dan batas kapasitas/stok dari Inventaris F12 secara seketika sebelum formulir dapat dikirim.
  - **Detail Tiket & Revisi**: Admin memilih status baru pada *Bottom Sheet*; memilih `Perlu Revisi` memvalidasi input catatan revisi wajib dan menjeda penghitung hari kerja TU. Di sisi Mahasiswa, tombol `Unggah Revisi` muncul dan menambahkan lampiran baru pada tiket yang sama sekaligus mengembalikan status ke `Sedang Diproses`.
  - **Persetujuan Pimpinan**: Pimpinan melihat daftar tiket `Menunggu Persetujuan Pimpinan`, menekan `Setujui` (langsung jadi `Disetujui` + notifikasi) atau `Tolak` (membuka *Bottom Sheet* alasan wajib → menjadi `Ditolak`).
  - **Unduh Surat Selesai**: Tombol unduh pada tiket berstatus `Selesai` hanya terbuka jika sesi login aktif sebagai pemilik tiket; menekan unduh membuka pratinjau dokumen surat resmi FIK UPNVJ siap cetak/simpan.
