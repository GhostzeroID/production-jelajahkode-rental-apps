# Roadmap Fase

Roadmap ini mengikat **nilai bisnis** dengan **cakupan teknis**. Prioritas bisa bergeser; gunakan sebagai kontrak tim, bukan janji kaku tanggal.

---

## Fase 1 — MVP (produk dapat dipakai end-to-end)

**Tujuan:** satu pelanggan dapat menyewa satu produk dengan alur bayar dan status jelas; satu pemilik dapat mengelola toko dasar.

| Fitur | Deskripsi |
|-------|-----------|
| Auth | Login/registrasi; sesi/token aman. |
| Role | `admin`, `owner`, `customer` (minimal pemisahan hak akses). |
| CRUD produk rental | Oleh owner untuk tokonya. |
| Booking dasar | Buat booking, cek availability, status lifecycle minimal. |
| Availability | Backend menolak overlap pada unit yang sama. |
| Pembayaran | Integrasi **sandbox** gateway; callback mengubah status. |
| Dashboard owner | Daftar produk & booking; aksi konfirmasi dasar jika diperlukan. |

**Definisi selesai MVP:** alur dari dokumen `02-alur-bisnis.md` dapat dilakukan dalam satu lingkungan staging tanpa manipulasi manual DB.

---

## Fase 2 — Kepercayaan & otomasi operasional

| Fitur | Deskripsi |
|-------|-----------|
| Review & rating | Setelah `completed`; opsional moderasi. |
| Notifikasi | Email dan/atau WhatsApp (template, antrian). |
| Auto cancel | Booking `pending` melewati batas waktu tanpa bayar. |
| Deposit & denda | Deposit awal; hitung denda keterlambatan pengembalian. |
| Pencarian & filter lanjut | Full-text sederhana atau indeks DB; filter gabungan. |

---

## Fase 3 — Pertumbuhan bisnis multi-aktor

| Fitur | Deskripsi |
|-------|-----------|
| Multi-store | Satu owner beberapa cabang; pemetaan inventaris per lokasi. |
| Analytics dashboard | Metrik okupansi, pendapatan, produk terlaris. |
| Promo / diskon | Kode promo, diskon persentase/nominal dengan aturan. |
| Langganan owner | Paket fitur untuk pemilik toko (freemium/pro). |

---

## Fase 4 — Skala & saluran tambahan

| Fitur | Deskripsi |
|-------|-----------|
| Pecahan layanan booking | Jika monolit menjadi bottleneck, ekstrak layanan booking + anti-contention. |
| Antrian peristiwa | Kafka/NATS/RabbitMQ untuk integrasi async dan analytics. |
| Elasticsearch | Pencarian produk kompleks, autocomplete skala besar. |
| Aplikasi mobile | Native atau hybrid untuk pelanggan dan/atau owner. |

---

## Ketergantungan antar fase

- **Fase 2** membutuhkan stabilitas booking & pembayaran dari **Fase 1**.
- **Multi-store (Fase 3)** lebih mudah jika **inventory per lokasi** sudah dipikirkan di model data sejak awal (bahkan jika UI awal satu toko).
- **Fase 4** biasanya dipicu oleh metrik (latency, throughput, tim engineering).
