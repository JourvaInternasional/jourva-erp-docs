# Design Document — BERPAHALA Portal

## Pendahuluan

Dokumen ini menjabarkan desain teknis BERPAHALA Portal berdasarkan requirements yang telah didefinisikan. Portal dibangun sebagai aplikasi Next.js 14 fullstack dengan App Router, menggunakan Prisma + PostgreSQL sebagai data layer, NextAuth.js v5 untuk autentikasi, dan terintegrasi dengan platform Jourva melalui REST API.

---

## Arsitektur Sistem

```
┌─────────────────────────────────────────────────────────┐
│                    BERPAHALA Portal                      │
│              (Next.js 14 — App Router)                   │
│                                                          │
│  ┌──────────────┐  ┌──────────────┐  ┌───────────────┐  │
│  │  Public Pages│  │ Member Portal│  │ Admin Dashboard│  │
│  │  /           │  │ /dashboard/* │  │ /admin/*       │  │
│  │  /register   │  │ /profile     │  │                │  │
│  │  /login      │  │ /coupon      │  │                │  │
│  └──────────────┘  └──────────────┘  └───────────────┘  │
│                                                          │
│  ┌──────────────────────────────────────────────────┐   │
│  │              API Route Handlers                   │   │
│  │  /api/auth/*  /api/coupons/*  /api/webhooks/*    │   │
│  │  /api/admin/* /api/member/*   /api/upload/*      │   │
│  └──────────────────────────────────────────────────┘   │
│                                                          │
│  ┌──────────────────────────────────────────────────┐   │
│  │           Prisma ORM + PostgreSQL                 │   │
│  │         Host: 31.97.220.52:5432                   │   │
│  │         DB: berpahala_db                          │   │
│  └──────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────┘
         │                              │
         ▼                              ▼
  ┌─────────────┐              ┌──────────────────┐
  │   Resend    │              │  Jourva Platform  │
  │  (Email)    │              │  (.NET 8 Backend) │
  └─────────────┘              └──────────────────┘
```

---

## Struktur Folder Proyek

```
berpahala-portal/
├── app/
│   ├── (public)/
│   │   ├── page.tsx                    # Landing page
│   │   ├── login/page.tsx
│   │   └── register/page.tsx
│   ├── (member)/
│   │   ├── layout.tsx                  # Auth guard member
│   │   ├── dashboard/page.tsx
│   │   ├── profile/page.tsx
│   │   ├── coupon/page.tsx
│   │   └── payment/page.tsx
│   ├── admin/
│   │   ├── login/page.tsx
│   │   ├── layout.tsx                  # Auth guard admin
│   │   ├── dashboard/page.tsx
│   │   ├── members/
│   │   │   ├── page.tsx                # List members
│   │   │   └── [id]/page.tsx           # Detail member
│   │   └── payments/page.tsx
│   └── api/
│       ├── auth/[...nextauth]/route.ts
│       ├── coupons/
│       │   └── validate/route.ts
│       ├── webhooks/
│       │   └── coupon-redeemed/route.ts
│       ├── admin/
│       │   ├── members/route.ts
│       │   ├── members/[id]/route.ts
│       │   ├── payments/route.ts
│       │   └── export/route.ts
│       ├── member/
│       │   ├── profile/route.ts
│       │   └── card/route.ts           # PDF generation
│       └── upload/route.ts
├── components/
│   ├── ui/                             # shadcn/ui components
│   ├── landing/
│   ├── member/
│   └── admin/
├── lib/
│   ├── auth.ts                         # NextAuth config
│   ├── prisma.ts                       # Prisma client singleton
│   ├── hmac.ts                         # HMAC verification
│   ├── coupon.ts                       # Coupon generation logic
│   ├── email.ts                        # Resend email helpers
│   └── pdf.ts                          # PDF generation (kartu member)
├── prisma/
│   └── schema.prisma
├── public/
│   └── uploads/
│       ├── documents/                  # Dokumen legalitas member
│       └── payments/                   # Bukti transfer
└── middleware.ts                       # Route protection
```

---

## Database Schema (Prisma)

