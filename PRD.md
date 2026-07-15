# Product Requirements Document (PRD)

## BarberHub v2

| Field | Detail |
|---|---|
| Nama Produk | BarberHub v2 |
| Versi | 2.0 |
| Tanggal | Juli 2026 |
| Platform | Progressive Web App (Mobile-first) |
| Bahasa UI | Bahasa Indonesia |

---

## 1. Latar Belakang

Barbershop skala kecil di Indonesia masih banyak yang mengelola booking secara manual (catatan kertas, WhatsApp chat, atau ingatan). Hal ini menyebabkan:

- Jadwal ganda (double booking)
- Lupa pencatatan pendapatan
- Tidak ada data riwayat pelanggan
- Sulit melacak komisi barber
- Tidak ada program loyalitas

BarberHub v2 hadir sebagai solusi **offline-first** yang berjalan sepenuhnya di browser — tidak memerlukan server, tidak memerlukan biaya hosting backend, dan tetap berfungsi tanpa koneksi internet.

---

## 2. Tujuan

1. Menyediakan sistem booking sederhana untuk barbershop kecil
2. Bekerja secara offline-first (semua data di IndexedDB)
3. Tampilan mobile-first dengan dark theme
4. Tanpa dependensi backend/server
5. Mudah di-deploy sebagai PWA gratis via GitHub Pages

---

## 3. Target Pengguna

| Persona | Kebutuhan |
|---|---|
| Pemilik barbershop | Kelola booking, lihat laporan, kelola layanan & barber |
| Barber/staff | Lihat jadwal harian, tandai booking selesai |
| Pelanggan | Booking via link yang dibagikan (view-only) |

**Asumsi:** Pengguna utama menggunakan smartphone Android/iOS dengan browser modern.

---

## 4. Fitur

### 4.1 Autentikasi & Manajemen Pengguna

| ID | Fitur | Detail |
|---|---|---|
| A-01 | Registrasi | Pendaftaran dengan nama, nomor HP, password. Pengguna pertama menjadi admin. |
| A-02 | Login | Login via nomor HP + password. Session tersimpan di localStorage. |
| A-03 | Role-based Access | Admin: akses semua fitur. Barber: hanya dashboard, jadwal, pelanggan. |
| A-04 | Manajemen Akun | Admin dapat menambah dan menghapus akun barber. |
| A-05 | Logout | Menghapus session dari localStorage. |

### 4.2 Dashboard

| ID | Fitur | Detail |
|---|---|---|
| D-01 | Statistik Hari Ini | Pendapatan, jumlah selesai, antrean, belum lunas. |
| D-02 | Antrean Menunggu | Daftar booking status menunggu dengan aksi: selesai, batal, edit, hapus, bagikan. |
| D-03 | Tombol Booking Baru | Shortcut ke form booking baru. |

### 4.3 Manajemen Booking

| ID | Fitur | Detail |
|---|---|---|
| B-01 | Buat Booking | Pilih pelanggan (telepon), layanan, barber, tanggal, jam (slot 30 menit). |
| B-02 | Edit Booking | Ubah semua field booking. |
| B-03 | Batalkan Booking | Set status `cancel`. |
| B-04 | Hapus Booking | Hapus permanen dengan konfirmasi. |
| B-05 | Selesai | Tandai status `done`, proses loyalitas stamp. |
| B-06 | Deteksi Konflik | Cegah double booking barber di jam yang sama. |
| B-07 | Autocomplete Pelanggan | Saran nomor HP dari data pelanggan yang sudah ada. |
| B-08 | Share Booking | Bagikan via WhatsApp atau Web Share API. |
| B-09 | Link Booking | Generate URL dengan parameter `?shop=ShopName`. |

### 4.4 Jadwal Harian

| ID | Fitur | Detail |
|---|---|---|
| S-01 | Filter Tanggal | Pilih tanggal untuk melihat booking. |
| S-02 | Kartu Booking | Warna border: hijau (selesai), merah (batal), biru (menunggu). |
| S-03 | Kelola Pembayaran | Toggle bayar/belum bayar, pilih metode: Tunai, Transfer, QRIS, Debit, E-Wallet. |
| S-04 | Badge Loyalty | Tampilkan "Gratis (Loyalty)" jika menggunakan stamp gratis. |

