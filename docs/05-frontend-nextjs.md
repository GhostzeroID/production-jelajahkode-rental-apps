# Frontend: Next.js (App Router)

Frontend menjadi **portal pelanggan**, **dashboard owner**, dan **panel admin**. Gunakan **Route Groups** untuk layout berbeda tanpa mengubah URL secara tidak perlu.

---

## Struktur folder referensi

```
rental-app-frontend/
├── app/
│   ├── (public)/               # Landing, katalog — layout umum
│   │   ├── page.tsx
│   │   ├── products/
│   │   └── product/[id]/
│   │
│   ├── (auth)/                 # Login/register — layout ringkas
│   │   ├── login/
│   │   └── register/
│   │
│   ├── dashboard/
│   │   ├── owner/              # CRUD produk, booking, toko
│   │   └── admin/              # Moderasi & konfigurasi
│   │
│   └── layout.tsx
│
├── components/
│   ├── ui/                     # Komponen dasar (button, input, card)
│   ├── layout/                 # Header, footer, sidebar dashboard
│   └── modules/                # Blok fitur (product-card, booking-form)
│
├── services/                   # Pemanggilan API terpusat
│   ├── api.ts                  # Client HTTP + interceptors (token, error)
│   ├── auth.ts
│   ├── product.ts
│   └── booking.ts
│
├── hooks/                      # useAuth, useBooking, dsb.
├── lib/                        # Helpers, format tanggal, validasi klien
├── styles/
├── public/
└── config/                     # URL API base, feature flags
```

---

## Peran route groups

| Group | Tujuan |
|-------|--------|
| `(public)` | SEO-friendly listing produk; bisa partial static/ISR sesuai kebutuhan. |
| `(auth)` | Form login/register; hindari leak layout marketing yang berat. |
| `dashboard/*` | Area terautentikasi; guard berdasarkan role (`owner`, `admin`, `customer`). |

---

## Integrasi dengan backend

1. **Satu client HTTP** di `services/api.ts`: base URL dari env (`NEXT_PUBLIC_API_URL`).
2. **Penyimpanan token** — httpOnly cookie (disarankan jika backend set cookie) atau penyimpanan aman sesuai desain auth Anda.
3. **Server Components vs Client** — listing bisa server-first; form booking dan tanggal pakai Client Component untuk interaksi.

---

## Alur halaman pelanggan (mapping ke dokumen alur bisnis)

| Langkah bisnis | Halaman / komponen |
|----------------|---------------------|
| Browse & filter | `(public)/products`, filter di query string |
| Detail produk | `(public)/product/[id]` |
| Pilih tanggal & cek availability | Modul di detail atau halaman checkout |
| Booking & bayar | Redirect ke gateway atau embedded flow |

---

## Dashboard owner

Minimal MVP:

- Daftar produk + tambah/edit.
- Daftar booking dengan filter status.
- Ringkasan transaksi sederhana (bisa fase 2 untuk grafik).

---

## Kualitas front yang selaras dengan engineering kritis

- Setelah membuat booking `pending`, tampilkan **countdown** ke expiry jika backend mengirim `expires_at`.
- Tangani **race** di UI: disable tombol "Pesan" saat request availability/booking sedang berjalan.
- Setelah webhook pembayaran, gunakan **polling singkat** atau **SSE/WebSocket** jika nanti ditambahkan untuk sinkron status real-time.
