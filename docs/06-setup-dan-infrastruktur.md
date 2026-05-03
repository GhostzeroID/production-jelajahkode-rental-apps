# Setup dan Infrastruktur

Panduan ini merangkum **inisialisasi proyek**, **database**, **Redis**, dan **Docker** agar onboarding developer konsisten.

---

## 1. Inisialisasi backend (Go)

```bash
mkdir rental-app-backend && cd rental-app-backend
go mod init rental-app   # atau path module sesuai repo Anda, mis. github.com/org/rental-app-backend
```

Dependensi contoh (sesuaikan versi):

```bash
go get github.com/gin-gonic/gin
go get gorm.io/gorm
go get gorm.io/driver/postgres
go get github.com/redis/go-redis/v9
```

> Catatan: paket Redis resmi untuk Go baru adalah `github.com/redis/go-redis/v9` (bukan `go-redis/redis/v8` kecuali Anda memang men-stabilkan versi lama).

---

## 2. Inisialisasi frontend (Next.js)

```bash
npx create-next-app@latest rental-app-frontend
```

Disarankan: **TypeScript**, **App Router**, **ESLint**, struktur `src/` opsional sesuai preferensi tim.

---

## 3. PostgreSQL

- **Database:** `rental_app` (atau nama konsisten dengan `.env`).
- Buat user dengan hak terbatas untuk aplikasi (bukan superuser `postgres` di produksi).

Variabel lingkungan contoh:

```env
POSTGRES_HOST=localhost
POSTGRES_PORT=5432
POSTGRES_USER=rental_app
POSTGRES_PASSWORD=<kuat>
POSTGRES_DB=rental_app
DATABASE_URL=postgres://rental_app:<password>@localhost:5432/rental_app?sslmode=disable
```

---

## 4. Redis

Digunakan untuk: **distributed lock**, **cache**, **session/token blocklist**, **rate limit**, **job deduplication**.

```env
REDIS_ADDR=localhost:6379
REDIS_PASSWORD=
```

---

## 5. Docker Compose (referensi)

Versi Compose modern tidak memerlukan `version:` di atas file; layanan bisa seperti berikut:

```yaml
services:
  app:
    build: .
    ports:
      - "8080:8080"
    depends_on:
      - db
      - redis
    environment:
      DATABASE_URL: postgres://postgres:secret@db:5432/rental_app?sslmode=disable
      REDIS_ADDR: redis:6379

  db:
    image: postgres:15
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: secret
      POSTGRES_DB: rental_app
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data

  redis:
    image: redis:7
    ports:
      - "6379:6379"

volumes:
  pgdata:
```

Sesuaikan **nama service** (`db` vs `postgres`) dengan referensi di `DATABASE_URL` aplikasi.

---

## 6. Migrasi skema

- Simpan migrasi di folder `migrations/` (SQL mentah atau tool seperti golang-migrate).
- Jalankan migrasi sebagai langkah CI/CD sebelum atau bersamaan deploy aplikasi.

---

## 7. Checklist lingkungan pengembangan

| Item | Status |
|------|--------|
| Go & Node terpasang | |
| PostgreSQL jalan | |
| Redis jalan | |
| `.env` diisi (tidak commit rahasia) | |
| Migrasi DB sukses | |
| Backend health endpoint merespons | |
| Frontend mengarah ke API dev | |

---

## 8. Keamanan dasar

- Jangan commit `.env` berisi rahasia produksi; gunakan `.env.example` tanpa nilai sensitif.
- Gunakan **HTTPS** di staging/production.
- Webhook pembayaran: verifikasi **tanda tangan** dan **idempotensi** (lihat dokumen engineering kritis).
