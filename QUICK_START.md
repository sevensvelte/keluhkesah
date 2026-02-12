# Keluh Kesah - Quick Start Guide

## Satu Kali Setup (5 menit)

### 1. Clone & Install
```bash
git clone <your-repo>
cd keluhkesah
npm install
```

### 2. Setup Environment Variables
Buat file `.env.local` di root folder dengan isi:
```env
DATABASE_URL=postgresql://neondb_owner:npg_UJfFXS4A2srj@ep-frosty-king-aixo9l4z-pooler.c-4.us-east-1.aws.neon.tech/neondb?sslmode=require&channel_binding=require
NEXT_PUBLIC_ANALYTICS_URL=https://cloud.umami.is
NEXT_PUBLIC_ANALYTICS_ID=71af6def-27a9-4d8f-b99e-30832047116c
NEXT_PUBLIC_API_URL=http://localhost:3000
```

### 3. Generate Prisma Client
```bash
npx prisma generate
```

### 4. Setup Database (First Time Only)
```bash
npx prisma db push
```

---

## Development

### Start Dev Server
```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000)

### Make Changes & Test
- Edit file di `src/` folder
- Hot reload otomatis
- Check console untuk errors

---

## Production Build

### Build
```bash
npm run build
npm run start
```

Test di [http://localhost:3000](http://localhost:3000)

---

## Deployment

### Option 1: Vercel (Recommended)
```bash
vercel
```

### Option 2: Shared Hosting
See `DEPLOYMENT_GUIDE.md`

---

## Common Commands

| Command | Purpose |
|---------|---------|
| `npm run dev` | Start development |
| `npm run build` | Build for production |
| `npm run start` | Start production server |
| `npx prisma studio` | Open database UI |
| `npx prisma generate` | Regenerate client |
| `npm audit` | Check security |

---

## Troubleshooting

**Port 3000 sudah digunakan?**
```bash
npm run dev -- -p 3001
```

**Database connection error?**
- Cek `.env.local` sudah correct
- Verify Neon database aktif
- Check internet connection

**Prisma client error?**
```bash
npx prisma generate
```

---

See `FINAL_LAUNCH_CHECKLIST.md` for complete production checklist.
