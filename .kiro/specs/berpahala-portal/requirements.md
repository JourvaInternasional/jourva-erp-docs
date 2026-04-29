# Requirements Document — BERPAHALA Portal

## Pendahuluan

BERPAHALA Portal adalah portal membership berbasis web untuk Asosiasi BERPAHALA (Asosiasi Travel Agent Umroh & Haji Indonesia). Portal ini memungkinkan travel agent anggota asosiasi untuk mendaftar, mengelola keanggotaan, membayar iuran, dan mendapatkan coupon subscription untuk platform Jourva.com. Portal ini merupakan proyek terpisah dari Jourva, namun terintegrasi melalui API untuk validasi dan redemption coupon.

---

## Glossary

- **Portal**: Aplikasi web BERPAHALA Portal yang dibangun dengan Next.js 14
- **Member**: Travel agent yang terdaftar sebagai anggota Asosiasi BERPAHALA
- **Admin**: Pengelola internal asosiasi BERPAHALA yang memiliki akses ke Admin Dashboard
- **Jourva**: Platform SaaS tour-and-travel di Jourva.com, sistem terpisah yang mengonsumsi coupon dari Portal
- **Coupon**: Kode unik sekali pakai yang diberikan kepada Member aktif untuk mendapatkan diskon subscription di Jourva
- **PPIU**: Penyelenggara Perjalanan Ibadah Umroh — izin resmi dari Kemenag RI
- **PIHK**: Penyelenggara Ibadah Haji Khusus — izin resmi dari Kemenag RI
- **Iuran**: Biaya keanggotaan tahunan yang dibayarkan Member kepada asosiasi
- **Bukti_Transfer**: Dokumen/gambar yang diupload Member sebagai bukti pembayaran iuran via transfer bank
- **Dokumen_Legalitas**: Dokumen resmi agency (akta pendirian, izin PPIU/PIHK dari Kemenag) yang diupload saat registrasi
- **Status_Member**: Status keanggotaan Member, salah satu dari: `pending_review`, `approved`, `active`, `rejected`, `expired`
- **Status_Coupon**: Status coupon, salah satu dari: `active`, `used`, `revoked`
- **HMAC_Signature**: Hash-based Message Authentication Code menggunakan algoritma SHA-256 untuk verifikasi request antar sistem
- **Shared_Secret**: Kunci rahasia yang disepakati antara Portal dan Jourva untuk HMAC signature verification

---

## Requirements

### Requirement 1: Landing Page

**User Story:** Sebagai calon member, saya ingin melihat informasi lengkap tentang Asosiasi BERPAHALA di halaman utama, sehingga saya dapat memahami manfaat bergabung dan cara mendaftar.

#### Acceptance Criteria

1. THE Portal SHALL menampilkan hero section dengan value proposition Asosiasi BERPAHALA pada halaman utama (`/`)
2. THE Portal SHALL menampilkan daftar benefit menjadi Member, termasuk akses coupon subscription Jourva
3. THE Portal SHALL menampilkan alur/langkah-langkah pendaftaran membership secara visual
4. THE Portal SHALL menampilkan informasi kontak asosiasi dan section FAQ
5. THE Portal SHALL menyediakan tombol call-to-action yang mengarahkan ke halaman registrasi Member
6. THE Portal SHALL merender halaman utama menggunakan Server-Side Rendering (SSR) Next.js untuk performa dan SEO optimal

---

### Requirement 2: Registrasi Member

**User Story:** Sebagai travel agent, saya ingin mendaftar sebagai Member asosiasi BERPAHALA, sehingga saya dapat mengakses benefit keanggotaan termasuk coupon Jourva.

#### Acceptance Criteria

