# Backend: Go dengan Clean Architecture

Struktur berikut memisahkan **domain**, **use case**, **repository**, **delivery (HTTP)**, dan **infrastruktur** agar pengujian dan penggantian implementasi (misalnya dari Gin ke framework lain) lebih mudah.

---

## Struktur folder referensi

```
rental-app-backend/
├── cmd/
│   └── main.go                 # Entry point, wiring dependency
│
├── internal/
│   ├── domain/                 # Entitas murni, error domain, interface repository (opsional di sini atau di usecase)
│   │   ├── user.go
│   │   ├── product.go
│   │   ├── booking.go
│   │   ├── inventory.go
│   │   └── transaction.go
│   │
│   ├── usecase/                # Logika aplikasi; bergantung pada interface, bukan implementasi DB
│   │   ├── auth_usecase.go
│   │   ├── product_usecase.go
│   │   ├── booking_usecase.go
│   │   └── payment_usecase.go
│   │
│   ├── repository/             # Implementasi akses data (GORM, pgx, dll.)
│   │   ├── user_repository.go
│   │   ├── product_repository.go
│   │   ├── booking_repository.go
│   │   └── inventory_repository.go
│   │
│   ├── delivery/
│   │   └── http/
│   │       ├── handler/
│   │       │   ├── auth_handler.go
│   │       │   ├── product_handler.go
│   │       │   ├── booking_handler.go
│   │       │   └── payment_handler.go
│   │       └── router.go
│   │
│   └── infrastructure/
│       ├── database/
│       ├── redis/
│       ├── config/
│       └── logger/
│
├── pkg/                        # Kode reusable yang *bukan* rahasia bisnis inti
│   ├── utils/
│   └── middleware/
│
├── migrations/
├── docker/
├── .env
├── go.mod
└── README.md
```

---

## Lapisan dan aturan

| Lapisan | Isi | Bergantung pada |
|---------|-----|-----------------|
| **domain** | Struct entitas, invariant dasar, tipe status | Standar library saja |
| **usecase** | Orkestrasi bisnis, validasi alur | Domain + interface repository/service |
| **repository** | Query, transaksi DB, mapping ke domain | Driver DB, domain |
| **delivery/http** | Binding JSON, status HTTP, middleware | Use case |
| **infrastructure** | Config, Redis client, logger | Framework/driver |

**Aturan praktis:** handler tidak memanggil GORM langsung; selalu lewat use case.

---

## Endpoint grup (referensi REST)

Gunakan versi API (`/api/v1/...`) sejak awal.

| Grup | Contoh endpoint |
|------|-----------------|
| Auth | `POST /auth/register`, `POST /auth/login`, `POST /auth/refresh` |
| Products | `GET /products`, `GET /products/:id`, `POST /products` (owner/admin) |
| Bookings | `POST /bookings`, `GET /bookings/:id`, `PATCH /bookings/:id/status` |
| Payments | `POST /payments/intent` atau delegasi ke gateway redirect |
| Webhooks | `POST /webhooks/payments/:provider` (verifikasi tanda tangan) |

---

## Kontrak booking di API

- **POST booking** mengembalikan booking `pending` dan jika ada **holding TTL**, sertakan `expires_at`.
- **GET availability** bisa `GET /products/:id/availability?start=&end=` atau disematkan di flow checkout.

---

## Testing

- **Unit:** domain + use case dengan mock repository.
- **Integrasi:** repository terhadap PostgreSQL test container (opsional).
- **Kontrak:** minimal satu skenario overlap booking dan satu skenario pembayaran idempotent.

---

## Catatan monorepo

Jika backend dan frontend dalam satu repo, letakkan `rental-app-backend/` dan `rental-app-frontend/` sebagai subdirektori di akar monorepo; dokumentasi ini tetap berlaku per folder.
