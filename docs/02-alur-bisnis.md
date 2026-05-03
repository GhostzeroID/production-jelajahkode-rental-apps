# Alur Bisnis

Dokumen ini merangkum **alur pelanggan**, **alur pemilik toko**, dan **alur sistem** agar tim produk dan engineering selaras.

---

## 1. Alur pelanggan (Customer flow)

1. **Registrasi / login** — akun dengan peran `customer` (atau multi-peran jika didukung).
2. **Jelajahi katalog rental** — daftar produk dengan informasi dasar (nama, foto, harga, lokasi toko).
3. **Filter & sort** — kategori, lokasi (kota/wilayah), rentang harga, opsional urutan (harga, terbaru).
4. **Pilih produk** — halaman detail: deskripsi, syarat, foto, kebijakan toko.
5. **Pilih periode sewa** — tanggal mulai dan selesai (waktu jika diperlukan untuk sewa harian/jam).
6. **Cek ketersediaan** — permintaan ke backend; hasil: tersedia / tidak / alternatif tanggal (opsional).
7. **Buat booking** — status awal **`pending`**; stok/unit dapat dikunci sementara (holding) sesuai kebijakan produk.
8. **Pembayaran** — gateway sandbox/production; setelah sukses callback → status **`paid`**.
9. **Pengambilan / aktivasi sewa** — menurut aturan bisnis (ambil di tokoonline digital): status **`ongoing`**.
10. **Penyelesaian** — pengembalian barang diverifikasi pemilik atau sistem: **`completed`**.
11. **Ulasan** — rating dan komentar (biasanya setelah `completed`, sesuai kebijakan modul review).

### Edge case pelanggan

- **Tidak bayar dalam batas waktu** → auto-cancel (fase 2 atau MVP jika waktu tunggu pendek).
- **Batalkan sebelum bayar** → booking dibatalkan, slot dilepas.
- **Batalkan setelah bayar** — kebijakan refund harus didefinisikan (manual atau otomatis parsial).

---

## 2. Alur pemilik toko (Owner flow)

1. **Registrasi sebagai owner** — verifikasi identitas/bisnis sesuai kebutuhan regulasi (bisa bertahap).
2. **Buat profil toko rental** — nama, alamat, jam operasional, kontak.
3. **Tambah produk** — nama, kategori, foto, deskripsi, SKU/jenis unit.
4. **Atur harga & stok** — harga per periode (harian/mingguan), jumlah unit fisik per varian jika ada.
5. **Atur ketersediaan** — kalender blokir per unit, maintenance, atau aturan global toko.
6. **Terima booking masuk** — daftar booking `pending` / `paid` sesuai desain alur Anda.
7. **Konfirmasi atau tolak** — untuk booking yang memerlukan persetujuan manual; tolak dengan alasan jika perlu.
8. **Perbarui status barang/sewa** — misalnya siap diambil, sedang dipinjam, dikembalikan.
9. **Pantau transaksi** — daftar, filter, ringkasan pendapatan (dashboard owner).

---

## 3. Alur sistem (System flow)

Alur ini menjembatani backend, pembayaran, dan penjadwalan.

| Langkah | Perilaku |
|---------|----------|
| **Validasi booking** | Tanggal valid, durasi sesuai minimum/maksimum, produk aktif, toko aktif. |
| **Kunci stok (anti double-book)** | Satu unit tidak boleh overlap dua booking aktif `paid`/`ongoing`; untuk `pending`, bisa pakai hold dengan TTL. |
| **Overlap waktu** | Query atau logika eksplisit: interval `[start, end)` tidak boleh bertabrakan untuk unit yang sama. |
| **Callback pembayaran** | Verifikasi tanda tangan/webhook, idempotensi, update booking + catat transaksi keuangan. |
| **Auto cancel** | Job terjadwal: booking `pending` melewati batas → `cancelled`, lepas kunci/hold. |
| **Denda keterlambatan** | Setelah `scheduled_end`, hitung delta hari/jam × tarif denda (konfigurasi per produk/toko). |

### Urutan status booking (referensi)

```
pending → paid → ongoing → completed
           ↓         ↓
      cancelled  cancelled (sesuai kebijakan)
```

Sesuaikan nama status dengan enum di backend; yang penting **transisi jelas** dan **hanya transisi yang sah** yang diizinkan dari use case.

---

## Diagram alur ringkas (pelanggan)

```mermaid
flowchart LR
  A[Daftar/Login] --> B[Jelajah & Filter]
  B --> C[Pilih Produk]
  C --> D[Pilih Tanggal]
  D --> E{Cek Availability}
  E -->|Ya| F[Booking pending]
  E -->|Tidak| D
  F --> G[Bayar]
  G --> H[paid]
  H --> I[ongoing]
  I --> J[completed]
  J --> K[Review]
```