1. THE Portal SHALL menyediakan form registrasi dengan field: nama lengkap, nama agency, nomor izin PPIU/PIHK, email, nomor telepon, dan password
2. WHEN Member mengisi form registrasi, THE Portal SHALL memvalidasi bahwa semua field wajib terisi sebelum form dapat disubmit
3. WHEN Member mengisi field email, THE Portal SHALL memvalidasi format email yang valid (RFC 5322)
4. WHEN Member mengisi field password, THE Portal SHALL memvalidasi bahwa password minimal 8 karakter dan mengandung kombinasi huruf dan angka
5. THE Portal SHALL menyediakan fitur upload Dokumen_Legalitas (akta pendirian, izin Kemenag) dengan format file yang diterima: PDF, JPG, PNG, maksimal ukuran 5MB per file
6. WHEN Member mengupload Dokumen_Legalitas, THE Portal SHALL menyimpan file ke folder `public/uploads/documents/` dengan nama file yang di-sanitize dan unik (menggunakan UUID)
7. WHEN Member berhasil submit form registrasi, THE Portal SHALL membuat akun Member dengan Status_Member `pending_review`
8. WHEN Member berhasil submit form registrasi, THE Portal SHALL mengirimkan email konfirmasi registrasi ke alamat email Member menggunakan Resend
9. IF email yang digunakan sudah terdaftar, THEN THE Portal SHALL menampilkan pesan error "Email sudah terdaftar" tanpa mengungkap informasi akun lain
10. IF nomor izin PPIU/PIHK yang digunakan sudah terdaftar, THEN THE Portal SHALL menampilkan pesan error "Nomor izin sudah terdaftar"

---

### Requirement 3: Autentikasi Member

**User Story:** Sebagai Member terdaftar, saya ingin dapat login dan logout dari portal, sehingga saya dapat mengakses dashboard keanggotaan saya dengan aman.

#### Acceptance Criteria

1. THE Portal SHALL menyediakan halaman login dengan field email dan password
2. WHEN Member memasukkan kredensial yang valid, THE Portal SHALL membuat sesi autentikasi menggunakan NextAuth.js v5 dan mengarahkan Member ke halaman dashboard
3. IF Member memasukkan email atau password yang salah, THEN THE Portal SHALL menampilkan pesan error generik "Email atau password tidak valid" tanpa mengungkap informasi spesifik
4. WHEN Member memilih logout, THE Portal SHALL menghapus sesi autentikasi dan mengarahkan ke halaman login
5. WHILE Member belum login, THE Portal SHALL memblokir akses ke semua halaman yang memerlukan autentikasi dan mengarahkan ke halaman login
6. THE Portal SHALL menggunakan session token yang di-refresh secara otomatis untuk menjaga sesi Member tetap aktif selama aktivitas berlangsung

---

### Requirement 4: Dashboard Member

**User Story:** Sebagai Member yang sudah login, saya ingin melihat ringkasan status keanggotaan dan coupon saya, sehingga saya dapat memantau status membership dan menggunakan coupon Jourva.

#### Acceptance Criteria

1. WHEN Member login dengan Status_Member `pending_review`, THE Portal SHALL menampilkan notifikasi bahwa pendaftaran sedang dalam proses review
2. WHEN Member login dengan Status_Member `rejected`, THE Portal SHALL menampilkan notifikasi penolakan beserta alasan yang diberikan Admin
3. WHEN Member login dengan Status_Member `approved`, THE Portal SHALL menampilkan instruksi pembayaran iuran dan form upload Bukti_Transfer
4. WHEN Member login dengan Status_Member `active`, THE Portal SHALL menampilkan coupon code aktif, tanggal masa berlaku membership, dan riwayat penggunaan coupon
5. WHILE Status_Member adalah `active` dan Member memiliki Coupon dengan Status_Coupon `active`, THE Portal SHALL menampilkan coupon code yang dapat disalin ke clipboard
6. THE Portal SHALL menampilkan masa berlaku keanggotaan (tanggal mulai dan tanggal berakhir)
7. THE Portal SHALL menampilkan riwayat penggunaan coupon dengan informasi: tanggal digunakan, platform (Jourva), dan status

---

### Requirement 5: Manajemen Profil Member

**User Story:** Sebagai Member aktif, saya ingin dapat memperbarui data profil dan agency saya, sehingga informasi keanggotaan saya selalu akurat.

#### Acceptance Criteria

1. THE Portal SHALL menyediakan halaman profil yang menampilkan semua data Member: nama lengkap, nama agency, nomor izin, email, dan nomor telepon
2. WHEN Member mengubah data profil dan menyimpan, THE Portal SHALL memvalidasi semua field sesuai aturan yang sama dengan form registrasi
3. WHEN Member berhasil menyimpan perubahan profil, THE Portal SHALL menampilkan notifikasi sukses
4. THE Portal SHALL memungkinkan Member untuk mengupload ulang Dokumen_Legalitas jika diperlukan
5. IF Member mencoba mengubah email ke email yang sudah digunakan akun lain, THEN THE Portal SHALL menampilkan pesan error "Email sudah digunakan"

