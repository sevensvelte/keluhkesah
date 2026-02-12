# Keluh Kesah - Final Pre-Launch Checklist

**Domain**: keluhkesah.cc  
**Hosting**: Shared Hosting (cPanel)  
**Status**: Ready for Production  

---

## 1. CRITICAL SETUP (MUST DO BEFORE LAUNCH)

### Database Setup
- [ ] DATABASE_URL di Neon sudah ter-set (verify sudah bisa query)
```bash
# Test connection
npx prisma db execute --stdin < /dev/null
```

- [ ] Run database migrations:
```bash
npx prisma db push
# atau jika sudah ada schema:
npx prisma migrate deploy
```

- [ ] Verify schema di Neon (check tables: `posts`, `comments`)
- [ ] Create database backup sebelum launch

### Environment Variables
- [ ] Buat `.env.local` untuk development:
```env
DATABASE_URL=postgresql://neondb_owner:npg_UJfFXS4A2srj@ep-frosty-king-aixo9l4z-pooler.c-4.us-east-1.aws.neon.tech/neondb?sslmode=require&channel_binding=require
NEXT_PUBLIC_API_URL=http://localhost:3000
NEXT_PUBLIC_ANALYTICS_URL=https://cloud.umami.is
NEXT_PUBLIC_ANALYTICS_ID=71af6def-27a9-4d8f-b99e-30832047116c
```

- [ ] Buat `.env.production.local` untuk production (upload ke server):
```env
DATABASE_URL=postgresql://neondb_owner:npg_UJfFXS4A2srj@ep-frosty-king-aixo9l4z-pooler.c-4.us-east-1.aws.neon.tech/neondb?sslmode=require&channel_binding=require
NEXT_PUBLIC_API_URL=https://keluhkesah.cc
NEXT_PUBLIC_ANALYTICS_URL=https://cloud.umami.is
NEXT_PUBLIC_ANALYTICS_ID=71af6def-27a9-4d8f-b99e-30832047116c
```

- [ ] Pastikan file `.env.production.local` **TIDAK** di-commit ke git
- [ ] Add `.env.local` dan `.env.production.local` ke `.gitignore`

---

## 2. BUILD & LOCAL TESTING

### Test Build
- [ ] Run `npm run build` lokal untuk ensure build success
```bash
npm run build
```

- [ ] Run production build:
```bash
npm run build && npm run start
# Test di http://localhost:3000
```

### Functionality Testing
- [ ] Test post creation (dengan rate limiting)
- [ ] Test comment functionality
- [ ] Test love/heart button
- [ ] Test dark mode toggle
- [ ] Test infinite scroll pagination
- [ ] Test mobile responsiveness (open DevTools → mobile view)
- [ ] Test bad words filter (coba post dengan kata-kata kasar)

### Performance Testing
- [ ] Check Lighthouse score: `npm run build` → build/lighthouse
- [ ] Test load time di 3G network (DevTools → Throttling)
- [ ] Check Core Web Vitals

---

## 3. SHARED HOSTING DEPLOYMENT

### Upload ke cPanel
- [ ] Build aplikasi: `npm run build`
- [ ] Upload folder `.next`, `public`, `src`, `prisma`, `.env.production.local` ke server
- [ ] Install dependencies di server:
```bash
npm install --production
# atau jika menggunakan pnpm:
pnpm install --prod
```

### Server Configuration
- [ ] Setup Node.js di cPanel (request support jika tidak ada)
- [ ] Setup PM2 atau Systemd untuk auto-restart:
```bash
# Dengan PM2:
npm install -g pm2
pm2 start npm --name "keluhkesah" -- start
pm2 startup
pm2 save

# Atau dengan Systemd (lihat DEPLOYMENT_GUIDE.md)
```

