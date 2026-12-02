# Next.js Frontend — PlayHaven

Frontend dari [Play_Haven](https://github.com/fawwazking/Play_Haven). Lihat [README root](../README.md) untuk arsitektur, screenshot, dan setup lengkap.

## Setup Lokal

```bash
npm install
cp .env.local.example .env.local   # atau isi manual
npm run dev                        # http://localhost:3000
```

## `.env.local` (minimal)

| Var | Contoh |
|---|---|
| `NEXT_PUBLIC_API_URL` | `http://127.0.0.1:8000` |
| `NEXT_PUBLIC_MIDTRANS_CLIENT_KEY` | `SB-Mid-client-...` |
| `NEXT_PUBLIC_MIDTRANS_SNAP_URL` | `https://app.sandbox.midtrans.com/snap/snap.js` |

## Struktur

- `src/app/` — App Router routes (`/`, `/games`, `/checkout`, `/order-success`, `/metode-pembayaran`, `/admin-dashboard`, `/login`, `/register`)
- `src/components/` — Header, Footer, CartDrawer, WhatsAppFloating, AuthModal, OrderStruk, ServiceBannerGrid
- `src/context/` — `CartContext`, `AuthContext`
- `src/hooks/` — `useRegion` (RajaOngkir provinces/cities)
- `src/lib/api.ts` — `apiUrl`, `authHeaders`, `AUTH_TOKEN_KEY`
- `src/data/staticGames.json` — fallback saat backend offline

## Deploy

Live di [playhaven-store.vercel.app](https://playhaven-store.vercel.app). Konfigurasi Vercel: `rootDirectory=frontend` di `vercel.json` root, dan semua `NEXT_PUBLIC_*` diisi di Vercel Environment Variables.
