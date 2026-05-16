# Tasks — BERPAHALA Portal

## Daftar Task Implementasi

### Phase 1: Setup & Fondasi

- [x] 1.1 Inisialisasi proyek Next.js 14 dengan App Router, TypeScript, TailwindCSS, dan shadcn/ui
- [x] 1.2 Setup Prisma dengan koneksi ke PostgreSQL (`berpahala_db` di `31.97.220.52:5432`)
- [x] 1.3 Buat Prisma schema lengkap: model `User`, `Member`, `Admin`, `Document`, `Payment`, `Coupon`, `WebhookLog`
- [x] 1.4 Jalankan migrasi database awal (`prisma migrate dev`)
- [x] 1.5 Setup NextAuth.js v5 dengan Credentials provider, JWT callback, dan session callback
- [x] 1.6 Buat middleware route protection untuk `/dashboard/*`, `/profile/*`, dan `/admin/*`
- [x] 1.7 Setup Resend SDK dan buat helper fungsi pengiriman email (`lib/email.ts`)
- [x] 1.8 Buat utility HMAC verification (`lib/hmac.ts`) dengan `crypto.timingSafeEqual`
- [x] 1.9 Buat utility coupon code generator (`lib/coupon.ts`) dengan format `BPHLA-XXXXXX`
- [x] 1.10 Konfigurasi environment variables (`.env.local` dan `.env.example`)

---

### Phase 2: Landing Page

- [x] 2.1 Buat layout dan komponen hero section dengan value proposition BERPAHALA
- [x] 2.2 Buat section benefit membership (termasuk highlight coupon Jourva)
- [x] 2.3 Buat section alur pendaftaran membership (step-by-step visual)
- [x] 2.4 Buat section kontak dan FAQ (accordion)
- [x] 2.5 Tambahkan CTA button yang mengarah ke `/register`
- [x] 2.6 Pastikan halaman menggunakan SSR (Server Component) untuk SEO

---

### Phase 3: Registrasi & Autentikasi Member

- [x] 3.1 Buat halaman `/register` dengan form: nama lengkap, nama agency, nomor izin PPIU/PIHK, email, telepon, password
- [x] 3.2 Implementasi validasi form client-side (format email, password minimal 8 karakter alfanumerik)
- [x] 3.3 Buat API route `POST /api/member/register` dengan validasi server-side, hash password bcrypt (salt 12), dan simpan ke database
- [x] 3.4 Implementasi upload Dokumen_Legalitas: validasi MIME type (PDF/JPG/PNG), max 5MB, simpan ke `public/uploads/documents/` dengan nama UUID
- [x] 3.5 Kirim email konfirmasi registrasi via Resend setelah registrasi berhasil
- [x] 3.6 Buat halaman `/login` dengan form email dan password
- [x] 3.7 Implementasi login via NextAuth.js Credentials provider dengan pesan error generik
- [x] 3.8 Implementasi rate limiting pada endpoint login (max 5 percobaan/menit/IP)

---

### Phase 4: Dashboard & Portal Member

- [x] 4.1 Buat layout member (`app/(member)/layout.tsx`) dengan auth guard dan navigasi sidebar
- [x] 4.2 Buat halaman dashboard (`/dashboard`) dengan tampilan kondisional berdasarkan Status_Member
- [x] 4.3 Implementasi tampilan status `pending_review` dengan notifikasi proses review
- [x] 4.4 Implementasi tampilan status `rejected` dengan alasan penolakan
- [x] 4.5 Implementasi tampilan status `approved` dengan instruksi pembayaran dan form upload Bukti_Transfer
- [x] 4.6 Implementasi tampilan status `active` dengan coupon code (copy-to-clipboard) dan info masa berlaku
- [x] 4.7 Buat halaman riwayat coupon dengan tabel: tanggal digunakan, platform, status
- [x] 4.8 Buat halaman profil (`/profile`) dengan form update data Member
- [x] 4.9 Buat API route `PUT /api/member/profile` untuk update data profil dengan validasi

---

### Phase 5: Pembayaran Iuran (Member Side)

- [x] 5.1 Buat form upload Bukti_Transfer di dashboard (tampil saat status `approved`)
- [x] 5.2 Buat API route `POST /api/member/payment` untuk upload bukti transfer: validasi file, simpan ke `public/uploads/payments/`, simpan record ke tabel `Payment`
- [x] 5.3 Kirim email notifikasi ke Admin setelah Member upload bukti transfer
- [x] 5.4 Tampilkan status pembayaran (`pending_verification`) setelah upload berhasil

