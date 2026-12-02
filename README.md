# 🎮 PlayHaven — Toko Game Fisik, Konsol & Voucher Digital

**PlayHaven** adalah e-commerce lengkap untuk kaset game Blu-ray/Disc (BD) multi-platform, konsol, aksesoris, dan voucher digital. Dibangun sebagai final project mata kuliah E-Commerce (Semester 5) oleh **Fawwaz Wijdan (Hqiraa)** & **Yafi Nur Firos**.

- 🏠 **Live:** [playhaven-store.vercel.app](https://playhaven-store.vercel.app)
- 🔌 **Backend:** [playhaven-backend (Vercel)](https://github.com/fawwazking/Play_Haven)
- 🧩 **Frontend / Backend** terdeselerisasi, komunikasikan via REST API versioned.

---

## ✨ Fitur Utama

| Fitur | Detail |
|---|---|
| 🛍️ **Katalog Multi-Platform** | 88 judul game & 200+ varian fisik di 7 platform (PS3/4/5, Xbox One/S, Nintendo Switch, Wii). Parent `Game` + `GameVariant` (Baru / Bekas / Preorder) dengan konsol picker dinamis. |
| 💳 **Payment Gateway — Midtrans Snap** | Checkout via **Midtrans Snap Sandbox**. Backend `snap.create_transaction()` → frontend `window.snap.pay(token)` → popup QRIS / Virtual Account (BCA, Mandiri, BRI, dll). |
| 🔄 **Webhook Payment Verifikasi** | `POST /orders/payments/webhook/` validasi **SHA-512 signature** dari Midtrans, transisi status `PENDING → PAID` atomik, stok otomatis dipotong/restored. |
| 🚚 **Cek Ongkir Realtime — RajaOngkir** | Integrasi [RajaOngkir Starter](https://rajaongkir.com) untuk JNE/TIKI/POS: harga & estimasi H berdasarkan berat, courier, dan kota/kabupaten tujuan. |
| 🧾 **Struk & Invoice Setelah Pembayaran** | Halaman `/order-success?order=PH-XXXXXX` menampilkan item snapshot, rincian biaya, status, dan QR Code untuk invoice. |
| 🔐 **Auth & RBAC Dual-Role** | `/api/v1/auth/register` + `login` token-based. Admin dashboard di `/admin-dashboard` di-guard role `is_staff`/`is_superuser`; customer biasa tidak akses. |
| 📦 **Quick Cart Drawer (Slide-over)** | Cart UI geser dari kanan, dipicu dari header + dual-action product buttons. State via `CartContext`, persist di `localStorage`. |
| 💬 **WhatsApp Floating Support** | `WhatsAppFloating.tsx` untuk CS langsung, terhubung ke `?order=` setelah pembayaran. |
| 🌍 **Fallback Static Catalog** | `staticGames.json` di-serve saat backend tidak terjangkau — catalog tetap ter-render di client-side. |

---

## 📸 Preview

### Beranda — Hero, Trust Strip, Grid Product

<div align="center">
  <img src="docs/screenshots-home.png" alt="PlayHaven Beranda" width="720">
  <p><em>Hero cinematic (Zelda TOTK), trust strip (Midtrans / RajaOngkir / WA CS), dan grid "Top 10 Game BD".</em></p>
</div>

### Checkout — Form Pengiriman + Payment Gateway Midtrans Snap

<div align="center">
  <img src="docs/screenshots-checkout.png" alt="Checkout Midtrans" width="720">
  <p><em>Form alamat + RajaOngkir courier + rincian biaya, diakhiri tombol <strong>💳 Bayar via Midtrans Snap</strong>.</em></p>
</div>

### Midtrans Snap — Payment Popup & Metode

<div align="center">
  <img src="docs/screenshots-snap-modal.png" alt="Midtrans Snap Modal" width="560">
  <p><em>Payment popup Midtrans Snap: total, order ID + countdown 24 jam, pilihan metode (BCA Virtual Account, QRIS GoPay/ShopeePay, Card, VA +6).</em></p>
</div>

### Panduan Metode Pembayaran (Midtrans)

<div align="center">
  <img src="docs/screenshots-payment-guide.png" alt="Pembayaran" width="720">
  <p><em>Halaman <code>/metode-pembayaran</code>: alur Snap → QRIS/VA → webhook → struk.</em></p>
</div>

---

## 🏗️ Arsitektur

```
frontend/ (Next.js 16, App Router, TypeScript)
└── src/
    ├── app/          # Routes: /, /games, /checkout, /order-success,
    │                 #         /metode-pembayaran, /admin-dashboard, /login ...
    ├── components/   # Header, Footer, CartDrawer, WhatsAppFloating, AuthModal,
    │                 # OrderStruk, ServiceBannerGrid, ...
    ├── context/      # CartContext, AuthContext
    ├── hooks/        # useRegion (RajaOngkir provinces/cities)
    ├── lib/          # api.ts (url + authHeaders), staticGames.json (fallback)
    └── data/

backend/ (Django 6 + DRF, Supabase Postgres)
└──
    ├── core/         # Settings, token-based auth, CORS
    ├── catalog/      # Game, GameVariant, Platform, seed_catalog
    ├── orders/       # Order, OrderItem, MidtransSnap, RajaOngkir,
    │                 # webhook SHA-512, admin stats, admin stock/users
    └── api/          # WSGI/ASGI entrypoint
```

### Alur Pembayaran

```
[Checkout FE] → POST /orders/create/
                ↳ backend: atomic stok, order_number PH-XXXXXX,
                           snap.create_transaction()
                ↳ FE: window.snap.pay(token)
                       → popup QRIS / VA BCA/Mandiri/BRI
                       → user bayar
[Midtrans] → POST /orders/payments/webhook/  (async)
             ↳ verifikasi signature_key = SHA-512(order_id+status_code+gross+server_key)
             ↳ capture/settlement → status PAID
             ↳ cancel/deny/expire  → stok restored
[FE] → /order-success?order=PH-XXXXXX (struk + QR invoice)
```

---

## 🚀 Cara Menjalankan

### 1. Clone & Setup

```bash
git clone https://github.com/fawwazking/Play_Haven.git
cd Play_Haven
```

### 2. Frontend (Next.js)

```bash
cd frontend
npm install
# buat .env.local
cp .env.local.example .env.local   # atau isi manual, lihat tabel di bawah
npm run dev                        # http://localhost:3000
```

### 3. Backend (Django)

```bash
cd backend
python -m venv venv
# Windows: venv\Scripts\activate  |  Linux/mac: source venv/bin/activate
pip install -r requirements.txt

# .env untuk backend
#   SECRET_KEY=<django secret>
#   DEBUG=True
#   DATABASE_URL=postgres://postgres:<pw>@localhost:5432/playhaven
#   MIDTRANS_SERVER_KEY=SB-Mid-server-...
#   MIDTRANS_CLIENT_KEY=SB-Mid-client-...
#   MIDTRANS_IS_PRODUCTION=False
#   RAJAONGKIR_API_KEY=***
#   RAJAONGKIR_ORIGIN_SUBDISTRICT=575

python manage.py migrate
python manage.py seed_catalog    # populate 88 game + 200 varian
python manage.py createsuperuser --username Hqiraa --email Fawwazwijdan19@gmail.com
python manage.py runserver       # http://127.0.0.1:8000
```

### 4. Satu-Klik (Windows)

```bash
# di root, jalankan:
run_all.bat
# → start backend :8000 & frontend :3000 di 2 terminal
```

### 5. Frontend Env (`.env.local`)

| Var | Contoh |
|---|---|
| `NEXT_PUBLIC_API_URL` | `http://127.0.0.1:8000` |
| `NEXT_PUBLIC_MIDTRANS_CLIENT_KEY` | `SB-Mid-client-...` |
| `NEXT_PUBLIC_MIDTRANS_SNAP_URL` | `https://app.sandbox.midtrans.com/snap/snap.js` |

---

## 🎨 Tech Stack

| Layer | Teknologi |
|---|---|
| Frontend | Next.js 16 (App Router) · React 19 · TypeScript · Tailwind CSS 4 · lucide-react · qrcode |
| Backend | Django 6.1 · Django REST Framework · midtransclient · requests · gunicorn/whitenoise |
| DB | PostgreSQL (Supabase) via `dj-database-url` + `psycopg2-binary` |
| Payment | **Midtrans Snap** (Sandbox) — QRIS, Virtual Account, Card, E-Wallet |
| Shipping | **RajaOngkir Starter** — JNE, TIKI, POS Indonesia |
| Deploy | Vercel (frontend + backend serverless), Supabase pooler `aws-0-ap-southeast-1.pooler:6543` |
| UI Design | Terinspirasi PlayStation Store / PSEGameShop — hero 3D box, slide-over quick cart, Rajdhani + Plus Jakarta Sans |

---

## 🔧 Kustomisasi

- **Ganti brand:** logo di `src/components/Header.tsx`, palette di `src/app/globals.css` (`--color-*`).
- **Tambah game/varian:** `backend/catalog/management/commands/seed_catalog.py` → run `python manage.py seed_catalog`.
- **Ganti payment provider:** isolasi di `backend/orders/views.py:get_midtrans_snap` — satu fungsi, dua endpoint (`create` + `webhook`).
- **Origin Ongkir:** `RAJAONGKIR_ORIGIN_SUBDISTRICT` di `backend/.env` (default `575`).

---

## 📄 Lisensi

Proyek akademik — E-Commerce Final Project Semester 5. Tidak untuk komersial.

**Credit:**
- Fawwaz Wijdan (Hqiraa, NIM 3337240058) — fullstack, Midtrans/RajaOngkir integration, UI
- Yafi Nur Firos (NIM 3337240001) — catalog & payment flow
