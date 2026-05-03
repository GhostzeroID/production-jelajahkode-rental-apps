# Panduan Pembangunan Platform Rental

Dokumen ini menjadi **indeks navigasi** untuk membangun aplikasi startup rental skala besar: backend Go (Clean Architecture), frontend Next.js, PostgreSQL, Redis, dan evolusi infrastruktur bertahap.

## Urutan baca yang disarankan

| Urutan | Dokumen | Isi ringkas |
|--------|---------|-------------|
| 1 | [01-visi-dan-produk.md](./01-visi-dan-produk.md) | Visi, persona pengguna, ruang lingkup produk |
| 2 | [02-alur-bisnis.md](./02-alur-bisnis.md) | Alur pelanggan, pemilik toko, dan sistem |
| 3 | [03-modul-dan-domain.md](./03-modul-dan-domain.md) | Modul inti dan batas tanggung jawab |
| 4 | [04-backend-go-clean-architecture.md](./04-backend-go-clean-architecture.md) | Struktur backend Go dan lapisan arsitektur |
| 5 | [05-frontend-nextjs.md](./05-frontend-nextjs.md) | Struktur Next.js App Router dan integrasi API |
| 6 | [06-setup-dan-infrastruktur.md](./06-setup-dan-infrastruktur.md) | Inisialisasi proyek, Docker, database, Redis |
| 7 | [07-roadmap-fase.md](./07-roadmap-fase.md) | MVP hingga skala (fase 1–4) |
| 8 | [08-engineering-kritis.md](./08-engineering-kritis.md) | Booking, konsistensi data, konkurensi, pembayaran |

## Prinsip dokumentasi ini

- **Satu sumber kebenaran per topik**: alur bisnis di satu file, engineering kritis di file terpisah.
- **Kompatibel dengan iterasi**: roadmap bisa diubah; struktur folder menjadi kontrak yang relatif stabil.
- **Bahasa Indonesia** untuk kejelasan tim lokal; istilah teknis (booking, callback, lock) tetap dipakai bila umum di industri.

## Repositori yang direkomendasikan

| Repo | Teknologi |
|------|-----------|
| `rental-app-backend` | Go, Gin (atau Echo), GORM, PostgreSQL, Redis |
| `rental-app-frontend` | Next.js (App Router), TypeScript |

Monorepo juga bisa dipakai; struktur folder dalam dokumen dapat disesuaikan dengan kebijakan monorepo Anda.