---

### Requirement 6: Download Kartu Member Digital

**User Story:** Sebagai Member aktif, saya ingin dapat mengunduh kartu member digital, sehingga saya memiliki bukti keanggotaan resmi yang dapat digunakan.

#### Acceptance Criteria

1. WHILE Status_Member adalah `active`, THE Portal SHALL menyediakan tombol download kartu member digital
2. WHEN Member mengklik tombol download, THE Portal SHALL menggenerate file PDF kartu member yang berisi: nama Member, nama agency, nomor izin, nomor anggota, masa berlaku, dan logo asosiasi
3. WHEN PDF berhasil digenerate, THE Portal SHALL mengirimkan file PDF ke browser Member untuk diunduh dengan nama file `kartu-member-[nomor-anggota].pdf`
4. IF Status_Member bukan `active`, THEN THE Portal SHALL menonaktifkan tombol download kartu member

---

### Requirement 7: Pembayaran Iuran (Transfer Manual)

**User Story:** Sebagai Member dengan status `approved`, saya ingin dapat mengupload bukti transfer pembayaran iuran, sehingga Admin dapat memverifikasi pembayaran dan mengaktifkan keanggotaan saya.

#### Acceptance Criteria

1. WHEN Status_Member adalah `approved`, THE Portal SHALL menampilkan informasi rekening tujuan transfer iuran dan nominal yang harus dibayarkan
2. THE Portal SHALL menyediakan form upload Bukti_Transfer dengan format file yang diterima: JPG, PNG, PDF, maksimal ukuran 5MB
3. WHEN Member mengupload Bukti_Transfer, THE Portal SHALL menyimpan file ke folder `public/uploads/payments/` dengan nama file yang di-sanitize dan unik
4. WHEN Member berhasil mengupload Bukti_Transfer, THE Portal SHALL mengubah status pembayaran menjadi `pending_verification` dan mengirimkan notifikasi email ke Admin
5. WHEN Member berhasil mengupload Bukti_Transfer, THE Portal SHALL menampilkan konfirmasi bahwa bukti transfer sedang diverifikasi
6. IF Member mencoba mengupload Bukti_Transfer saat Status_Member bukan `approved`, THEN THE Portal SHALL menolak request dengan HTTP 403

---

### Requirement 8: Admin — Autentikasi & Manajemen Akun

**User Story:** Sebagai Admin asosiasi, saya ingin dapat login ke Admin Dashboard dengan akun terpisah dari Member, sehingga saya dapat mengelola keanggotaan dengan aman.

#### Acceptance Criteria

1. THE Portal SHALL menyediakan halaman login Admin yang terpisah dari halaman login Member (`/admin/login`)
2. WHEN Admin memasukkan kredensial yang valid, THE Portal SHALL membuat sesi Admin dan mengarahkan ke Admin Dashboard
3. WHILE Admin belum login, THE Portal SHALL memblokir akses ke semua route `/admin/*` dan mengarahkan ke halaman login Admin
4. THE Portal SHALL membedakan role `ADMIN` dan `MEMBER` dalam sistem autentikasi sehingga Member tidak dapat mengakses route Admin

---

### Requirement 9: Admin — Review Pendaftaran Member

**User Story:** Sebagai Admin, saya ingin dapat melihat dan memproses semua pendaftaran Member baru, sehingga saya dapat memverifikasi kelayakan anggota asosiasi.

#### Acceptance Criteria

1. THE Portal SHALL menampilkan daftar semua Member dengan informasi: nama, nama agency, nomor izin, tanggal daftar, dan Status_Member
2. THE Portal SHALL menyediakan filter daftar Member berdasarkan Status_Member (`pending_review`, `approved`, `active`, `rejected`)
3. WHEN Admin membuka detail Member, THE Portal SHALL menampilkan semua data registrasi termasuk link/preview Dokumen_Legalitas yang diupload
4. WHEN Admin mengklik tombol "Approve", THE Portal SHALL mengubah Status_Member menjadi `approved` dan mengirimkan email notifikasi ke Member
5. WHEN Admin mengklik tombol "Reject" dan mengisi alasan penolakan, THE Portal SHALL mengubah Status_Member menjadi `rejected` dan mengirimkan email notifikasi beserta alasan ke Member
6. IF Admin mencoba approve Member yang Status_Member-nya bukan `pending_review`, THEN THE Portal SHALL menampilkan pesan error yang sesuai

