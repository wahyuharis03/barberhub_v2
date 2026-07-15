# BarberHub v2

Sistem manajemen booking barbershop offline-first berbasis Progressive Web App (PWA). Dirancang untuk barbershop skala kecil di Indonesia — tanpa server, tanpa database cloud, semua data tersimpan di browser.

## Fitur Utama

### Autentikasi & Pengguna
- Registrasi & login via nomor HP + password
- Role-based access control (Admin & Barber)
- Manajemen akun barbershop (tambah/hapus)

### Manajemen Booking
- Buat, edit, batalkan, dan hapus booking
- Deteksi konflik jadwal barber
- Slot waktu 30 menit (09:00 - 20:00)
- Share booking via WhatsApp & Web Share API
- Link booking untuk dibagikan ke pelanggan

### Jadwal Harian
- Kalender harian dengan filter tanggal
- Status booking berwarna (menunggu, selesai, batal)
- Kelola pembayaran per booking (Tunai, Transfer, QRIS, Debit, E-Wallet)

### Laporan & Analitik
- Ringkasan pendapatan harian / 7 hari / 30 hari / rentang kustom
- Grafik batang pendapatan harian
- Laporan per-barber (pendapatan, komisi, jumlah transaksi)
- Breakdown metode pembayaran
- Export CSV untuk Excel

### Manajemen Pelanggan
- Daftar pelanggan dengan pencarian
- Riwayat kunjungan & booking
- Detail pelanggan: jumlah kunjungan, layanan favorit

### Program Loyalitas (Stamp)
- Kumpulkan stamp setiap booking (layanan bertanda loyalty)
- 10 stamp = 1 layanan gratis
- Auto-redeem saat booking berikutnya
- Pembatalan stamp jika booking dihapus

### Manajemen Layanan & Barber
- CRUD layanan (nama, harga, durasi, komisi, loyalitas)
- CRUD barber (nama, nomor HP, komisi, foto)
- Compress foto otomatis (WebP/JPEG, max 800x800)

### Pengaturan (Admin)
- Nama & foto barbershop
- Export & import backup (JSON)
- Reset semua data

### PWA & Offline-First
- Service Worker dengan Workbox (precache + runtime caching)
- Semua data tersimpan di IndexedDB (localStorage fallback)
- Indikator status online/offline
- Portrait-only orientation lock
- Dark theme di seluruh aplikasi

## Tech Stack

| Komponen | Teknologi |
|---|---|
| Framework | Vue.js 3 (CDN) |
| Styling | Tailwind CSS (CDN) |
| Persistensi | IndexedDB + localStorage |
| PWA | Workbox 6.5.4 Service Worker |
| Image Processing | Canvas API (compress) |
| Password Hash | DJB2 variant |
| Build Tool | Tanpa bundler (vanilla IIFE) |

## Struktur Projek

```
barberhub-v2/
├── index.html              # SPA entry point (415 baris)
├── manifest.webmanifest    # PWA manifest
├── sw.js                   # Service Worker (Workbox)
├── css/
│   └── style.css           # Base CSS + portrait lock
├── js/
│   ├── utils.js            # Utility functions
│   ├── db.js               # IndexedDB + localStorage layer
│   ├── compress.js         # Client-side image compression
│   ├── sync.js             # Offline sync queue
│   ├── store.js            # Reactive state & business logic
│   └── app.js              # Vue.js app & UI logic
└── assets/
    └── icon.svg            # App icon
```

## Cara Menjalankan

### Lokal

Buka `index.html` langsung di browser, atau gunakan local server:

```bash
# Menggunakan Python
python -m http.server 8000

# Menggunakan Node.js (npx)
npx serve .

# Menggunakan PHP
php -S localhost:8000
```

Kemudian buka `http://localhost:8000` di browser.

### Login Demo

| Field | Nilai |
|---|---|
| Nomor HP | `admin` |
| Password | `admin` |

## Browser Support

- Chrome 80+
- Firefox 78+
- Edge 80+
- Safari 14+
- Browser mobile dengan support IndexedDB

## Lisensi

MIT License