```prisma
// prisma/schema.prisma

generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

enum MemberStatus {
  pending_review
  approved
  active
  rejected
  expired
}

enum CouponStatus {
  active
  used
  revoked
}

enum PaymentStatus {
  pending_verification
  confirmed
  rejected
}

enum UserRole {
  MEMBER
  ADMIN
}

model User {
  id            String       @id @default(cuid())
  email         String       @unique
  passwordHash  String
  role          UserRole     @default(MEMBER)
  createdAt     DateTime     @default(now())
  updatedAt     DateTime     @updatedAt

  member        Member?
  admin         Admin?
}

model Member {
  id              String       @id @default(cuid())
  userId          String       @unique
  user            User         @relation(fields: [userId], references: [id])
  memberNumber    String       @unique  // Format: BPH-YYYYMMDD-XXXX
  fullName        String
  agencyName      String
  licenseNumber   String       @unique  // Nomor PPIU/PIHK
  phone           String
  status          MemberStatus @default(pending_review)
  rejectionReason String?
  memberSince     DateTime?
  memberUntil     DateTime?
  createdAt       DateTime     @default(now())
  updatedAt       DateTime     @updatedAt

  documents       Document[]
  payments        Payment[]
  coupons         Coupon[]
}

model Admin {
  id        String   @id @default(cuid())
  userId    String   @unique
  user      User     @relation(fields: [userId], references: [id])
  name      String
  createdAt DateTime @default(now())
}

model Document {
  id           String   @id @default(cuid())
  memberId     String
  member       Member   @relation(fields: [memberId], references: [id])
  fileName     String   // Original filename
  storedName   String   // UUID-based stored filename
  filePath     String   // Relative path: uploads/documents/[storedName]
  mimeType     String
  fileSize     Int      // bytes
  uploadedAt   DateTime @default(now())
}

model Payment {
  id              String        @id @default(cuid())
  memberId        String
  member          Member        @relation(fields: [memberId], references: [id])
  amount          Decimal       @db.Decimal(12, 2)
  status          PaymentStatus @default(pending_verification)
  proofFileName   String?
  proofStoredName String?
  proofFilePath   String?
  rejectionReason String?
  submittedAt     DateTime      @default(now())
  confirmedAt     DateTime?
  confirmedBy     String?       // Admin user ID
  updatedAt       DateTime      @updatedAt
}

model Coupon {
  id              String       @id @default(cuid())
  memberId        String
  member          Member       @relation(fields: [memberId], references: [id])
  code            String       @unique  // Format: BPHLA-XXXXXX
  status          CouponStatus @default(active)
  generatedAt     DateTime     @default(now())
  generatedBy     String       // Admin user ID
  redeemedAt      DateTime?
  jourvaAgencyId  String?
  revokedAt       DateTime?
  revokedBy       String?
}

model WebhookLog {
  id          String   @id @default(cuid())
  endpoint    String
  couponCode  String
  result      String
  requestBody Json
  createdAt   DateTime @default(now())
}
```

---

## Desain API

### Endpoint Publik (Jourva Integration)

#### `POST /api/coupons/validate`

Request:

```json
{
  "coupon_code": "BPHLA-X7K2M9"
}
```

Headers:

```
X-Signature: sha256=<hmac-sha256-hex>
```

Response (valid):

```json
{
  "valid": true,
  "discount_type": "subscription",
  "plan": "professional",
  "member_name": "PT. Barokah Travel"
}
```

Response (invalid):

```json
{
  "valid": false
}
```

#### `POST /api/webhooks/coupon-redeemed`

Request:

```json
{
  "coupon_code": "BPHLA-X7K2M9",
  "redeemed_at": "2024-01-15T10:30:00Z",
  "jourva_agency_id": "agency_abc123"
}
```

Response:

```json
{ "status": "ok" }
```

Response (idempotent):

```json
{ "status": "already_processed" }
```

---

### HMAC Signature Verification

```typescript
// lib/hmac.ts
import { createHmac } from "crypto";

export function verifyHmacSignature(
  payload: string,
  signature: string,
  secret: string,
): boolean {
  const expected = `sha256=${createHmac("sha256", secret)
    .update(payload)
    .digest("hex")}`;
  // Timing-safe comparison
  return timingSafeEqual(Buffer.from(signature), Buffer.from(expected));
}
```

Environment variable: `JOURVA_SHARED_SECRET`

---

### Coupon Generation

```typescript
// lib/coupon.ts
import { randomBytes } from "crypto";

export function generateCouponCode(): string {
  const chars = "ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789";
  const random = randomBytes(6);
  const suffix = Array.from(random)
    .map((b) => chars[b % chars.length])
    .join("");
  return `BPHLA-${suffix}`;
}
```

Uniqueness dijamin dengan retry loop + database unique constraint.

---

## Desain Autentikasi (NextAuth.js v5)

```typescript
// lib/auth.ts
import NextAuth from "next-auth";
import Credentials from "next-auth/providers/credentials";
import { prisma } from "./prisma";
import bcrypt from "bcryptjs";

export const { handlers, auth, signIn, signOut } = NextAuth({
  providers: [
    Credentials({
      async authorize(credentials) {
        const user = await prisma.user.findUnique({
          where: { email: credentials.email as string },
          include: { member: true, admin: true },
        });
        if (!user) return null;
        const valid = await bcrypt.compare(
          credentials.password as string,
          user.passwordHash,
        );
        if (!valid) return null;
        return {
          id: user.id,
          email: user.email,
          role: user.role,
          memberId: user.member?.id,
        };
      },
    }),
  ],
  callbacks: {
    jwt({ token, user }) {
      if (user) {
        token.role = user.role;
        token.memberId = user.memberId;
      }
      return token;
    },
    session({ session, token }) {
      session.user.role = token.role;
      session.user.memberId = token.memberId;
      return session;
    },
  },
  pages: {
    signIn: "/login",
  },
});
```