### 4.5 Laporan & Analitik

| ID | Fitur | Detail |
|---|---|---|
| R-01 | Filter Periode | Hari ini, 7 hari, 30 hari, rentang tanggal kustom. |
| R-02 | Ringkasan | Total pendapatan, jumlah transaksi, rata-rata, belum lunas. |
| R-03 | Grafik Harian | Grafik batang CSS tanpa library chart. |
| R-04 | Per-Barber | Pendapatan, jumlah transaksi, komisi per barber. |
| R-05 | Breakdown Pembayaran | Filter berdasarkan metode pembayaran. |
| R-06 | Export CSV | Download laporan sebagai file CSV (BOM untuk Excel). |

### 4.6 Manajemen Pelanggan

| ID | Fitur | Detail |
|---|---|---|
| C-01 | Daftar Pelanggan | Dengan pencarian nama/nomor HP, diurutkan kunjungan terakhir. |
| C-02 | Detail Pelanggan | Nama, catatan, jumlah kunjungan, layanan favorit, stamp loyalitas. |
| C-03 | Riwayat Booking | Daftar semua booking pelanggan. |
| C-04 | Booking untuk Pelanggan | Shortcut buat booking dari detail pelanggan. |

### 4.7 Program Loyalitas

| ID | Fitur | Detail |
|---|---|---|
| L-01 | Stamp Collection | +1 stamp saat selesaikan booking (layanan dengan flag `loyalty`). |
| L-02 | Redeem | 10 stamp = 1 layanan gratis. Auto-redeem saat booking berikutnya. |
| L-03 | Pembatalan | Jika booking dihapus, stamp dikembalikan. |

### 4.8 Manajemen Layanan

| ID | Fitur | Detail |
|---|---|---|
| SV-01 | CRUD | Nama, harga (Rp), durasi (menit), komisi barber (%), toggle loyalitas. |
| SV-02 | Default | Potong Rambut Rp25.000, Cukur+Creambath Rp40.000, Anak-anak Rp15.000, Hair Tattoo Rp35.000. |
| SV-03 | Proteksi Hapus | Tidak bisa hapus layanan yang dipakai di booking. |

### 4.9 Manajemen Barber

| ID | Fitur | Detail |
|---|---|---|
| BR-01 | CRUD | Nama, nomor HP, komisi (%). |
| BR-02 | Foto | Upload & compress otomatis (max 3 foto per barber). |
| BR-03 | Default | "Barber Utama" dengan komisi 50%. |
| BR-04 | Proteksi Hapus | Tidak bisa hapus barber yang punya booking aktif. |

### 4.10 Pengaturan

| ID | Fitur | Detail |
|---|---|---|
| ST-01 | Nama Toko | Edit nama barbershop. |
| ST-02 | Foto Toko | Upload & compress foto (max 1). |
| ST-03 | Manajemen Pengguna | Tambah/hapus akun barber. |
| ST-04 | Backup | Export semua data sebagai JSON. |
| ST-05 | Restore | Import data dari file JSON dengan validasi. |
| ST-06 | Reset | Hapus semua data (double confirmation). |

---

## 5. Arsitektur Teknis

### 5.1 High-Level Architecture

```
┌─────────────────────────────────────┐
│           index.html (SPA)          │
├─────────────────────────────────────┤
│         Vue.js 3 (Reactivity)       │
├─────────────────────────────────────┤
│           Tailwind CSS              │
├─────────────────────────────────────┤
│  store.js  │  db.js  │  sync.js    │
│  (State)   │  (IDB)  │  (Queue)    │
├─────────────────────────────────────┤
│       IndexedDB + localStorage      │
├─────────────────────────────────────┤
│   Service Worker (Workbox 6.5.4)    │
└─────────────────────────────────────┘
```

### 5.2 Data Storage

| Store | Key | Index | Keterangan |
|---|---|---|---|
| `bookings` | `id` | date, barberId, customerPhone, status | Data booking |
| `customers` | `phone` | — | Data pelanggan |
| `services` | `id` | — | Layanan barbershop |
| `barbers` | `id` | — | Data barber |
| `users` | `id` | — | Akun pengguna |
| `expenses` | `id` | — | Pengeluaran (reserved) |
| `syncQueue` | `id` | — | Antrian sinkronisasi offline |
| `images` | `id` | — | Foto barber & toko (base64) |

