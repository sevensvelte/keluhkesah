# Setup Lokal Keluh Kesah

## 1. Install Dependencies
```bash
npm install
```

## 2. Setup Environment Variables

Buat file `.env.local` di root project dengan isi:

```env
# Database (dari Neon)
POSTGRES_PRISMA_URL=postgresql://neondb_owner:npg_UJfFXS4A2srj@ep-frosty-king-aixo9l4z-pooler.c-4.us-east-1.aws.neon.tech/neondb?sslmode=require&channel_binding=require
POSTGRES_URL_NON_POOLING=postgresql://neondb_owner:npg_UJfFXS4A2srj@ep-frosty-king-aixo9l4z.c-4.us-east-1.aws.neon.tech/neondb?sslmode=require

# Analytics (Umami)
NEXT_PUBLIC_ANALYTICS_URL=https://cloud.umami.is
NEXT_PUBLIC_ANALYTICS_ID=71af6def-27a9-4d8f-b99e-30832047116c

# API URL
NEXT_PUBLIC_API_URL=http://localhost:3000
```

## 3. Generate Prisma Client

```bash
npx prisma generate
```

## 4. Push Database Schema ke Neon

```bash
npx prisma db push
```

Jika ada prompt "Do you want to create this database?", pilih **yes**.

## 5. Run Development Server

```bash
npm run dev
```

Buka browser ke: http://localhost:3000

---

## Troubleshooting

### Error: "POSTGRES_PRISMA_URL is not set"
- Pastikan file `.env.local` sudah dibuat
- Pastikan DATABASE_URL sudah correct (copy dari Neon console)

### Error: "PrismaClient did not initialize yet"
Jalankan:
```bash
npx prisma generate
```

### Database Connection Error
1. Cek koneksi ke Neon:
```bash
npx prisma db push --skip-generate
```

2. Jika masih error, test connection manual:
```bash
psql "postgresql://neondb_owner:npg_UJfFXS4A2srj@ep-frosty-king-aixo9l4z-pooler.c-4.us-east-1.aws.neon.tech/neondb?sslmode=require"
```

3. Pastikan:
   - Internet connection aktif
   - Neon database masih aktif
   - Password tidak expired

---

## Commands Useful

```bash
# Generate Prisma client
npx prisma generate

# Push schema ke database
npx prisma db push

# Open Prisma Studio (GUI for database)
npx prisma studio

# Reset database (HATI-HATI: akan delete semua data)
npx prisma migrate reset

# Format schema
npx prisma format

# Build untuk production
npm run build

# Start production server
npm run start
```

---

## Environment Variables untuk Production

Lihat file `.env.production.example` untuk production configuration.