---

## Middleware Route Protection

```typescript
// middleware.ts
import { auth } from "@/lib/auth";
import { NextResponse } from "next/server";

export default auth((req) => {
  const { pathname } = req.nextUrl;
  const session = req.auth;

  // Protect member routes
  if (pathname.startsWith("/dashboard") || pathname.startsWith("/profile")) {
    if (!session) return NextResponse.redirect(new URL("/login", req.url));
    if (session.user.role !== "MEMBER")
      return NextResponse.redirect(new URL("/login", req.url));
  }

  // Protect admin routes
  if (pathname.startsWith("/admin") && !pathname.startsWith("/admin/login")) {
    if (!session)
      return NextResponse.redirect(new URL("/admin/login", req.url));
    if (session.user.role !== "ADMIN")
      return NextResponse.redirect(new URL("/admin/login", req.url));
  }
});

export const config = {
  matcher: ["/dashboard/:path*", "/profile/:path*", "/admin/:path*"],
};
```

---

## Desain Email (Resend)

Template email yang diperlukan:

| Event                   | Penerima | Subject                                       |
| ----------------------- | -------- | --------------------------------------------- |
| Registrasi berhasil     | Member   | "Pendaftaran BERPAHALA Diterima"              |
| Pendaftaran di-approve  | Member   | "Pendaftaran Disetujui — Silakan Bayar Iuran" |
| Pendaftaran di-reject   | Member   | "Pendaftaran Tidak Disetujui"                 |
| Bukti transfer diterima | Admin    | "Bukti Transfer Baru dari [Nama Member]"      |
| Pembayaran dikonfirmasi | Member   | "Keanggotaan Aktif — Coupon Jourva Anda"      |
| Coupon di-revoke        | Member   | "Informasi Coupon Keanggotaan BERPAHALA"      |

---

## Desain PDF Kartu Member

Library: `@react-pdf/renderer` atau `puppeteer` (server-side)

Konten kartu member:

- Logo Asosiasi BERPAHALA
- Nama Member
- Nama Agency
- Nomor Izin PPIU/PIHK
- Nomor Anggota (format: `BPH-YYYYMMDD-XXXX`)
- Masa Berlaku (Aktif s/d: DD/MM/YYYY)
- QR Code (opsional, berisi nomor anggota)

---

## Desain Integrasi Jourva (Sisi .NET Backend)

Jourva perlu menambahkan dua HTTP call:

### 1. Saat Agency Input Coupon Code

```csharp
// POST https://berpahala.jourva.com/api/coupons/validate
var payload = JsonSerializer.Serialize(new { coupon_code = couponCode });
var signature = ComputeHmacSha256(payload, sharedSecret);

var response = await httpClient.PostAsync(
    "https://berpahala.jourva.com/api/coupons/validate",
    new StringContent(payload, Encoding.UTF8, "application/json")
    // Header: X-Signature: sha256={signature}
);
```

### 2. Setelah Coupon Berhasil Diapply

```csharp
// POST https://berpahala.jourva.com/api/webhooks/coupon-redeemed
var payload = JsonSerializer.Serialize(new {
    coupon_code = couponCode,
    redeemed_at = DateTime.UtcNow.ToString("o"),
    jourva_agency_id = agencyId
});
var signature = ComputeHmacSha256(payload, sharedSecret);
// Fire-and-forget atau background job
```

---

## Environment Variables

```env
# Database
DATABASE_URL="postgresql://user:password@31.97.220.52:5432/berpahala_db"

# NextAuth
NEXTAUTH_SECRET="[random 32+ char string]"
NEXTAUTH_URL="https://berpahala.jourva.com"

# Resend
RESEND_API_KEY="re_xxxxxxxxxxxx"
RESEND_FROM_EMAIL="noreply@berpahala.jourva.com"

# Jourva Integration
JOURVA_SHARED_SECRET="[random 32+ char string, sama di kedua sistem]"

# Upload
UPLOAD_MAX_SIZE_MB=5
```

---

## Pertimbangan Keamanan

1. **File Upload**: Validasi MIME type di server (bukan hanya ekstensi), simpan di luar `public/` jika memungkinkan atau gunakan signed URL untuk akses dokumen sensitif
2. **Rate Limiting**: Implementasi menggunakan `next-rate-limit` atau middleware custom pada endpoint login
3. **HMAC Timing Attack**: Gunakan `crypto.timingSafeEqual` untuk perbandingan signature
4. **SQL Injection**: Prisma ORM menggunakan parameterized queries secara default
5. **Password**: bcrypt dengan salt rounds 12
6. **Session**: NextAuth.js mengelola session token dengan rotasi otomatis