---

### Requirement 10: Admin — Verifikasi Pembayaran Iuran

**User Story:** Sebagai Admin, saya ingin dapat memverifikasi bukti transfer pembayaran iuran Member, sehingga saya dapat mengaktifkan keanggotaan Member yang sudah membayar.

#### Acceptance Criteria

1. THE Portal SHALL menampilkan daftar semua pembayaran iuran dengan status `pending_verification`
2. WHEN Admin membuka detail pembayaran, THE Portal SHALL menampilkan preview Bukti_Transfer yang diupload Member
3. WHEN Admin mengklik tombol "Konfirmasi Pembayaran", THE Portal SHALL mengubah Status_Member menjadi `active`, mencatat tanggal mulai dan tanggal berakhir keanggotaan (1 tahun dari tanggal konfirmasi), dan men-trigger generate Coupon untuk Member tersebut
4. WHEN Admin mengklik tombol "Tolak Pembayaran" dan mengisi alasan, THE Portal SHALL mengubah status pembayaran menjadi `rejected` dan mengirimkan email notifikasi ke Member
5. WHEN pembayaran dikonfirmasi dan Member menjadi `active`, THE Portal SHALL mengirimkan email notifikasi ke Member yang berisi informasi keanggotaan aktif dan coupon code

---

### Requirement 11: Admin — Generate & Revoke Coupon

**User Story:** Sebagai Admin, saya ingin dapat mengelola coupon Member, sehingga hanya Member aktif yang memiliki coupon valid untuk digunakan di Jourva.

#### Acceptance Criteria

1. WHEN Admin mengkonfirmasi pembayaran iuran Member, THE Portal SHALL secara otomatis men-generate satu Coupon unik dengan Status_Coupon `active` untuk Member tersebut
2. THE Portal SHALL menggenerate coupon code dengan format: `BPHLA-[6 karakter alfanumerik uppercase acak]` (contoh: `BPHLA-X7K2M9`)
3. THE Portal SHALL memastikan setiap coupon code yang digenerate adalah unik di seluruh database
4. WHEN Admin mengklik tombol "Revoke Coupon" pada Member tertentu, THE Portal SHALL mengubah Status_Coupon coupon aktif Member tersebut menjadi `revoked`
5. WHEN coupon di-revoke, THE Portal SHALL mengirimkan email notifikasi ke Member bahwa coupon mereka telah dinonaktifkan
6. IF Member sudah memiliki Coupon dengan Status_Coupon `active`, THEN THE Portal SHALL tidak menggenerate coupon baru saat Admin mencoba generate ulang, dan menampilkan pesan informasi

---

### Requirement 12: Admin — Export Data Member

**User Story:** Sebagai Admin, saya ingin dapat mengekspor data Member ke file CSV, sehingga saya dapat melakukan analisis data dan pelaporan di luar sistem.

#### Acceptance Criteria

1. THE Portal SHALL menyediakan tombol export di halaman daftar Member
2. WHEN Admin mengklik tombol export, THE Portal SHALL menggenerate file CSV yang berisi: nomor anggota, nama lengkap, nama agency, nomor izin, email, nomor telepon, Status_Member, tanggal daftar, tanggal aktif, tanggal berakhir keanggotaan, dan status coupon
3. WHEN file CSV berhasil digenerate, THE Portal SHALL mengirimkan file ke browser Admin untuk diunduh dengan nama file `member-berpahala-[tanggal-export].csv`
4. WHERE filter Status_Member aktif, THE Portal SHALL mengekspor hanya Member yang sesuai dengan filter yang dipilih

---

### Requirement 13: Integrasi Jourva — Validasi Coupon

**User Story:** Sebagai sistem Jourva, saya ingin dapat memvalidasi coupon BERPAHALA sebelum diapply ke subscription, sehingga hanya coupon valid yang dapat digunakan.

#### Acceptance Criteria

