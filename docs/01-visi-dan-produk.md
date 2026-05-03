# Visi dan Ruang Lingkup Produk

## Visi

Membangun **platform rental** yang menghubungkan **pemilik inventaris** (toko rental) dengan **pelanggan** yang menyewa barang dalam rentang waktu tertentu, dengan **booking terjamin** (tidak bentrok), **pembayaran terlacak**, dan **status sewa** yang jelas dari pemesanan hingga pengembalian.

## Persona

| Persona | Kebutuhan utama |
|---------|-----------------|
| **Pelanggan (Customer)** | Daftar/masuk, jelajahi & filter produk, pilih tanggal sewa, bayar, lacak status, beri ulasan. |
| **Pemilik toko (Owner)** | Kelola toko, produk, harga, stok, ketersediaan, terima/tolak booking, pantau transaksi. |
| **Admin platform** | Moderasi, dukungan, konfigurasi global, audit jika diperlukan. |

## Nilai yang harus dipenuhi sejak MVP

1. **Kepercayaan pada tanggal**: ketersediaan dan booking tidak boleh bentrok untuk unit fisik yang sama.
2. **Kejelasan status**: pelanggan dan pemilik memahami langkah `pending → paid → ongoing → completed` (dan keadaan gagal/batal).
3. **Integritas pembayaran**: status pembayaran disinkronkan dari penyedia pembayaran (sandbox lalu produksi).

## Batas luar (out of scope awal, bisa masuk fase berikutnya)

- Aplikasi mobile native (fase skala).
- Mesin promo kompleks multi-aturan (fase growth).
- Pembagian layanan mikro penuh sebelum produk pasar terbukti.

## Glosarium singkat

| Istilah | Arti |
|---------|------|
| **Booking** | Reservasi sewa untuk produk dalam rentang waktu. |
| **Unit / Stok** | Entitas fisik yang bisa disewa (satu SKU bisa punya banyak unit). |
| **Availability** | Ketersediaan unit pada interval waktu (overlap dengan booking lain = tidak tersedia). |
| **Deposit / Denda** | Jaminan sewa dan biaya keterlambatan pengembalian (fase 2+). |
