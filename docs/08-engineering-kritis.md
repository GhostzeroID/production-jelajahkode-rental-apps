# Engineering Kritis

Bagian ini memperdalam empat area yang menentukan **keandalan** platform rental: booking, desain database, konkurensi, dan alur pembayaran.

---

## 1. Logika booking

### Anti double-booking

- Overlap waktu untuk **unit fisik yang sama** dilarang untuk booking yang **aktif** (setidaknya `paid` dan `ongoing`; definisikan juga apakah `pending` mengikat slot).
- Representasi waktu: gunakan **UTC** di backend; konversi zona ke pengguna hanya di presentation layer.

### Pemeriksaan overlap

Untuk dua interval `[start1, end1)` dan `[start2, end2)`:

**Overlap ada jika:** `start1 < end2` **dan** `start2 < end1`.

Implementasi di DB (konsep): query booking pada `inventory_unit_id` yang sama dengan kondisi overlap di atas dan status yang relevan.

### Holding untuk `pending`

Opsi umum:

1. **Redis lock + TTL** = masa tunggu pembayaran; setelah TTL, slot dilepas dan booking dibatalkan.
2. **Kolom `held_until`** pada booking + job pembersih.

Pilih satu strategi utama agar perilaku konsisten di seluruh API.

---

## 2. Desain database

### Konsistensi relasional

- **Foreign key** dari booking ke `inventory_unit` (atau ke produk jika single-unit disederhanakan).
- **Transaksi DB** (`BEGIN … COMMIT`) saat: membuat booking + mengurangi ketersediaan logis / menulis hold.

### Aman secara transaksi

Urutan yang disarankan dalam satu transaksi:

1. Lock baris inventaris/booking terkait (lihat bagian konkurensi).
2. Validasi overlap lagi di dalam transaksi.
3. Insert/update booking.
4. Commit.

### Skema minimal yang layak direnungkan

- `users`, `stores`, `products`, `inventory_units`
- `bookings` (status, `start_at`, `end_at`, `inventory_unit_id`, `user_id`, `payment_state` atau relasi ke `transactions`)
- `transactions` atau `payments` (gateway id, jumlah, status, metadata idempotensi)

---

## 3. Penanganan konkurensi

### Redis lock

- Kunci dengan kunci unik per `inventory_unit_id` + rentang hash atau per unit saja dengan mutex singkat saat commit booking.
- TTL kunci harus lebih pendek dari request timeout untuk menghindari deadlock permanen.

### Database lock

- `SELECT … FOR UPDATE` pada baris unit atau pada baris ringkasan slot untuk serialisasi permintaan bersamaan pada unit yang sama.

### Rekomendasi praktis

- Kombinasi **validasi overlap dalam transaksi** + **`FOR UPDATE`** pada unit sering cukup untuk MVP dengan traffic moderat.
- **Redis** tetap berguna untuk rate limit, session, dan distributed lock jika beberapa instance API.

---

## 4. Alur pembayaran

### Callback / webhook

- Verifikasi **tanda tangan** atau **secret** dari penyedia pembayaran.
- Jawaban endpoint harus **idempoten**: pemanggilan ulang dengan payload sama tidak boleh menggandakan efek samping.

### Sinkronisasi status

- Sumber kebenaran pembayaran: **gateway** → backend memetakan ke `booking.status` / `payment.status`.
- Jika UI redirect sukses tetapi webhook tertunda, izinkan **polling** status booking atau **retry webhook** dari penyedia.

### Kegagalan dan tepi

- Pembayaran gagal → booking tetap `pending` atau langsung `cancelled` sesuai produk.
- Refund: catat sebagai transaksi terpisah atau status refund pada entitas pembayaran; jangan menghapus riwayat.

---

## Checklist review sebelum production

| Pertanyaan | Ya/Tidak |
|------------|----------|
| Overlap booking ditest otomatis untuk unit yang sama? | |
| Webhook diverifikasi dan idempoten? | |
| Transisi status booking hanya dari use case yang sah? | |
| Waktu server konsisten (UTC) dan durasi sewa jelas (hari vs jam)? | |
| Rahasia gateway tidak ada di repository? | |

---

## Rujukan silang

- Alur bisnis: `02-alur-bisnis.md`
- Modul booking: `03-modul-dan-domain.md`
- Setup Redis & DB: `06-setup-dan-infrastruktur.md`
