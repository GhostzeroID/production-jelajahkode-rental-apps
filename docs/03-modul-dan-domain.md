# Modul dan Domain

Modul di bawah ini membagi tanggung jawab sistem. Implementasi bisa satu layanan monolitik dulu; batas modul memudahkan ekstraksi mikroservis di fase skala.

---

## Peta modul

| Modul | Tanggung jawab utama |
|-------|----------------------|
| **Auth** | Registrasi, login, refresh token, logout, reset kata sandi (opsional MVP). |
| **User** | Profil pengguna, preferensi, verifikasi kontak. |
| **Store (Rental Owner)** | CRUD toko, pengaturan operasional, kebijakan sewa. |
| **Product** | Katalog produk: metadata, harga dasar, visibility, kategori. |
| **Inventory** | Unit fisik, SKU, serial (opsional), kalender blokir per unit. |
| **Booking** | **Kritis**: lifecycle booking, overlap check, hold/kunci, transisi status. |
| **Payment** | Integrasi gateway, intent pembayaran, callback, rekonsiliasi. |
| **Review** | Rating/komentar pasca-sewa, moderasi dasar. |
| **Notification** | Email, WA, push — template dan antrian pengiriman. |
| **Admin** | Moderasi pengguna/toko/produk, laporan, konfigurasi platform. |

---

## Booking Module (kritis)

Booking menjadi **inti domain rental berbasis waktu**.

**Tanggung jawab:**

- Membuat booking dengan validasi tanggal dan kuota unit.
- Mencegah double booking pada unit yang sama (lihat dokumen engineering kritis).
- Mengkoordinasikan dengan Payment untuk transisi `pending` → `paid`.
- Mendukung pembatalan dan kebijakan refund (setidaknya hook untuk fase berikutnya).

**Antarmuka ke modul lain:**

- **Inventory** — daftar unit yang bisa dialokasikan untuk interval tertentu.
- **Product** — aturan harga, deposit, durasi minimum.
- **Payment** — eksternal id, jumlah, status.
- **Notification** — event booking dibuat, dibayar, dibatalkan.

---

## Inventory vs Product

| Konsep | Penjelasan |
|--------|------------|
| **Product** | Apa yang ditampilkan di katalog (contoh: "Kamera DSLR Kit A"). |
| **Inventory / Unit** | Instance fisik yang disewakan (contoh: unit #1, #2); overlap dicek per **unit**. |

Jika satu produk hanya punya satu unit implisit, Anda bisa menyederhanakan dengan satu baris inventaris default — tetap pertahankan konsep interval waktu di lapisan booking.

---

## Admin vs Owner

- **Owner** mengelola **toko dan inventaris miliknya**.
- **Admin** mengelola **platform**: suspend akun, kelola kategori global, override darurat (sesuai kebijakan).

---

## Dependensi antar-modul (arah data)

```
Auth ──► User
User ──► Store (owner)
Store ──► Product ──► Inventory
Product + Inventory ──► Booking ◄──► Payment
Booking ──► Review
Booking / Payment ──► Notification
Admin ──► (semua entitas untuk moderasi)
```

Gunakan diagram ini sebagai panduan dependensi use case, bukan sebagai diagram deployment.
