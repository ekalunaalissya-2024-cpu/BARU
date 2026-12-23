# SIAGA — Sistem Informasi Area dan Garda Ajinomoto

Aplikasi web dashboard sistem informasi area pabrik, peta navigasi, layanan darurat (WA Darurat otomatis + Telepon), informasi keselamatan, serta pelaporan temuan bahaya real-time berbasis Supabase.

## Struktur Folder
- `index.html` — Halaman utama aplikasi (Login, Dashboard Pekerja/Guest, & Monitoring HSE)
- `api/config.js` — Vercel Serverless Function untuk membaca Environment Variables (`SUPABASE_URL` & `SUPABASE_ANON_KEY`)
- `.env` / `.env.example` — Template variabel lingkungan Supabase
- `vercel.json` — Konfigurasi deployment untuk Vercel
- `.gitignore` — Mengabaikan `.env` agar tidak terunggah ke GitHub

## Cara Deploy ke GitHub & Vercel dengan Environment Variables
1. Upload `index.html`, `vercel.json`, `README.md`, `.gitignore`, `.env.example`, dan folder `api/config.js` ke repository **GitHub**. (Jangan upload file `.env` yang berisi key asli ke repository publik).
2. Di halaman import / pengaturan **Vercel** → bagian **Environment Variables**, tambahkan 2 variabel berikut:
   - `SUPABASE_URL` = `https://dmbjlsujuhsgnrgceffd.supabase.co`
   - `SUPABASE_ANON_KEY` = *(anon/publishable key dari Supabase Project Settings → API)*
3. Klik **Deploy** (atau **Redeploy**).