### 5.3 Offline Strategy

1. Semua operasi CRUD langsung ke IndexedDB
2. Operasi saat offline di-queue ke `syncQueue`
3. Saat online kembali, queue diproses ulang
4. Backup kritis ke localStorage (`bh_users_backup`, `bh_session`)
5. Service Worker precache semua aset lokal
6. CDN (Vue.js, Tailwind, Workbox) menggunakan strategi StaleWhileRevalidate

### 5.4 Keamanan

- Password di-hash dengan DJB2 (bukan kriptografi — cukup untuk use case lokal)
- XSS prevention via `escapeHtml()` pada semua input user
- Data tidak dikirim ke server manapun
- Transaksi data hanya terjadi di browser

---

## 6. User Stories

### Admin

1. Sebagai admin, saya ingin mendaftarkan akun barbershop saya agar bisa mulai mengelola booking.
2. Sebagai admin, saya ingin menambah layanan dan harga agar barber bisa memilih saat booking.
3. Sebagai admin, saya ingin menambah akun barber agar mereka bisa login dan melihat jadwal.
4. Sebagai admin, saya ingin melihat laporan pendapatan harian/mingguan/bulanan.
5. Sebagai admin, saya ingin export laporan ke CSV untuk keperluan pembukuan.
6. Sebagai admin, saya ingin backup & restore data agar tidak kehilangan data.
7. Sebagai admin, saya ingin mengatur program loyalitas untuk menarik pelanggan.

### Barber

8. Sebagai barber, saya ingin melihat jadwal booking hari ini agar saya tahu siapa yang harus dilayani.
9. Sebagai barber, saya ingin menandai booking selesai agar data pendapatan tercatat.
10. Sebagai barber, saya ingin membatalkan booking jika pelanggan tidak datang.

### Pelanggan

11. Sebagai pelanggan, saya ingin booking via link yang dibagikan agar tidak perlu datang ke toko untuk antri.

---

## 7. Non-Functional Requirements

| Aspek | Requirement |
|---|---|
| **Platform** | Mobile-first (max-width 560px), portrait-only |
| **Offline** | 100% fungsional tanpa koneksi internet |
| **Performance** | Tanpa bundler, total aset < 100KB (tidak termasuk CDN) |
| **Browser** | Chrome 80+, Firefox 78+, Edge 80+, Safari 14+ |
| **PWA** | Installable, standalone display, portrait lock |
| **Theme** | Dark mode (#0f1115 background) |
| **Accessibility** | `prefers-reduced-motion` support |
| **Data** | Semua data di browser, tidak ada server |
| **Image** | Auto-compress ke WebP/JPEG, max 800x800px, max 2MB |

---

## 8. CDN Dependencies

| Service | URL | Strategi Cache |
|---|---|---|
| Vue.js 3 | `unpkg.com/vue@3/dist/vue.global.prod.js` | StaleWhileRevalidate |
| Tailwind CSS | `cdn.tailwindcss.com` | StaleWhileRevalidate |
| Workbox 6.5.4 | `storage.googleapis.com/workbox-cdn/...` | StaleWhileRevalidate |

---

## 9. Risiko & Mitigasi

| Risiko | Dampak | Mitigasi |
|---|---|---|
| Data hilang (browser clear) | Tinggi | Export backup JSON, localStorage fallback |
| DJB2 bukan hash kriptografi | Sedang | Cukup untuk use case lokal tanpa backend |
| IndexedDB penuh | Sedang | Image compression, max file size 2MB |
| Browser tidak support PWA | Rendah | Tetap fungsional tanpa Service Worker |
| CDN tidak bisa diakses | Rendah | Precache via Service Worker |

---

## 10. Future Considerations

- Backend server untuk sync lintas device
- Multi-device login dengan auth token
- QR code untuk booking
- Integrasi pembayaran digital
- Notifikasi push untuk pengingat booking
- Mode gelap/terang
- Multi-bahasa (English, etc.)
