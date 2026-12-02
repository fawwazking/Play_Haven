# PlayHaven

Platform e-commerce untuk game fisik, konsol, aksesori, dan voucher digital. PlayHaven menyediakan katalog multi-platform, keranjang belanja, checkout dengan Midtrans Snap, perhitungan ongkos kirim, serta dashboard administrasi untuk mengelola pesanan dan stok.

[Lihat aplikasi](https://playhaven-store.vercel.app) · [Laporkan masalah](https://github.com/fawwazking/Play_Haven/issues)

## Fitur Utama

| Fitur | Deskripsi |
| --- | --- |
| Katalog multi-platform | Pilihan game untuk PlayStation, Xbox, dan Nintendo dengan varian kondisi baru, bekas, dan preorder. |
| Keranjang belanja | Panel keranjang dengan penyimpanan lokal agar pilihan produk tetap tersedia saat halaman dimuat ulang. |
| Pembayaran | Integrasi Midtrans Snap dalam mode sandbox untuk simulasi transaksi. |
| Notifikasi pembayaran | Verifikasi signature SHA-512 pada webhook Midtrans untuk memperbarui status pesanan dan menangani pengembalian stok saat transaksi dibatalkan. |
| Ongkos kirim | Integrasi RajaOngkir untuk pilihan layanan, biaya, dan estimasi pengiriman. |
| Ringkasan pesanan | Halaman setelah checkout dengan rincian produk, biaya, status, dan kode QR invoice. |
| Akun dan administrasi | Registrasi, login berbasis token, serta akses admin untuk mengelola pesanan, stok, dan pengguna. |
| Dukungan pelanggan | Akses WhatsApp dari antarmuka aplikasi. |
| Katalog cadangan | Data katalog statis untuk menjaga tampilan produk ketika backend tidak dapat diakses. |

## Preview

### Beranda

<img src="docs/screenshots-home.png" alt="Beranda PlayHaven dengan banner dan katalog game" width="900">

### Checkout

<div align="center">
  <img src="docs/screenshots-checkout.png" alt="Checkout Midtrans" width="720">
  <p><em>Dark mode — form alamat, RajaOngkir JNE REG, 4 item, total Rp 2.640.000, tombol <strong>💳 Bayar via Midtrans Snap</strong> aktif.</em></p>
</div>

### Pembayaran Midtrans Snap

<div align="center">
  <img src="docs/screenshots-snap-modal.png" alt="Pilihan metode pembayaran pada Midtrans Snap" width="560">
  <p><em>Payment popup Midtrans Snap: total, order ID + countdown 24 jam, pilihan metode (BCA VA, QRIS GoPay/ShopeePay, Card, VA +6).</em></p>
</div>

### Panduan Pembayaran

<div align="center">
  <img src="docs/screenshots-payment-guide.png" alt="Panduan metode dan alur pembayaran PlayHaven" width="900">
  <p><em>Dark mode — halaman <code>/metode-pembayaran</code>: alur Snap → QRIS/VA → webhook → struk.</em></p>
</div>

## Teknologi

| Komponen | Teknologi |
| --- | --- |
| Frontend | Next.js 16, React 19, TypeScript, Tailwind CSS 4 |
| Backend | Django 6.1, Django REST Framework |
| Database | PostgreSQL, dengan konfigurasi koneksi melalui `dj-database-url` |
| Pembayaran | Midtrans Snap |
| Pengiriman | RajaOngkir |
| Deployment | Konfigurasi Vercel tersedia untuk frontend dan backend |

## Struktur Proyek

```text
Play_Haven/
├── frontend/
│   └── src/
│       ├── app/          # Halaman dan routing Next.js
│       ├── components/   # Komponen antarmuka
│       ├── context/      # State autentikasi, keranjang, dan pengaturan
│       ├── data/         # Katalog dan data wilayah cadangan
│       ├── hooks/        # Hook pemilihan wilayah
│       ├── lib/          # Utilitas API dan autentikasi
│       └── types/        # Tipe data katalog
├── backend/
│   ├── api/              # Entrypoint deployment
│   ├── catalog/          # Model, API, dan seed katalog
│   ├── core/             # Konfigurasi Django dan autentikasi
│   ├── orders/           # Pesanan, pembayaran, pengiriman, dan API admin
│   └── manage.py
└── docs/                 # Screenshot aplikasi
```

Frontend berkomunikasi dengan backend melalui REST API dengan prefix `/api/v1/`.

## Menjalankan Secara Lokal

Siapkan Git, Node.js beserta npm, Python yang kompatibel dengan dependensi di `backend/requirements.txt`, serta database PostgreSQL yang mendukung SSL. Integrasi pembayaran dan pengiriman memerlukan kredensial Midtrans Sandbox dan RajaOngkir.

### 1. Clone Repositori

```bash
git clone https://github.com/fawwazking/Play_Haven.git
cd Play_Haven
```

### 2. Siapkan Backend

Dari direktori utama proyek:

```bash
cd backend
python -m venv .venv
```

Aktifkan virtual environment sesuai sistem operasi:

```powershell
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
```

```bash
# Linux / macOS
source .venv/bin/activate
```

Instal dependensi:

```bash
pip install -r requirements.txt
```

Buat file `backend/.env` dengan konfigurasi berikut dan ganti nilai contoh menggunakan kredensial Anda:

```dotenv
SECRET_KEY=replace-with-a-random-secret-key
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1
DATABASE_URL=postgresql://username:password@database-host:5432/playhaven
CORS_ALLOWED_ORIGINS=http://localhost:3000

MIDTRANS_SERVER_KEY=SB-Mid-server-...
MIDTRANS_CLIENT_KEY=SB-Mid-client-...
MIDTRANS_IS_PRODUCTION=False

RAJAONGKIR_API_KEY=your-rajaongkir-api-key
RAJAONGKIR_ORIGIN_SUBDISTRICT=575
```

Sesuaikan nilai asal pengiriman dengan konfigurasi RajaOngkir Anda. Backend saat ini menggunakan endpoint RajaOngkir Starter dan meneruskan nilai `RAJAONGKIR_ORIGIN_SUBDISTRICT` sebagai parameter `origin`.

Jalankan migrasi, isi katalog awal, dan buat akun administrator:

```bash
python manage.py migrate
python manage.py seed_catalog
python manage.py createsuperuser
python manage.py runserver
```

Backend tersedia di `http://127.0.0.1:8000`, dengan Django Admin di `http://127.0.0.1:8000/admin/`.

### 3. Siapkan Frontend

Buka terminal baru, lalu jalankan dari direktori utama proyek:

```bash
cd frontend
npm install
```

Buat file `frontend/.env.local`:

```dotenv
NEXT_PUBLIC_API_URL=http://127.0.0.1:8000
NEXT_PUBLIC_MIDTRANS_CLIENT_KEY=SB-Mid-client-...
NEXT_PUBLIC_MIDTRANS_SNAP_URL=https://app.sandbox.midtrans.com/snap/snap.js
```

Gunakan client key dari proyek Midtrans yang sama dengan backend. Simpan server key hanya pada konfigurasi backend.

```bash
npm run dev
```

Frontend tersedia di `http://localhost:3000`. Dashboard administrasi tersedia di `/admin-dashboard` setelah login menggunakan akun admin.

## Alur Pembayaran

1. Pelanggan mengisi data pengiriman dan mengirim pesanan ke `POST /api/v1/orders/create/`.
2. Backend memvalidasi stok, membuat pesanan, dan meminta token transaksi Midtrans Snap.
3. Frontend menampilkan pilihan pembayaran melalui Midtrans Snap.
4. Midtrans mengirim notifikasi ke `POST /api/v1/payments/webhook/`.
5. Backend memverifikasi signature dan memperbarui status pesanan. Pembatalan, penolakan, atau kedaluwarsa transaksi memicu pengembalian stok.
6. Halaman `/order-success?order=PH-XXXXXX` menampilkan ringkasan pesanan.

Untuk menerima notifikasi saat pengembangan lokal, gunakan URL backend publik yang dapat dijangkau Midtrans dan arahkan URL notifikasi ke endpoint webhook di atas. Konfigurasi contoh menggunakan mode sandbox untuk pengujian pembayaran.

## Pengembangan

Perintah berikut dijalankan dari direktori `frontend/`:

| Perintah | Fungsi |
| --- | --- |
| `npm run dev` | Menjalankan server pengembangan. |
| `npm run lint` | Memeriksa kode dengan ESLint. |
| `npm run build` | Membuat build produksi. |
| `npm start` | Menjalankan hasil build produksi. |

Untuk penyesuaian proyek:

- **Identitas visual:** `frontend/src/components/Header.tsx` dan `frontend/src/app/globals.css`.
- **Data katalog awal:** `backend/catalog/management/commands/seed_catalog.py`.
- **Integrasi pembayaran dan pengiriman:** `backend/orders/views.py`.
- **Konfigurasi deployment backend:** `backend/vercel.env.example`.

## Pengembang

Dikembangkan oleh [Fawwaz Wijdan](https://github.com/fawwazking).

## Ketentuan Penggunaan

Penggunaan proyek ini dibatasi untuk keperluan nonkomersial.