---

### Phase 6: Download Kartu Member Digital

- [x] 6.1 Install dan setup library PDF generation (`@react-pdf/renderer` atau `puppeteer`)
- [x] 6.2 Buat template kartu member PDF: logo, nama, agency, nomor izin, nomor anggota, masa berlaku
- [x] 6.3 Buat API route `GET /api/member/card` yang menggenerate dan mengembalikan PDF (hanya untuk Member `active`)
- [x] 6.4 Tambahkan tombol download kartu member di dashboard (disabled jika status bukan `active`)

---

### Phase 7: Admin Dashboard

- [x] 7.1 Buat halaman login Admin (`/admin/login`) terpisah dari login Member
- [x] 7.2 Buat layout admin (`app/admin/layout.tsx`) dengan auth guard role `ADMIN` dan navigasi sidebar
- [x] 7.3 Buat halaman daftar Member (`/admin/members`) dengan tabel: nama, agency, nomor izin, tanggal daftar, status
- [x] 7.4 Implementasi filter daftar Member berdasarkan Status_Member
- [x] 7.5 Buat halaman detail Member (`/admin/members/[id]`) dengan semua data registrasi dan preview/link Dokumen_Legalitas
- [x] 7.6 Buat API route `POST /api/admin/members/[id]/approve` untuk approve Member (ubah status ke `approved`, kirim email)
- [x] 7.7 Buat API route `POST /api/admin/members/[id]/reject` untuk reject Member (simpan alasan, ubah status ke `rejected`, kirim email)
- [x] 7.8 Buat halaman daftar pembayaran (`/admin/payments`) dengan filter status `pending_verification`
- [x] 7.9 Buat API route `POST /api/admin/payments/[id]/confirm` untuk konfirmasi pembayaran: ubah status Member ke `active`, set `memberSince`/`memberUntil` (1 tahun), trigger generate coupon, kirim email ke Member
- [x] 7.10 Buat API route `POST /api/admin/payments/[id]/reject` untuk tolak pembayaran dengan alasan
- [x] 7.11 Buat API route `POST /api/admin/members/[id]/revoke-coupon` untuk revoke coupon aktif Member, kirim email notifikasi
- [x] 7.12 Buat API route `GET /api/admin/export` untuk export data Member ke CSV dengan filter opsional berdasarkan status

---

### Phase 8: Integrasi Jourva

- [x] 8.1 Buat API route `POST /api/coupons/validate` dengan HMAC signature verification dari header `X-Signature`
- [x] 8.2 Implementasi logika validasi coupon: cek database, return response sesuai spesifikasi
- [x] 8.3 Buat API route `POST /api/webhooks/coupon-redeemed` dengan HMAC signature verification
- [x] 8.4 Implementasi logika webhook: update Status_Coupon ke `used`, catat `redeemedAt` dan `jourvaAgencyId`, idempotent handling
- [x] 8.5 Implementasi logging semua webhook request ke tabel `WebhookLog`
- [x] 8.6 Dokumentasikan endpoint integrasi untuk tim Jourva (.NET backend): request format, header signature, response format (`docs/JOURVA_INTEGRATION.md`)

---

### Phase 9: Keamanan & Hardening

- [x] 9.1 Audit semua input validation — pastikan semua API route memvalidasi dan men-sanitize input
- [x] 9.2 Verifikasi MIME type file upload di server-side (bukan hanya ekstensi)
- [x] 9.3 Pastikan semua route API yang memerlukan autentikasi mengecek session dengan benar
- [x] 9.4 Pastikan route Admin tidak dapat diakses oleh Member (role check)
- [x] 9.5 Review environment variables — pastikan tidak ada secret yang ter-expose di client bundle

---

### Phase 10: Testing & Deployment

- [x] 10.1 Buat seed script untuk data Admin awal (`prisma/seed.ts`)
- [ ] 10.2 Test end-to-end alur registrasi → review → approve → bayar → aktif → coupon
- [ ] 10.3 Test endpoint integrasi Jourva dengan Postman/curl (validasi dan webhook)
- [ ] 10.4 Konfigurasi deployment (Dockerfile atau PM2 config) untuk server `31.97.220.52`
- [ ] 10.5 Setup variabel environment production dan verifikasi koneksi database production