### Domain & SSL Setup
- [ ] Set domain keluhkesah.cc pointing ke server
- [ ] Aktifkan SSL/HTTPS via cPanel (Let's Encrypt)
- [ ] Setup redirect dari www.keluhkesah.cc ke keluhkesah.cc
- [ ] Test HTTPS di browser (https://keluhkesah.cc)

### Nginx/Apache Configuration
- [ ] Setup reverse proxy untuk Node.js (port 3000)
- [ ] Enable gzip compression
- [ ] Setup caching headers untuk static assets
- [ ] Setup 404 error page

---

## 4. SECURITY & MONITORING

### Security Checklist
- [ ] Update Google Search Console verification code di layout.tsx
- [ ] Setup rate limiting (sudah built-in di code)
- [ ] Enable CORS jika ada API eksternal
- [ ] Setup Content Security Policy (CSP) headers
- [ ] Disable X-Powered-By header (sudah done)
- [ ] Enable X-Frame-Options (sudah done)

### Monitoring & Analytics
- [ ] Setup Umami analytics dashboard
- [ ] Create error monitoring (optional: Sentry, Rollbar)
- [ ] Setup uptime monitoring (optional: UptimeRobot, StatusCake)
- [ ] Enable database backups (Neon automatic backups)

### Error Handling
- [ ] Setup error notification email (optional)
- [ ] Create custom 404 & 500 error pages
- [ ] Log errors ke file atau service

---

## 5. SEO & META TAGS

### Already Configured
- [x] Title & meta description
- [x] Open Graph tags (og:image, og:url)
- [x] Twitter Card
- [x] Robots directives
- [x] Sitemap.xml di `/public/sitemap.xml`
- [x] Robots.txt di `/public/robots.txt`

### To Verify
- [ ] Google verification code (line ~44 di layout.tsx)
- [ ] Submit sitemap ke Google Search Console
- [ ] Submit sitemap ke Bing Webmaster
- [ ] Verify Umami analytics tracking

---

## 6. PERFORMANCE OPTIMIZATIONS

### Already Implemented
- [x] Image optimization (WebP, AVIF)
- [x] Code splitting (webpack config)
- [x] Compression (gzip)
- [x] Caching headers
- [x] Security headers

### To Monitor
- [ ] Check bundle size (should be < 100KB gzipped for main bundle)
- [ ] Monitor Core Web Vitals di production
- [ ] Monitor database query performance

---

## 7. RATE LIMITING & PROTECTION

### Already Implemented
- [x] Post rate limiting: 5 posts per 10 minutes
- [x] Comment rate limiting: 10 comments per 5 minutes
- [x] Love button debouncing: 3 per second
- [x] Duplicate post detection
- [x] Bad words filter

### To Monitor
- [ ] Monitor rate limit errors di server logs
- [ ] Adjust limits jika terlalu ketat/longgar

---

## 8. DATABASE OPTIMIZATION

### Already Done
- [x] Prisma schema setup
- [x] Database indexes untuk performance

### To Monitor
- [ ] Monitor slow queries di Neon dashboard
- [ ] Setup automatic backups (Neon already does this)
- [ ] Monitor connection pool usage

---

## 9. FINAL LAUNCH DAY

### Before Going Live
```bash
# 1. Final build test
npm run build

# 2. Run production start
npm run start

# 3. Test di http://localhost:3000
# 4. Verify .env.production.local sudah di-set di server
# 5. Verify DNS pointing sudah done
# 6. Verify SSL certificate aktif
```

### Smoke Test di Production
- [ ] Visit https://keluhkesah.cc
- [ ] Create a test post
- [ ] Add test comment
- [ ] Test love button
- [ ] Test dark mode
- [ ] Check console untuk errors
- [ ] Check network tab untuk failed requests

### Post-Launch Monitoring
- [ ] Monitor server logs untuk errors
- [ ] Check Umami analytics dashboard
- [ ] Monitor database performance
- [ ] Check uptime monitoring service
- [ ] Monitor SSL certificate expiry (renew sebelum 30 hari)

---

## 10. BACKUP & RECOVERY PLAN

### Database Backup
- [ ] Enable automatic backups di Neon (sudah default)
- [ ] Test restore process
- [ ] Document backup location & restoration steps

### Code Backup
- [ ] Push all code ke GitHub
- [ ] Create release tag: `git tag -a v1.0.0 -m "Launch"`
- [ ] Download backup of entire server annually

### Emergency Contacts
- [ ] Neon support email
- [ ] Hosting provider support
- [ ] Domain registrar support number

---

## 11. POST-LAUNCH MAINTENANCE

### Weekly
- [ ] Check server logs untuk errors
- [ ] Monitor database disk usage
- [ ] Review analytics trends

### Monthly
- [ ] Update dependencies (npm audit)
- [ ] Check SSL certificate expiry (3 months)
- [ ] Review rate limiting stats
- [ ] Backup database manually

### Quarterly
- [ ] Update Node.js version (if needed)
- [ ] Security audit
- [ ] Performance optimization review

---

## 12. OPTIONAL BUT RECOMMENDED

### Advanced Features to Consider
- [ ] Add user authentication (optional)
- [ ] Add post voting system
- [ ] Add admin dashboard
- [ ] Add content moderation features
- [ ] Add email notifications
- [ ] Add mobile app

### Infrastructure Upgrades
- [ ] CDN for static assets (Cloudflare)
- [ ] Redis caching layer
- [ ] Advanced analytics (Hotjar, LogRocket)
- [ ] API rate limiting service

---

## Quick Command Reference

```bash
# Local development
npm run dev                    # Start dev server
npm run build                  # Build for production
npm run start                  # Run production build

# Database
npx prisma generate          # Generate Prisma client
npx prisma db push           # Push schema to database
npx prisma migrate deploy    # Run migrations

# Deployment
npm run build                 # Build
# Upload to server
npm install --production      # Install on server
pm2 start npm --name "keluhkesah" -- start  # Start with PM2

# Monitoring
npm audit                     # Check for vulnerabilities
npm outdated                  # Check outdated packages
```

---

## Support & Troubleshooting

**If app won't start:**
- Check `.env.production.local` exists dengan correct values
- Check database connection (test dengan psql or Neon UI)
- Check Node.js version (minimum v18)
- Check port 3000 tidak ada yang binding

**If database errors:**
- Check DATABASE_URL format
- Check Neon connection limit tidak exceeded
- Check network firewall rules

**If analytics not working:**
- Check NEXT_PUBLIC_ANALYTICS_URL & NEXT_PUBLIC_ANALYTICS_ID
- Verify Umami script loading (check browser console)
- Check Umami dashboard untuk tracking events

---

**Status**: ✅ Ready for Production  
**Last Updated**: 2026-02-12  
**Maintainer**: Keluh Kesah Team