1. THE Portal SHALL menyediakan endpoint `POST /api/coupons/validate` yang dapat diakses oleh sistem Jourva
2. WHEN Jourva mengirimkan request ke `POST /api/coupons/validate` dengan body `{ "coupon_code": string }` dan HMAC_Signature yang valid, THE Portal SHALL memvalidasi coupon dan mengembalikan response
3. WHEN coupon ditemukan dan Status_Coupon adalah `active`, THE Portal SHALL mengembalikan response `{ "valid": true, "discount_type": "subscription", "plan": "professional", "member_name": string }` dengan HTTP 200
4. WHEN coupon tidak ditemukan atau Status_Coupon bukan `active`, THE Portal SHALL mengembalikan response `{ "valid": false }` dengan HTTP 200
5. IF request ke `POST /api/coupons/validate` tidak menyertakan HMAC_Signature yang valid, THEN THE Portal SHALL menolak request dengan HTTP 401
6. THE Portal SHALL memverifikasi HMAC_Signature menggunakan algoritma HMAC-SHA256 dengan Shared_Secret yang dikonfigurasi via environment variable
7. THE Portal SHALL memvalidasi HMAC_Signature dari header `X-Signature` dengan format `sha256=[hash]`

---

### Requirement 14: Integrasi Jourva — Webhook Redemption Coupon

**User Story:** Sebagai sistem Jourva, saya ingin dapat memberitahu Portal BERPAHALA ketika coupon berhasil digunakan, sehingga status coupon dapat diperbarui dan tidak dapat digunakan kembali.

#### Acceptance Criteria

1. THE Portal SHALL menyediakan endpoint `POST /api/webhooks/coupon-redeemed` yang dapat diakses oleh sistem Jourva
2. WHEN Jourva mengirimkan webhook ke `POST /api/webhooks/coupon-redeemed` dengan body `{ "coupon_code": string, "redeemed_at": string (ISO 8601), "jourva_agency_id": string }` dan HMAC_Signature yang valid, THE Portal SHALL memproses webhook
3. WHEN webhook diterima dan coupon ditemukan dengan Status_Coupon `active`, THE Portal SHALL mengubah Status_Coupon menjadi `used`, mencatat `redeemed_at` dan `jourva_agency_id`, dan mengembalikan HTTP 200
4. IF webhook diterima untuk coupon yang Status_Coupon-nya sudah `used` atau `revoked`, THEN THE Portal SHALL mengembalikan HTTP 200 dengan body `{ "status": "already_processed" }` (idempotent)
5. IF request ke `POST /api/webhooks/coupon-redeemed` tidak menyertakan HMAC_Signature yang valid, THEN THE Portal SHALL menolak request dengan HTTP 401
6. THE Portal SHALL memverifikasi HMAC_Signature webhook menggunakan mekanisme yang sama dengan endpoint validasi coupon
7. FOR ALL webhook requests yang diterima, THE Portal SHALL mencatat log request (timestamp, coupon_code, status hasil) untuk keperluan audit

---

### Requirement 15: Keamanan & Validasi Umum

**User Story:** Sebagai pengelola sistem, saya ingin portal memiliki standar keamanan yang memadai, sehingga data Member dan integritas sistem terlindungi.

#### Acceptance Criteria

1. THE Portal SHALL menggunakan HTTPS untuk semua komunikasi antara client dan server
2. THE Portal SHALL meng-hash password Member menggunakan algoritma bcrypt dengan salt rounds minimal 12 sebelum disimpan ke database
3. THE Portal SHALL memvalidasi dan men-sanitize semua input dari user sebelum diproses atau disimpan ke database untuk mencegah SQL injection dan XSS
4. THE Portal SHALL membatasi ukuran file upload maksimal 5MB per file dan memvalidasi MIME type file yang diizinkan
5. WHEN file diupload, THE Portal SHALL menyimpan file dengan nama yang di-generate ulang (UUID-based) untuk mencegah path traversal attack
6. THE Portal SHALL mengimplementasikan rate limiting pada endpoint login (maksimal 5 percobaan per menit per IP) untuk mencegah brute force attack
7. THE Portal SHALL menyimpan Shared_Secret untuk HMAC verification di environment variable dan tidak pernah mengeksposnya di client-side code
