# Implementation Plan: Phase 2 ERP Modules — Tour & Travel SaaS

## Overview

Rencana implementasi untuk 10 modul Phase 2 platform Tour & Travel SaaS. Modul dikelompokkan berdasarkan prioritas bisnis: Prioritas 1-3 (🔴 URGENT), Prioritas 4-7 (🟡 MEDIUM), Prioritas 8-10 (🟢 LOW). Stack: .NET 8 (C#), Angular 20, PostgreSQL 16, EF Core 8, CQRS + MediatR, Clean Architecture.

## Tasks

---

### 🔴 PRIORITAS 1-3: URGENT / CRITICAL

---

- [ ] 1. Modul 1: Tech Debt — Materiality Pricing
  - [ ] 1.1 Tambahkan field baru pada entity `JourneyActivity`: `EffectivePaxCount` (int), `IsMaterialityApplied` (bool). Buat EF Core migration untuk PostgreSQL.
    - Modifikasi entity `JourneyActivity` di Domain layer
    - Buat migration file via `dotnet ef migrations add AddMaterialityFieldsToJourneyActivity`
    - _Requirements: 1.1.5_

  - [ ] 1.2 Implementasi `IMaterialityPriceCalculationService` — extend `PriceCalculationService` yang sudah ada dengan logika materiality: `effectivePaxCount = max(actualPax, materiality ?? actualPax)`. Return `MaterialityPriceResult` dengan breakdown lengkap.
    - Buat interface `IMaterialityPriceCalculationService` dan implementasi `MaterialityPriceCalculationService`
    - Logika: jika `Materiality` null → abaikan, jika pax < materiality → gunakan materiality count
    - Register service di DI container
    - _Requirements: 1.1.1, 1.1.2, 1.1.3, 1.1.4, 1.1.6_

  - [ ]\* 1.3 Tulis property test untuk materiality effective pax calculation (Property 1)
    - **Property 1: Materiality effective pax calculation**
    - Gunakan FsCheck: untuk semua `actualPax` (≥1) dan `materiality` (nullable int), verifikasi `effectivePaxCount == max(actualPax, materiality ?? actualPax)` dan `effectivePaxCount >= actualPax`
    - **Validates: Requirements 1.1.1, 1.1.2, 1.1.3, 1.1.6**

  - [ ] 1.4 Buat MediatR Command `RecalculateJourneyPricingCommand` dan handler untuk menghitung ulang harga journey dengan materiality. Integrasikan dengan endpoint existing journey pricing.
    - Buat command, validator (FluentValidation), dan handler
    - Update API controller endpoint yang sudah ada
    - _Requirements: 1.1.1, 1.1.4_

  - [ ]\* 1.5 Tulis unit tests untuk `MaterialityPriceCalculationService` — test edge cases: materiality null, pax = materiality, pax > materiality, pax < materiality
    - _Requirements: 1.1.1, 1.1.2, 1.1.3_

- [ ] 2. Modul 1: Tech Debt — Negosiasi FullPaymentDueDays
  - [ ] 2.1 Buat entity `NegotiationRequest` di Domain layer dengan field: `Id`, `JourneyActivityId`, `AgencyId`, `SupplierId`, `RequestedDays`, `OriginalDays`, `ApprovedDays`, `Status` (enum: Pending, Approved, Rejected), `AgencyNotes`, `SupplierNotes`, `RequestedAt`, `RespondedAt`. Tambahkan field `NegotiationStatus` dan `NegotiatedFullPaymentDueDays` pada `JourneyActivity`. Buat EF Core migration.
    - Buat entity, enum, dan EF Core configuration (Fluent API)
    - Tambahkan DbSet di ApplicationDbContext
    - Terapkan RLS filter berdasarkan `AgencyId`
    - _Requirements: 1.2.1, 1.2.6, 1.2.7_
      - [ ] 2.2 Implementasi `INegotiationService` dengan method: `CreateNegotiationAsync`, `RespondNegotiationAsync`, `GetNegotiationHistoryAsync`. Validasi bahwa service memiliki `PaymentTermsEnabled = true` sebelum negosiasi.

    - Buat interface dan implementasi service
    - Throw `BusinessRuleException` jika `PaymentTermsEnabled` false
    - Update `JourneyActivity.NegotiationStatus` sesuai response
    - _Requirements: 1.2.2, 1.2.3, 1.2.4, 1.2.5, 1.2.6_

  - [ ] 2.3 Buat MediatR Commands dan Queries: `CreateNegotiationCommand`, `RespondNegotiationCommand`, `GetNegotiationHistoryQuery`. Buat API controller `NegotiationsController` dengan endpoints CRUD.
    - Buat commands, queries, validators, dan handlers
    - Buat `NegotiationsController` dengan endpoint: POST create, PUT respond, GET history
    - _Requirements: 1.2.1, 1.2.3, 1.2.4, 1.2.5_

  - [ ]\* 2.4 Tulis unit tests untuk `NegotiationService` — test flow: create → approve, create → reject, create tanpa PaymentTermsEnabled
    - _Requirements: 1.2.2, 1.2.4, 1.2.5_

- [ ] 3. Modul 1: Tech Debt — TravelerType dan Kalkulasi Harga
  - [ ] 3.1 Tambahkan enum `TravelerType` (Adult, Child, Infant) di Domain layer. Tambahkan field `TravelerType` dan `IsManualOverride` pada entity `Traveler`. Buat entity `TravelerTypePricingRule` dengan field: `AgencyId`, `ServiceType`, `TravelerType`, `DiscountType` (percentage/fixed/free), `DiscountValue`, `IsActive`. Buat EF Core migration.
    - Buat enum, modifikasi entity Traveler, buat entity TravelerTypePricingRule
    - Konfigurasi EF Core Fluent API dan DbSet
    - Terapkan RLS pada TravelerTypePricingRule
    - _Requirements: 1.3.1, 1.3.4_

  - [ ] 3.2 Implementasi `ITravelerTypeService` dengan method `DetectTravelerType(DateOfBirth, DepartureDate)`: Adult ≥12 tahun, Child 2-11 tahun, Infant <2 tahun. Default ke Adult jika DateOfBirth null. Implementasi `CalculateTravelerPriceAsync` untuk menerapkan pricing rule berdasarkan TravelerType.
    - Buat interface dan implementasi service
    - Logika auto-detection berdasarkan age bracket
    - Logika pricing: lookup TravelerTypePricingRule, apply discount
    - _Requirements: 1.3.2, 1.3.3, 1.3.5, 1.3.7_

  - [ ]\* 3.3 Tulis property test untuk TravelerType auto-detection (Property 2)
    - **Property 2: TravelerType auto-detection deterministic dan sesuai age bracket**
    - Gunakan FsCheck: untuk semua DateOfBirth dan DepartureDate valid, verifikasi age bracket benar dan idempotence
    - **Validates: Requirements 1.3.2, 1.3.7, 1.3.9**

  - [ ]\* 3.4 Tulis property test untuk total harga journey = sum harga per-traveler (Property 3)
    - **Property 3: TravelerType pricing — total harga journey = sum harga per-traveler**
    - Gunakan FsCheck: untuk semua list travelers dengan TravelerType dan pricing rules, verifikasi total = sum individual
    - **Validates: Requirements 1.3.5, 1.3.8**

  - [ ] 3.5 Buat MediatR Commands dan Queries: `DetectTravelerTypeCommand`, `UpdateTravelerTypeCommand`, `GetTravelerTypePricingRulesQuery`, `UpsertTravelerTypePricingRuleCommand`. Buat/update API endpoints.
    - Buat commands, queries, validators, handlers
    - Integrasikan auto-detection ke flow existing Traveler creation/update
    - Buat endpoint CRUD untuk TravelerTypePricingRule
    - _Requirements: 1.3.2, 1.3.3, 1.3.4, 1.3.6_

  - [ ]\* 3.6 Tulis unit tests untuk `TravelerTypeService` — test: age boundary (tepat 2 tahun, tepat 12 tahun), null DateOfBirth, manual override, pricing calculation
    - _Requirements: 1.3.2, 1.3.5, 1.3.7_

- [ ] 4. Checkpoint — Pastikan semua tests Modul 1 pass
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 5. Modul 2: Payment Gateway — DOKU Production Test
  - [ ] 5.1 Implementasi `IDokuProductionTestService` dengan method `RunEndToEndTestAsync`: orchestrate flow create checkout → generate signature → verify payment URL valid. Implementasi `ManualReconciliationAsync` untuk fallback jika webhook tidak diterima dalam 5 menit.
    - Buat interface dan implementasi service
    - Gunakan `DokuPaymentService` dan `PaymentGatewayFactory` yang sudah ada
    - Tambahkan comprehensive logging di setiap tahap (request, response, webhook payload)
    - _Requirements: 2.1.1, 2.1.2, 2.1.6, 2.1.7, 2.1.8_

  - [ ] 5.2 Buat endpoint webhook handler untuk DOKU production: verifikasi signature via `VerifyWebhookSignature`, update status `BookingInvoice` dan `BookingPayment`. Tambahkan logging lengkap.
    - Buat/update webhook controller endpoint
    - Validasi signature, return HTTP 400 jika invalid
    - Update payment status di database secara atomic
    - _Requirements: 2.1.3, 2.1.4, 2.1.8_

  - [ ] 5.3 Buat MediatR Command `RunDokuProductionTestCommand` dan API endpoint `POST /api/admin/payment-gateway/doku-test` untuk trigger test. Buat `ManualReconciliationCommand` dan endpoint untuk reconciliation manual.
    - Buat commands, handlers, dan controller endpoints
    - Endpoint hanya accessible oleh admin role
    - Support test untuk subscription dan booking payments
    - _Requirements: 2.1.1, 2.1.5, 2.1.7_

  - [ ]\* 5.4 Tulis unit tests untuk DOKU webhook signature verification dan status update flow
    - _Requirements: 2.1.3, 2.1.4_

- [x] 6. Modul 3: Invoice & PDF — Setup Engine dan Penomoran
  - [x] 6.1 Tambahkan NuGet package QuestPDF. Buat entity `InvoiceSequence` (AgencyId, Year, Month, LastSequence) dan entity `Invoice` (InvoiceNumber format `INV-YYYYMM-NNNN`, InvoiceDate, DueDate, Subtotal, DiscountAmount, DPP, PPNRate, PPNAmount, TotalAmount, IsTaxInclusive, Status, PdfUrl). Buat entity `InvoiceLineItem` (InvoiceId, Description, Quantity, UnitPrice, Subtotal, SortOrder). Buat EF Core migration dengan unique constraint pada InvoiceNumber per agency.
    - Tambahkan QuestPDF ke project dependencies
    - Buat entities, enums, EF Core configurations
    - Terapkan RLS dan unique constraint
    - _Requirements: 3.1.1, 3.2.1, 3.2.5_

  - [x] 6.2 Implementasi `IInvoiceNumberGenerator` — atomic sequential number generation menggunakan `SELECT FOR UPDATE` pada tabel `InvoiceSequence`. Format: `INV-YYYYMM-NNNN`, reset counter setiap awal bulan baru.
    - Buat interface dan implementasi service
    - Gunakan database-level locking untuk thread-safety
    - Auto-create InvoiceSequence record jika belum ada untuk bulan tersebut
    - _Requirements: 3.2.1, 3.2.2, 3.2.3, 3.2.4, 3.2.5_

  - [ ]\* 6.3 Tulis property test untuk invoice numbering (Property 4)
    - **Property 4: Invoice numbering — sequential, gapless, unique, dan format valid**
    - Gunakan FsCheck: untuk N invoice dalam satu agency/bulan, verifikasi sequential 0001..N, gapless, unique, format valid
    - **Validates: Requirements 3.2.1, 3.2.2, 3.2.5, 3.2.6**

  - [x] 6.4 Implementasi `ITaxCalculationService` — kalkulasi PPN 11% dengan dukungan mode tax-inclusive dan tax-exclusive. Invariant: `DPP + PPN == Total`. Tax rate configurable (default 11%).
    - Buat interface dan implementasi service
    - Mode inclusive: `DPP = Total / (1 + rate)`, `PPN = Total - DPP`
    - Mode exclusive: `PPN = DPP × rate`, `Total = DPP + PPN`
    - Gunakan rounding strategy yang konsisten (banker's rounding)
    - _Requirements: 3.3.1, 3.3.2, 3.3.4, 3.3.5, 3.3.6_

  - [ ]\* 6.5 Tulis property test untuk tax calculation (Property 5)
    - **Property 5: Tax calculation — DPP + PPN = Total (invariant)**
    - Gunakan FsCheck: untuk semua amount > 0 dan kedua mode, verifikasi `DPP + PPN == Total`
    - **Validates: Requirements 3.3.1, 3.3.4, 3.3.5, 3.3.6, 3.3.7**

  - [ ]\* 6.6 Tulis unit tests untuk `TaxCalculationService` dan `InvoiceNumberGenerator` — test edge cases: amount 0, concurrent generation, month rollover
    - _Requirements: 3.2.3, 3.3.5, 3.3.6_

- [x] 7. Modul 3: Invoice & PDF — Template dan Email Delivery
  - [x] 7.1 Implementasi `IPdfInvoiceService` menggunakan QuestPDF — buat template PDF invoice profesional dengan: header (logo agency, nama, alamat, kontak), info customer, nomor invoice, tanggal terbit/jatuh tempo, detail items (tabel), ringkasan (subtotal, diskon, DPP, PPN, total), info pembayaran, terms & conditions. Format A4 portrait, support Unicode (Bahasa Indonesia, Arab).
    - Buat interface dan implementasi service
    - Buat QuestPDF document template class
    - Load agency branding dari database (logo, nama, alamat)
    - Pastikan file size < 2MB dan generation time < 3 detik
    - _Requirements: 3.1.2, 3.1.3, 3.1.4, 3.1.5, 3.4.1, 3.4.2, 3.4.3, 3.4.4, 3.4.5, 3.4.6, 3.4.7, 3.4.8_

  - [x] 7.2 Buat entity `EmailDeliveryLog` (InvoiceId, RecipientEmail, Status, RetryCount, SentAt, LastRetryAt). Implementasi `IInvoiceEmailService` — kirim invoice PDF via Resend API dengan template email profesional. Implementasi retry logic (max 3 kali, exponential backoff). Catat status pengiriman.
    - Buat entity dan EF Core migration
    - Buat interface dan implementasi service
    - Integrasikan dengan Resend API yang sudah dikonfigurasi
    - Implementasi background retry mechanism
    - _Requirements: 3.5.1, 3.5.2, 3.5.3, 3.5.4, 3.5.5, 3.5.6_

  - [x] 7.3 Buat MediatR Commands dan Queries: `GenerateInvoiceCommand`, `SendInvoiceEmailCommand`, `ResendInvoiceEmailCommand`, `GetInvoiceQuery`, `GetInvoiceListQuery`. Buat `InvoicesController` dengan endpoints: POST generate, POST send-email, POST resend-email, GET by id, GET list.
    - Buat commands, queries, validators, handlers
    - Buat controller dengan endpoints lengkap
    - Endpoint resend untuk kirim ulang manual dari dashboard
    - _Requirements: 3.5.1, 3.5.7_

  - [ ]\* 7.4 Tulis unit tests untuk `PdfInvoiceService` dan `InvoiceEmailService` — test: PDF generation, email send success/failure, retry logic
    - _Requirements: 3.1.5, 3.5.5, 3.5.6_

- [ ] 8. Checkpoint — Pastikan semua tests Modul 2 dan 3 pass
  - Ensure all tests pass, ask the user if questions arise.

---

### 🟡 PRIORITAS 4-7: MEDIUM

---

- [x] 9. Modul 4: Amadeus Integration — Flight Search
  - [x] 9.1 Buat konfigurasi Amadeus API client: registrasi HttpClient di DI, konfigurasi API key/secret dari appsettings, implementasi OAuth2 token management (client credentials flow).
    - Buat `AmadeusApiClient` class dengan HttpClient
    - Konfigurasi base URL, credentials, dan token refresh
    - Buat `AmadeusOptions` configuration class
    - _Requirements: 4.1.1_

  - [x] 9.2 Implementasi `IAmadeusFlightSearchService` — integrasi Amadeus Flight Offers Search API. Support pencarian one-way, round-trip, multi-city. Parameter: origin, destination, departure date, return date, jumlah penumpang (adult/child/infant), cabin class. Return hasil dengan: airline, nomor penerbangan, waktu, durasi, harga, ketersediaan.
    - Buat interface, request/response DTOs, dan implementasi service
    - Map Amadeus API response ke domain model `FlightSearchResult`
    - Implementasi filter (harga, airline, transit, waktu) dan sorting (harga, durasi, waktu)
    - _Requirements: 4.1.2, 4.1.3, 4.1.4, 4.1.5, 4.1.6_

  - [x] 9.3 Implementasi caching layer untuk hasil pencarian penerbangan — cache selama 15 menit menggunakan IMemoryCache atau IDistributedCache. Cache key berdasarkan search parameters.
    - Buat caching decorator atau middleware
    - Cache invalidation setelah 15 menit
    - Fallback ke API call jika cache miss
    - _Requirements: 4.1.7_

  - [x] 9.4 Buat MediatR Query `SearchFlightsQuery` dan handler. Buat `FlightsController` dengan endpoint `GET /api/flights/search`. Handle Amadeus API unavailable dengan error message informatif.
    - Buat query, validator, handler, dan controller
    - Return user-friendly error jika API unavailable
    - _Requirements: 4.1.1, 4.1.8_

  - [ ]\* 9.5 Tulis unit tests untuk `AmadeusFlightSearchService` — test: search parameters mapping, response parsing, cache hit/miss, API error handling
    - _Requirements: 4.1.2, 4.1.7, 4.1.8_

- [x] 10. Modul 4: Amadeus Integration — Flight Booking
  - [x] 10.1 Implementasi `IAmadeusFlightBookingService` — integrasi Amadeus Flight Booking API. Method `CreateBookingAsync`: terima detail penumpang (nama, tanggal lahir, paspor, kewarganegaraan), return PNR. Method `CancelBookingAsync`: pembatalan booking via Amadeus API.
    - Buat interface, request/response DTOs, dan implementasi service
    - Simpan booking detail di database lokal, hubungkan ke `JourneyActivity`
    - Implementasi rollback local booking jika Amadeus booking gagal
    - _Requirements: 4.2.1, 4.2.2, 4.2.3, 4.2.4, 4.2.6, 4.2.7_

  - [x] 10.2 Buat MediatR Commands: `CreateFlightBookingCommand`, `CancelFlightBookingCommand`. Buat endpoints di `FlightsController`: POST booking, DELETE booking. Generate e-ticket dengan PNR dan detail penerbangan.
    - Buat commands, validators, handlers
    - Buat endpoint untuk create dan cancel booking
    - Generate e-ticket document
    - _Requirements: 4.2.3, 4.2.5, 4.2.7_

  - [ ]\* 10.3 Tulis unit tests untuk `AmadeusFlightBookingService` — test: booking success, booking failure + rollback, cancellation
    - _Requirements: 4.2.3, 4.2.6, 4.2.7_

- [ ] 11. Modul 5: Passport OCR — Upload dan MRZ Parsing
  - [ ] 11.1 Implementasi `IMrzParserService` — parsing Machine Readable Zone (MRZ) passport. Method `ParseMrz`: ekstrak full name, date of birth, gender, nationality, passport number, passport expiry, issuing country dari MRZ text. Method `FormatToMrz`: format MrzData kembali ke MRZ string.
    - Buat interface, `MrzData` record, dan implementasi service
    - Implementasi parsing sesuai ICAO 9303 MRZ format (TD3 untuk passport)
    - Handle check digit validation
    - _Requirements: 5.1.4, 5.1.9_

  - [ ]\* 11.2 Tulis property test untuk MRZ round-trip (Property 6)
    - **Property 6: MRZ round-trip — parse kemudian format menghasilkan data equivalent**
    - Gunakan FsCheck: untuk semua valid `MrzData`, `ParseMrz(FormatToMrz(data))` menghasilkan data equivalent
    - **Validates: Requirements 5.1.9**

  - [ ] 11.3 Implementasi `IPassportOcrService` — upload gambar passport ke MinIO, jalankan OCR/MRZ extraction. Support format JPEG, PNG, PDF. Return `OcrResult` dengan extracted data dan confidence score.
    - Buat interface dan implementasi service
    - Integrasikan dengan MinIO storage untuk file upload
    - Gunakan MRZ parser library atau Tesseract OCR untuk text extraction
    - Handle OCR failure: return partial result + error message
    - _Requirements: 5.1.1, 5.1.2, 5.1.3, 5.1.7_

  - [ ] 11.4 Buat MediatR Commands: `UploadPassportCommand`, `ConfirmPassportDataCommand`. Buat `PassportController` dengan endpoints: POST upload (multipart/form-data), POST confirm. Auto-fill Traveler fields dari extracted data setelah user confirmation.
    - Buat commands, validators, handlers, dan controller
    - Endpoint upload: terima file, jalankan OCR, return extracted data untuk review
    - Endpoint confirm: simpan data ke Traveler entity, link gambar passport
    - _Requirements: 5.1.5, 5.1.6, 5.1.8_

  - [ ]\* 11.5 Tulis unit tests untuk `MrzParserService` — test: valid MRZ parsing, invalid MRZ handling, edge cases (nama panjang, karakter khusus)
    - _Requirements: 5.1.4, 5.1.7_

- [ ] 11A. Modul 5: Passport OCR — Frontend Implementation (Angular)
  - **LOCATION**: Integrate into existing `document-list.component` at `/agency/bookings/detail/:id` in "Traveler Documents" tab
  - **APPROACH**: Add "Upload Passport with OCR" button alongside existing "Create Document" button, use modal workflow for upload → review → confirm → auto-create document record
  - [ ] 11A.1 Buat model dan interface TypeScript untuk Passport OCR di `src/app/features/agency/models/passport-ocr.model.ts` — buat interface `PassportOcrResult`, `MrzData`, `OcrConfidence`. Buat enum `PassportUploadStatus`.
    - Interface `PassportOcrResult`: `mrzData`, `confidence`, `imageUrl`, `status`, `errors`
    - Interface `MrzData`: `fullName`, `dateOfBirth`, `gender`, `nationality`, `passportNumber`, `passportExpiry`, `issuingCountry`
    - Interface `OcrConfidence`: `overall`, `fieldConfidence` (per field)
    - Enum `PassportUploadStatus`: `Uploading`, `Processing`, `Success`, `Failed`, `PartialSuccess`
    - _Requirements: 5.1.1, 5.1.2, 5.1.4_

  - [ ] 11A.2 Buat service `PassportOcrService` di `src/app/features/agency/services/passport-ocr.service.ts` — implementasi method `uploadPassport(file: File): Observable<PassportOcrResult>` dan `confirmPassportData(travelerId: string, data: MrzData): Observable<void>`.
    - Method `uploadPassport`: upload file ke backend endpoint `/api/passport/upload`, handle progress, return OCR result
    - Method `confirmPassportData`: POST ke `/api/passport/confirm` dengan traveler ID dan extracted data
    - Handle error responses dan retry logic
    - _Requirements: 5.1.1, 5.1.5, 5.1.6_

  - [ ] 11A.3 Buat komponen `PassportUploadComponent` di `src/app/features/agency/components/passport-upload/` — UI untuk upload passport dengan drag & drop, file picker, dan preview.
    - Template: drag & drop zone, file input (accept: image/jpeg, image/png, application/pdf), preview area
    - Support drag & drop dan click to upload
    - Validasi file: max size 5MB, format JPEG/PNG/PDF
    - Show upload progress bar
    - Display preview gambar passport yang diupload
    - _Requirements: 5.1.1, 5.1.2_

  - [ ] 11A.4 Buat komponen `PassportOcrReviewComponent` di `src/app/features/agency/components/passport-ocr-review/` — UI untuk review dan edit hasil OCR sebelum konfirmasi.
    - Display extracted data dalam form editable (nama, tanggal lahir, gender, nationality, passport number, expiry, issuing country)
    - Show confidence score per field (visual indicator: high/medium/low)
    - Highlight fields dengan confidence rendah (<70%) untuk manual review
    - Button: "Confirm & Auto-fill" dan "Cancel"
    - Side-by-side view: passport image preview dan form data
    - _Requirements: 5.1.4, 5.1.6, 5.1.8_

  - [ ] 11A.5 Integrasikan Passport OCR ke Document List Component — tambahkan button "Upload Passport with OCR" pada `document-list.component` di booking detail page (`/agency/bookings/detail/:id` tab "Traveler Documents").
    - Tambahkan button "Upload Passport with OCR" di sebelah button "Create Document" yang sudah ada
    - Button membuka modal dengan `PassportUploadComponent`
    - Setelah upload success, tampilkan `PassportOcrReviewComponent` dalam modal untuk review extracted data
    - Setelah confirm, auto-create document record dengan type "Passport" dan auto-fill document fields (document_number, expiry_date) dari OCR result
    - Link passport image ke document record (file_url, file_name)
    - Optionally: jika traveler belum ada data passport, update traveler fields (date_of_birth, nationality, gender) dari OCR
    - Handle partial success: auto-fill fields dengan confidence tinggi, biarkan kosong untuk confidence rendah
    - Reload document list setelah berhasil create document
    - _Requirements: 5.1.6, 5.1.8_

  - [ ] 11A.6 Update `document-list.component.ts` dan `document-list.component.html` — tambahkan UI controls dan logic untuk passport OCR workflow.
    - Di template HTML: tambahkan button "Upload Passport with OCR" dengan icon `pi pi-camera` di header section, sebelah button "Create Document"
    - Di component TS: tambahkan property `showPassportOcrDialog = false` untuk control modal visibility
    - Tambahkan method `onUploadPassportWithOcr()` yang set `showPassportOcrDialog = true`
    - Tambahkan method `onPassportOcrCompleted(ocrResult: PassportOcrResult)` yang:
      - Create document via DocumentActions.CreateDocument dengan data dari OCR
      - Dispatch action untuk reload documents
      - Show success toast
      - Close modal
    - Import dan tambahkan `PassportUploadComponent` dan `PassportOcrReviewComponent` ke imports array
    - Tambahkan `<app-passport-upload-dialog>` dan `<app-passport-ocr-review-dialog>` ke template dengan binding ke `showPassportOcrDialog`
    - _Requirements: 5.1.5, 5.1.6, 5.1.8_

  - [ ] 11A.7 Implementasi error handling dan user feedback — toast notifications, error messages, loading states.
    - Loading state: "Uploading passport...", "Processing OCR...", "Saving data..."
    - Success toast: "Passport scanned successfully! Please review the data."
    - Error toast: "Failed to scan passport. Please try again or enter manually."
    - Partial success warning: "Some fields could not be extracted. Please fill them manually."
    - Validation errors: display inline pada form fields
    - _Requirements: 5.1.7_

  - [ ] 11A.8 Buat NGXS state management untuk Passport OCR — state, actions, dan selectors di `src/app/features/agency/store/passport-ocr/`.
    - State: `passportOcrResult`, `uploadStatus`, `isProcessing`, `error`
    - Actions: `UploadPassport`, `UploadPassportSuccess`, `UploadPassportFailure`, `ConfirmPassportData`, `ResetPassportOcr`
    - Selectors: `selectPassportOcrResult`, `selectUploadStatus`, `selectIsProcessing`, `selectOcrError`
    - _Requirements: 5.1.5, 5.1.6_

  - [ ]\* 11A.9 Tulis unit tests untuk `PassportOcrService` dan komponen — test: upload success, upload failure, OCR result parsing, form auto-fill, validation.
    - Test service: mock HTTP calls, test error handling, test retry logic
    - Test components: test file upload, test drag & drop, test form auto-fill, test validation
    - _Requirements: 5.1.1, 5.1.7_

- [ ] 12. Checkpoint — Pastikan semua tests Modul 4 dan 5 pass
  - Ensure all tests pass, ask the user if questions arise.

- [x] 13. Modul 6: Funder Flow — Role, Entity, dan Konfigurasi
  - [x] 13.1 Tambahkan role `FUNDER` ke Auth system. Buat entity `Funder` (UserId, CompanyName, ContactPerson, Phone, Email, BankAccountNumber, BankName, Status). Buat entity `FundingConfig` (JourneyId, ReturnPercentage, IsFundingPhase, TotalFundingNeeded, FundingStatus). Buat entity `FundingTransaction` (FundingConfigId, FunderId, Amount, Status, PaymentReference, FundedAt). Buat entity `FunderPayment` (FundingTransactionId, FunderId, SupplierId, JourneyActivityId, Amount, PaymentType, Status, CompletedAt). Buat EF Core migration. Terapkan RLS pada semua entity baru.
    - Buat entities, enums, EF Core configurations
    - Tambahkan FUNDER role ke permission system
    - Konfigurasi RLS policies
    - Buat halaman registrasi dan profil funder
    - _Requirements: 6.1.1, 6.1.2, 6.1.3, 6.1.4, 6.1.5_

  - [x] 13.2 Implementasi `IFundingService` — method `ConfigureFundingAsync`: validasi `ReturnPercentage` dalam range [0.1, 50.0], set `TotalFundingNeeded` = BaseCost journey. Tambahkan section "Funding Configuration" pada journey creation flow.
    - Buat interface dan implementasi service
    - Validasi range ReturnPercentage
    - Toggle IsFundingPhase untuk menampilkan/sembunyikan di Funding List
    - _Requirements: 6.2.1, 6.2.2, 6.2.3, 6.2.4, 6.2.5, 6.2.6_

  - [ ]\* 13.3 Tulis property test untuk ReturnPercentage validation (Property 8)
    - **Property 8: ReturnPercentage validation — range 0.1% sampai 50%**
    - Gunakan FsCheck: verifikasi validasi menerima [0.1, 50.0] dan menolak di luar range
    - **Validates: Requirements 6.2.4**

  - [ ]\* 13.4 Tulis property test untuk funding list filtering (Property 7)
    - **Property 7: Funding list filtering — journey muncul iff IsFundingPhase = true**
    - Gunakan FsCheck: untuk semua FundingConfig, journey muncul di list iff `IsFundingPhase == true` dan `FundingStatus == "open"`
    - **Validates: Requirements 6.2.3, 6.2.5**

- [x] 14. Modul 6: Funder Flow — Pendanaan, Split Payment, dan Bagi Hasil
  - [x] 14.1 Implementasi funding transaction flow: `CreateFundingTransactionAsync` (buat transaksi pending), `ProcessFundingPaymentAsync` (proses pembayaran via payment gateway). Buat Funding List page query yang menampilkan journey dengan `IsFundingPhase = true` dan `FundingStatus = open`.
    - Implementasi method di `FundingService`
    - Integrasikan dengan `PaymentGatewayFactory` untuk pembayaran funder
    - Update `FundingConfig.FundingStatus` ke "funded" saat fully funded
    - _Requirements: 6.3.1, 6.3.2, 6.3.3, 6.3.4, 6.3.5, 6.3.6_

  - [x] 14.2 Implementasi `IFunderSplitPaymentService` — split pembayaran funder ke supplier-supplier berdasarkan JourneyActivity cost breakdown. Buat `FunderPayment` record per supplier. Implementasi retry logic jika split payment gagal. Kirim notifikasi ke supplier.
    - Buat interface dan implementasi service
    - Split berdasarkan proporsi cost per JourneyActivity
    - Update `PaymentStatus` pada JourneyActivity ke "fully_paid"
    - Retry + log untuk manual reconciliation jika gagal
    - _Requirements: 6.4.1, 6.4.2, 6.4.3, 6.4.4, 6.4.5_

  - [x] 14.3 Implementasi kalkulasi dan release bagi hasil: `CalculateBagiHasilAsync` — hitung `(SellingPrice - BaseCost) × ReturnPercentage / 100`. `ReleaseBagiHasilAsync` — disbursement ke funder via payment gateway saat semua booking fully_paid. Buat funder dashboard: total invested, total bagi hasil, pending, ROI.
    - Implementasi method di `FundingService`
    - Buat `FunderPayment` dengan type "bagi_hasil"
    - Buat query untuk funder dashboard metrics
    - _Requirements: 6.5.1, 6.5.2, 6.5.3, 6.5.4, 6.5.5_

  - [ ]\* 14.4 Tulis property test untuk bagi hasil calculation (Property 9)
    - **Property 9: Bagi hasil calculation — amount = profit × return percentage**
    - Gunakan FsCheck: untuk semua SellingPrice, BaseCost, ReturnPercentage, verifikasi `bagiHasil == (SellingPrice - BaseCost) × ReturnPercentage / 100`
    - **Validates: Requirements 6.5.1, 6.5.2, 6.5.6**

  - [x] 14.5 Buat MediatR Commands dan Queries: `ConfigureFundingCommand`, `CreateFundingTransactionCommand`, `ProcessFundingPaymentCommand`, `CalculateBagiHasilQuery`, `ReleaseBagiHasilCommand`, `GetFundingListQuery`, `GetFunderDashboardQuery`. Buat `FundingController` dan `FunderController` dengan endpoints lengkap.
    - Buat commands, queries, validators, handlers
    - Buat controllers dengan endpoints untuk agency (configure funding) dan funder (list, invest, dashboard)
    - _Requirements: 6.2.1, 6.3.1, 6.5.5_

  - [ ]\* 14.6 Tulis unit tests untuk `FundingService` dan `FunderSplitPaymentService` — test: funding flow end-to-end, split payment calculation, bagi hasil edge cases (zero profit)
    - _Requirements: 6.3.3, 6.4.1, 6.5.2_

- [x] 14A. Modul 6: Funder Flow — Extended Journey Detail API (Backend)
  - [x] 14A.1 Buat entity `JourneyItinerary` (JourneyId FK, Day int, Title string, City string, Activities JSON string[], SortOrder int). Buat entity `JourneyHighlight` (JourneyId FK, Text string, SortOrder int). Buat entity `JourneyCostBreakdown` (JourneyId FK, Category string, Label string, Amount decimal, Percentage decimal, Icon string, Color string, SortOrder int). Buat entity `JourneyDocument` (JourneyId FK, Name string, Type string, Status string, Icon string, Description string, FileUrl string nullable). Buat EF Core migration. Terapkan RLS. Tambahkan DbSet dan Fluent API configuration.
    - Buat 4 entities baru di Domain layer
    - Tambahkan navigation properties pada entity `Journey`
    - Buat migration: `dotnet ef migrations add AddJourneyDetailEntities`
    - _Requirements: 6.3a.2, 6.3a.3, 6.3a.4, 6.3a.5, 6.3a.6, 6.3a.7_

  - [x] 14A.2 Extend `FundingJourneyDetailDto` di `FunderController.cs` — tambahkan field: `Highlights` (List<string>), `Itinerary` (List<ItineraryDayDto>), `IncludedServices` (List<IncludedServiceDto>), `CostBreakdown` (List<CostBreakdownItemDto>), `Documents` (List<JourneyDocumentDto>), `AgencyInfo` (AgencyInfoDto). Buat semua DTO classes sesuai design document. Update endpoint `GET /api/funder/funding-list/{journeyId}` untuk Include dan map semua relasi baru.
    - Extend DTO yang sudah ada, JANGAN buat DTO baru terpisah
    - Tambahkan `.Include(j => j.JourneyItineraries)`, `.Include(j => j.JourneyHighlights)`, `.Include(j => j.JourneyCostBreakdowns)`, `.Include(j => j.JourneyDocuments)` pada query
    - Map `AgencyInfo` dari data Agency entity (CompanyName, total journeys count, years operating, rating, verified status)
    - Map `IncludedServices` dari `JourneyActivities` yang sudah ada (icon berdasarkan SourceType, label, detail)
    - Return empty arrays jika data belum diisi (bukan error)
    - _Requirements: 6.3a.1, 6.3a.8, 6.3a.9_

  - [x] 14A.3 Buat MediatR Query `GetFundingJourneyDetailQuery` dan handler — pindahkan logic dari inline controller ke proper CQRS handler. Query harus Include semua relasi baru dan return `FundingJourneyDetailDto` lengkap.
    - Buat query class dengan `JourneyId` parameter
    - Buat handler yang melakukan query dengan semua Include
    - Update `FunderController.GetJourneyDetail` untuk menggunakan MediatR
    - _Requirements: 6.3a.9_

  - [x] 14A.4 Buat CRUD endpoints untuk agency mengelola data journey detail: `POST /api/journey/{id}/itinerary` (batch upsert), `POST /api/journey/{id}/highlights` (batch upsert), `POST /api/journey/{id}/cost-breakdown` (batch upsert), `POST /api/journey/{id}/documents` (CRUD). Buat MediatR Commands dan handlers.
    - Buat commands: `UpsertJourneyItineraryCommand`, `UpsertJourneyHighlightsCommand`, `UpsertJourneyCostBreakdownCommand`, `ManageJourneyDocumentCommand`
    - Tambahkan endpoints di `JourneyController` atau buat `JourneyDetailController`
    - Validasi: hanya agency pemilik journey yang bisa edit
    - _Requirements: 6.3a.2, 6.3a.3, 6.3a.5, 6.3a.6_

- [x] 14B. Modul 6: Funder Flow — Investment Detail API (Backend)
  - [x] 14B.1 Buat entity `InvestmentMilestone` (FundingTransactionId FK, Date DateTime, Label string, Status string done/upcoming, SortOrder int). Buat entity `RepaymentSchedule` (FundingTransactionId FK, DueDate DateTime, Description string, Amount decimal, Status string pending/paid/overdue, Proof string nullable). Buat entity `InvestmentNotification` (FundingTransactionId FK, Date DateTime, Type string info/success/warning/error, Message string). Buat EF Core migration. Terapkan RLS.
    - Buat 3 entities baru di Domain layer
    - Tambahkan navigation properties pada entity `FundingTransaction`
    - Buat migration: `dotnet ef migrations add AddInvestmentDetailEntities`
    - _Requirements: 6.6.3, 6.6.4, 6.6.6_

  - [x] 14B.2 Buat `InvestmentDetailDto` dan semua sub-DTOs sesuai design document: `MilestoneDto`, `RepaymentScheduleItemDto`, `WaterfallDto`, `InvestmentNotificationDto`. Buat MediatR Query `GetInvestmentDetailQuery` dan handler — query FundingTransaction dengan Include semua relasi, hitung portfolio monitoring fields (total_exposure, outstanding_principal, accrued_yield, expected_repayment, overdue_days, health_status) dari data FundingTransaction + FunderPayments.
    - `total_exposure` = FundingTransaction.Amount
    - `outstanding_principal` = Amount - sum(FunderPayments where PaymentType="bagi_hasil" and Status="completed").Principal portion
    - `accrued_yield` = sum(FunderPayments where PaymentType="bagi_hasil" and Status="completed").Amount
    - `expected_repayment` = Amount + (Amount × ReturnPercentage / 100)
    - `overdue_days` = hitung dari DueDate repayment schedule yang overdue
    - `health_status` = "settled" jika semua paid, "healthy" jika on track, "at_risk" jika mendekati due, "overdue" jika lewat due
    - Waterfall: `principal` = Amount, `yield` = Amount × ReturnPercentage / 100, `platform_fee` = yield × platform_fee_rate, `partner_fee` = 0, `residual_to_agency` = yield - platform_fee, `total_to_funder` = principal + yield
    - _Requirements: 6.6.2, 6.6.3, 6.6.4, 6.6.5, 6.6.6_

  - [x] 14B.3 Buat endpoint `GET /api/funder/my-investments/{transactionId}` di `FunderController` — return `InvestmentDetailDto`. Validasi bahwa transaction milik funder yang sedang login (cek FunderId dari JWT). Return 403 jika bukan miliknya, 404 jika tidak ditemukan.
    - Tambahkan endpoint di FunderController
    - Gunakan MediatR query dari 14B.2
    - Validasi ownership via CurrentUserService
    - _Requirements: 6.6.8_

  - [x] 14B.4 Update endpoint `GET /api/funder/my-investments` — saat ini menggunakan `GetFunderDashboardQuery` dan return `dashboard.RecentInvestments`. Buat query terpisah `GetMyInvestmentsQuery` yang return SEMUA investasi (bukan hanya 10 recent). Return `List<MyInvestmentDto>` dengan semua field sesuai frontend contract.
    - Buat `GetMyInvestmentsQuery` dan handler terpisah
    - Query semua FundingTransactions milik funder (bukan hanya 10)
    - Include FundingConfig → Journey → Agency untuk mapping
    - _Requirements: 6.6.9_

  - [x] 14B.5 Buat service `IInvestmentMilestoneService` — auto-generate milestones saat FundingTransaction status berubah. Milestones: "Pendanaan Dikonfirmasi" (saat funded), "Pembayaran ke Supplier" (saat split payment), "Booking Jamaah Dibuka" (manual/event), "Keberangkatan" (dari Journey.DepartureDate), "Kepulangan" (dari Journey.ReturnDate), "Pelunasan Jamaah" (saat semua booking paid), "Bagi Hasil Dirilis" (saat bagi hasil released).
    - Buat interface dan implementasi service
    - Auto-create milestones saat FundingTransaction dibuat
    - Update milestone status saat event terjadi
    - _Requirements: 6.6.3_

  - [x] 14B.6 Buat service `IRepaymentScheduleService` — auto-generate repayment schedule saat FundingTransaction funded. Default: satu entry "Bagi Hasil + Principal" dengan due_date = Journey.ReturnDate + 30 hari. Update status saat pembayaran dilakukan.
    - Buat interface dan implementasi service
    - Auto-create schedule saat transaction funded
    - Update status dan proof saat payment completed
    - _Requirements: 6.6.4_

- [x] 14C. Modul 6: Funder Flow — Funding Decision API (Backend)
  - [x] 14C.1 Buat MediatR Command `CreateFundingTransactionCommand` dengan field: `FundingConfigId` (Guid), `Amount` (decimal), `TermsAccepted` (bool), `RiskAcknowledged` (bool). Buat FluentValidation validator: Amount > 0, Amount ≤ TotalFundingNeeded, TermsAccepted = true, RiskAcknowledged = true. Buat handler yang membuat FundingTransaction dan return payment URL.
    - Tambahkan field `TermsAccepted` dan `RiskAcknowledged` pada entity `FundingTransaction`
    - Buat command, validator, handler
    - Handler: lookup FundingConfig, validasi funding_status = "open", create transaction, generate payment URL via PaymentGatewayFactory
    - Return `CreateFundingTransactionResponse` dengan transactionId, paymentUrl, status
    - _Requirements: 6.3b.1, 6.3b.2, 6.3b.4, 6.3b.5, 6.3b.6, 6.3b.7_

  - [x] 14C.2 Buat endpoint `POST /api/funder/funding-transaction` di `FunderController` — terima `CreateFundingTransactionRequest`, validasi funder authenticated, delegate ke MediatR command. Support partial funding (amount < total_funding_needed).
    - Tambahkan endpoint di FunderController
    - Validasi funder role dan authentication
    - _Requirements: 6.3b.2, 6.3b.6, 6.3b.7_

- [x] 14D. Modul 6: Funder Flow — Frontend Integrasi ke Real API
  - [x] 14D.1 Update `funder-api.service.ts` — ganti 4 method mock (`getFundingList`, `getJourneyDetail`, `getDashboard`, `getMyInvestments`) dari `of()` ke `this.http.get()` yang hit real API endpoints. Tambahkan method baru: `getInvestmentDetail(transactionId: string)` → `GET /api/funder/my-investments/{transactionId}`, `createFundingTransaction(request)` → `POST /api/funder/funding-transaction`.
    - Ganti `of(MOCK_FUNDING_LIST)` → `this.http.get<FundingListItem[]>(\`${this.base}/funding-list\`, { params })`
    - Ganti `of({ ...item, ...extra })` → `this.http.get<FundingJourneyDetail>(\`${this.base}/funding-list/${journeyId}\`)`
    - Ganti `of(MOCK_DASHBOARD)` → `this.http.get<FunderDashboard>(\`${this.base}/dashboard\`)`
    - Ganti `of(MOCK_INVESTMENTS)` → `this.http.get<MyInvestment[]>(\`${this.base}/my-investments\`)`
    - Hapus semua MOCK\_\* constants dari file
    - _Requirements: 6.3.1, 6.3a.9, 6.5.5, 6.6.8, 6.6.9_

  - [x] 14D.2 Update `investment-detail.component.ts` — hapus inline `MOCK_INVESTMENT_DETAILS` constant. Inject `FunderApiService` dan panggil `getInvestmentDetail(id)` di `ngOnInit`. Tambahkan interface `InvestmentDetail` di `funder.model.ts` dengan semua field: total_exposure, outstanding_principal, accrued_yield, expected_repayment, overdue_days, health_status, milestones[], repayment_schedule[], waterfall{}, notifications[].
    - Tambahkan interfaces di `funder.model.ts`: `InvestmentDetail`, `Milestone`, `RepaymentScheduleItem`, `Waterfall`, `InvestmentNotification`
    - Update component untuk fetch dari API
    - Handle loading state dan error state
    - _Requirements: 6.6.1, 6.6.2, 6.6.3, 6.6.4, 6.6.5, 6.6.6_

  - [x] 14D.3 Update `FunderState` (NGXS) — tambahkan actions dan state untuk: `LoadInvestmentDetail`, `CreateFundingTransaction`. Update selectors sesuai kebutuhan.
    - Tambahkan action classes di `funder.actions.ts`
    - Tambahkan state handlers di `funder.state.ts`
    - _Requirements: 6.6.8, 6.3b.6_

- [ ] 15. Modul 7: Finance — Chart of Accounts (COA)
  - [ ] 15.1 Buat entity `COA` (AgencyId, ParentId nullable self-ref, AccountCode, AccountName, AccountType enum: Asset/Liability/Equity/Revenue/Expense, Level 1-5, IsActive, IsPostable). Buat entity `AccountMappingConfig` (AgencyId, TransactionType, DebitAccountId, CreditAccountId). Buat EF Core migration dengan unique constraint pada AccountCode per agency. Terapkan RLS.
    - Buat entities, enums, EF Core configurations
    - Self-referencing relationship untuk parent-child hierarchy
    - Unique constraint: (AgencyId, AccountCode)
    - _Requirements: 7.1.1, 7.1.2, 7.1.4_

  - [ ] 15.2 Implementasi `IChartOfAccountsService` — method `CreateAccountAsync` (validasi level ≤ 5, unique code), `SeedDefaultAccountsAsync` (seeding akun default untuk travel agency baru), `GetAccountTreeAsync` (return hierarki tree), `ValidatePostingAccountAsync` (return false jika akun punya children). Auto-set `IsPostable = false` saat akun mendapat child baru.
    - Buat interface dan implementasi service
    - Buat default COA seed data untuk travel agency
    - Implementasi tree traversal dan validation
    - _Requirements: 7.1.2, 7.1.3, 7.1.5, 7.1.6_

  - [ ]\* 15.3 Tulis property test untuk COA tree traversal (Property 10)
    - **Property 10: COA tree — traversal dari child ke root menghasilkan valid path**
    - Gunakan FsCheck: untuk semua akun, parent traversal mencapai root tanpa cycle, depth ≤ 5
    - **Validates: Requirements 7.1.2, 7.1.7**

  - [ ]\* 15.4 Tulis property test untuk COA posting restriction (Property 11)
    - **Property 11: COA posting restriction — parent account tidak bisa di-posting**
    - Gunakan FsCheck: untuk semua akun dengan children, posting SHALL ditolak; hanya leaf accounts boleh posting
    - **Validates: Requirements 7.1.5**

  - [ ] 15.5 Buat MediatR Commands dan Queries: `CreateCOACommand`, `UpdateCOACommand`, `DeactivateCOACommand`, `GetCOATreeQuery`, `SeedDefaultCOACommand`, `UpsertAccountMappingCommand`. Buat `ChartOfAccountsController` dengan endpoints CRUD.
    - Buat commands, queries, validators, handlers, dan controller
    - _Requirements: 7.1.1, 7.1.3, 7.1.6_

  - [ ]\* 15.6 Tulis unit tests untuk `ChartOfAccountsService` — test: create account, hierarchy validation, seeding, posting validation
    - _Requirements: 7.1.2, 7.1.4, 7.1.5_

- [ ] 16. Modul 7: Finance — General Ledger (GL) dan Auto-Journal
  - [ ] 16.1 Buat entity `JournalEntry` (AgencyId, EntryNumber, TransactionDate, PostingDate, Description, Source enum, SourceEntityId, Status, ReversedFromId, CreatedBy). Buat entity `JournalEntryLine` (JournalEntryId, AccountId FK ke COA, DebitAmount, CreditAmount, Description). Buat entity `AccountBalance` (AccountId, AgencyId, Year, Month, DebitTotal, CreditTotal, Balance). Buat EF Core migration. Terapkan RLS.
    - Buat entities, enums, EF Core configurations
    - Foreign key dari JournalEntryLine ke COA
    - _Requirements: 7.2.1, 7.2.7_

  - [ ] 16.2 Implementasi `IGeneralLedgerService` — method `CreateJournalEntryAsync`: validasi total debit == total kredit (throw `BusinessRuleException` jika tidak balanced), validasi semua akun adalah leaf (postable), update `AccountBalance` secara atomic. Method `ReverseJournalEntryAsync`: buat reversal entry dengan audit trail, validasi entry belum pernah di-reverse.
    - Buat interface dan implementasi service
    - Validasi balance constraint sebelum save
    - Atomic update account balances
    - Support reversal dengan linked reference
    - _Requirements: 7.2.1, 7.2.2, 7.2.5, 7.2.6, 7.2.7_

  - [ ]\* 16.3 Tulis property test untuk journal entry balance (Property 12)
    - **Property 12: Journal entry balance — total debit = total kredit**
    - Gunakan FsCheck: untuk semua journal entries, verifikasi sum(debit) == sum(credit), reject jika tidak balanced
    - **Validates: Requirements 7.2.2, 7.2.8, 7.3.6**

  - [ ]\* 16.4 Tulis property test untuk account balance confluence (Property 13)
    - **Property 13: Account balance confluence — urutan journal entries tidak mempengaruhi saldo akhir**
    - Gunakan FsCheck: untuk set journal entries, apply dalam berbagai urutan permutasi, verifikasi saldo akhir identik
    - **Validates: Requirements 7.2.9**

  - [ ] 16.5 Implementasi `IAutoJournalService` — event handlers untuk auto-generate journal entries: `HandleBookingConfirmedAsync` (DR: AR, CR: Revenue), `HandlePaymentReceivedAsync` (DR: Cash, CR: AR), `HandleSupplierBillApprovedAsync` (DR: Expense, CR: AP), `HandleSupplierPaymentAsync` (DR: AP, CR: Cash). Gunakan `AccountMappingConfig` untuk lookup akun.
    - Buat interface dan implementasi service
    - Register sebagai MediatR notification handlers untuk domain events
    - Lookup debit/credit accounts dari AccountMappingConfig per transaction type
    - _Requirements: 7.3.1, 7.3.2, 7.3.3, 7.3.4, 7.3.5_

  - [ ] 16.6 Buat MediatR Commands dan Queries: `CreateJournalEntryCommand`, `ReverseJournalEntryCommand`, `GetJournalEntriesQuery`, `GetAccountBalanceQuery`. Buat `GeneralLedgerController` dengan endpoints.
    - Buat commands, queries, validators, handlers, dan controller
    - _Requirements: 7.2.1, 7.2.6_

  - [ ]\* 16.7 Tulis unit tests untuk `GeneralLedgerService` dan `AutoJournalService` — test: balanced entry, unbalanced rejection, reversal, auto-journal dari events
    - _Requirements: 7.2.2, 7.2.6, 7.3.1, 7.3.2_

- [ ] 17. Modul 7: Finance — Accounts Receivable (AR)
  - [ ] 17.1 Buat entity `ARRecord` (AgencyId, BookingId, CustomerId, InvoiceNumber, OriginalAmount, PaidAmount, BalanceDue, Status enum: Draft/Sent/Partially_Paid/Paid/Overdue, DueDate). Buat EF Core migration. Terapkan RLS.
    - Buat entity, enum, EF Core configuration
    - _Requirements: 7.4.1, 7.4.4_

  - [ ] 17.2 Implementasi `IAccountsReceivableService` — method `CreateReceivableAsync`: auto-create AR record saat booking dikonfirmasi. Method `ApplyPaymentAsync`: update PaidAmount dan BalanceDue, validasi payment ≤ OriginalAmount (throw `BusinessRuleException` jika melebihi), buat GL journal entry. Method `GenerateAgingReportAsync`: hitung aging buckets (Current, 1-30, 31-60, 61-90, >90 hari).
    - Buat interface dan implementasi service
    - Integrasikan dengan domain event `BookingConfirmedEvent`
    - Support partial payment dengan alokasi
    - Generate aging report exportable ke PDF dan Excel
    - _Requirements: 7.4.1, 7.4.2, 7.4.3, 7.4.5, 7.4.6, 7.4.7_

  - [ ]\* 17.3 Tulis property test untuk AR payment invariant (Property 14)
    - **Property 14: AR payment invariant — total pembayaran ≤ jumlah piutang**
    - Gunakan FsCheck: untuk semua ARRecord dan serangkaian ApplyPayment, verifikasi PaidAmount ≤ OriginalAmount
    - **Validates: Requirements 7.4.8**

  - [ ] 17.4 Buat MediatR Commands dan Queries: `ApplyARPaymentCommand`, `GetARListQuery`, `GetARAgingReportQuery`, `ExportARAgingReportCommand`. Buat `AccountsReceivableController` dengan endpoints.
    - Buat commands, queries, validators, handlers, dan controller
    - Endpoint export ke PDF dan Excel
    - _Requirements: 7.4.3, 7.4.7_

  - [ ]\* 17.5 Tulis unit tests untuk `AccountsReceivableService` — test: create receivable, apply payment, partial payment, overpayment rejection, aging calculation
    - _Requirements: 7.4.2, 7.4.5, 7.4.6, 7.4.8_

- [ ] 18. Modul 7: Finance — Accounts Payable (AP)
  - [ ] 18.1 Buat entity `APRecord` (AgencyId, SupplierBillId, SupplierId, BillNumber, OriginalAmount, PaidAmount, BalanceDue, Status enum: Draft/Pending_Approval/Approved/Partially_Paid/Paid, DueDate). Buat EF Core migration. Terapkan RLS. Enhance entity `SupplierBill` yang sudah ada dengan approval workflow fields.
    - Buat entity, enum, EF Core configuration
    - Modifikasi SupplierBill entity untuk approval workflow
    - _Requirements: 7.5.1, 7.5.2_

  - [ ] 18.2 Implementasi `IAccountsPayableService` — method `CreatePayableAsync`: create AP record dari supplier bill. Method `ApplyPaymentAsync`: update PaidAmount dan BalanceDue, validasi payment ≤ OriginalAmount, buat GL journal entry saat bill diapprove dan saat pembayaran. Method `GenerateAgingReportAsync`: hitung aging buckets.
    - Buat interface dan implementasi service
    - Integrasikan dengan approval workflow
    - GL journal entry saat approve: DR Expense, CR AP
    - GL journal entry saat payment: DR AP, CR Cash
    - Support partial payment
    - _Requirements: 7.5.2, 7.5.3, 7.5.4, 7.5.5, 7.5.6, 7.5.7_

  - [ ]\* 18.3 Tulis property test untuk AP payment invariant (Property 15)
    - **Property 15: AP payment invariant — total pembayaran ≤ jumlah bill**
    - Gunakan FsCheck: untuk semua APRecord dan serangkaian ApplyPayment, verifikasi PaidAmount ≤ OriginalAmount
    - **Validates: Requirements 7.5.8**

  - [ ] 18.4 Buat MediatR Commands dan Queries: `ApproveSupplierBillCommand`, `ApplyAPPaymentCommand`, `GetAPListQuery`, `GetAPAgingReportQuery`, `ExportAPAgingReportCommand`. Buat `AccountsPayableController` dengan endpoints.
    - Buat commands, queries, validators, handlers, dan controller
    - Endpoint export ke PDF dan Excel
    - _Requirements: 7.5.2, 7.5.3, 7.5.7_

  - [ ]\* 18.5 Tulis unit tests untuk `AccountsPayableService` — test: create payable, approval workflow, apply payment, overpayment rejection, aging calculation
    - _Requirements: 7.5.3, 7.5.4, 7.5.6, 7.5.8_

- [ ] 19. Checkpoint — Pastikan semua tests Modul 6 dan 7 pass
  - Ensure all tests pass, ask the user if questions arise.

---

### 🟢 PRIORITAS 8-10: LOW

---

- [ ] 20. Modul 8: B2B Marketplace — Rating, Review, dan Dispute
  - [ ] 20.1 Buat entity `Review` (AgencyId, SupplierServiceId, BookingId, Rating 1-5, ReviewText, CreatedAt). Buat entity `ReviewReply` (ReviewId, SupplierId, ReplyText, CreatedAt). Buat entity `Dispute` (AgencyId, SupplierId, BookingId, Category enum, Status enum, Resolution, CreatedAt, ResolvedAt). Buat entity `DisputeMessage` (DisputeId, SenderId, SenderRole, Message, CreatedAt). Buat entity `DisputeAttachment` (DisputeMessageId, FileName, FileUrl, FileType). Buat EF Core migration. Terapkan RLS.
    - Buat entities, enums, EF Core configurations
    - Unique constraint: satu review per booking per service
    - _Requirements: 8.1.1, 8.1.5, 8.2.1_

  - [ ] 20.2 Implementasi `IReviewService` — method `CreateReviewAsync`: validasi agency telah menggunakan service (booking completed), validasi rating 1-5, cegah duplikasi. Method `ReplyToReviewAsync`: hanya supplier yang bisa reply. Method `GetServiceReviewSummaryAsync`: hitung rata-rata rating dan jumlah review.
    - Buat interface dan implementasi service
    - Validasi booking status = completed sebelum review
    - Hitung average rating: sum(ratings) / count(ratings)
    - _Requirements: 8.1.1, 8.1.2, 8.1.3, 8.1.4, 8.1.5_

  - [ ]\* 20.3 Tulis property test untuk rating range invariant (Property 16)
    - **Property 16: Rating range invariant — nilai rating 1-5**
    - Gunakan FsCheck: untuk semua review, verifikasi Rating dalam range [1, 5]
    - **Validates: Requirements 8.1.6**

  - [ ]\* 20.4 Tulis property test untuk review average calculation (Property 19)
    - **Property 19: Review average calculation**
    - Gunakan FsCheck: untuk set ratings, verifikasi average == sum(ratings) / count(ratings)
    - **Validates: Requirements 8.1.3**

  - [ ] 20.5 Implementasi `IDisputeService` — method `CreateDisputeAsync`: buat dispute ticket dengan kategori, notifikasi supplier dan admin. Method `UpdateDisputeStatusAsync`: workflow transition (Open → Under_Review → Resolved/Escalated → Closed). Method `AddMessageAsync`: komunikasi dalam dispute thread, support lampiran via MinIO.
    - Buat interface dan implementasi service
    - Implementasi state machine untuk dispute workflow
    - Upload attachment ke MinIO
    - Kirim notifikasi ke pihak terkait
    - _Requirements: 8.2.1, 8.2.2, 8.2.3, 8.2.4, 8.2.5, 8.2.6_

  - [ ] 20.6 Buat MediatR Commands dan Queries untuk Review dan Dispute. Buat `ReviewsController` dan `DisputesController` dengan endpoints CRUD lengkap.
    - Buat commands, queries, validators, handlers, dan controllers
    - _Requirements: 8.1.1, 8.2.1_

  - [ ]\* 20.7 Tulis unit tests untuk `ReviewService` dan `DisputeService` — test: create review, duplicate prevention, reply, dispute workflow transitions
    - _Requirements: 8.1.2, 8.1.5, 8.2.2_

- [ ] 21. Modul 8: B2B Marketplace — Analytics Dashboard
  - [ ] 21.1 Implementasi queries untuk marketplace analytics: total transaksi, total revenue, total komisi platform, top suppliers (by revenue dan rating), top agencies (by volume). Support filter berdasarkan periode (daily, weekly, monthly, yearly). Buat trend data untuk grafik.
    - Buat query handlers dengan aggregation queries ke PostgreSQL
    - Optimasi dengan materialized views atau pre-computed summaries jika diperlukan
    - _Requirements: 8.3.1, 8.3.2, 8.3.3, 8.3.4, 8.3.5_

  - [ ] 21.2 Buat MediatR Queries: `GetMarketplaceAnalyticsQuery`, `GetTopSuppliersQuery`, `GetTopAgenciesQuery`, `GetTransactionTrendQuery`. Buat `MarketplaceAnalyticsController` dengan endpoints. Endpoint hanya accessible oleh platform admin.
    - Buat queries, handlers, dan controller
    - _Requirements: 8.3.1, 8.3.4_

  - [ ]\* 21.3 Tulis unit tests untuk marketplace analytics queries — test: aggregation accuracy, filter by period, empty data handling
    - _Requirements: 8.3.1, 8.3.4_

- [ ] 22. Modul 9: Reporting & Analytics — Laporan Keuangan
  - [ ] 22.1 Implementasi `IFinancialReportService` — method `GenerateTrialBalanceAsync`: generate Trial Balance dari AccountBalance data, kolom debit dan kredit. Method `GenerateBalanceSheetAsync`: generate Balance Sheet dengan section Assets, Liabilities, Equity. Method `GenerateIncomeStatementAsync`: generate Income Statement dengan section Revenue, Expenses, Net Income. Support filter range tanggal.
    - Buat interface, report DTOs, dan implementasi service
    - Query AccountBalance dan JournalEntryLine untuk aggregation
    - Pastikan generation time < 10 detik untuk data 1 tahun
    - _Requirements: 9.1.1, 9.1.2, 9.1.3, 9.1.4_

  - [ ] 22.2 Implementasi export laporan keuangan ke PDF (via QuestPDF) dan Excel. Buat template PDF profesional untuk setiap jenis laporan.
    - Implementasi `ExportToPdfAsync` dan `ExportToExcelAsync` di `FinancialReportService`
    - Buat QuestPDF templates untuk Trial Balance, Balance Sheet, Income Statement
    - _Requirements: 9.1.5_

  - [ ]\* 22.3 Tulis property test untuk Balance Sheet accounting equation (Property 17)
    - **Property 17: Balance Sheet accounting equation — Assets = Liabilities + Equity**
    - Gunakan FsCheck: untuk semua Balance Sheet yang di-generate, verifikasi total Assets == total Liabilities + total Equity
    - **Validates: Requirements 9.1.6**

  - [ ]\* 22.4 Tulis property test untuk Trial Balance (Property 18)
    - **Property 18: Trial Balance — total debit = total kredit**
    - Gunakan FsCheck: untuk semua Trial Balance, verifikasi total kolom debit == total kolom kredit
    - **Validates: Requirements 9.1.7**

  - [ ] 22.5 Buat MediatR Queries: `GetTrialBalanceQuery`, `GetBalanceSheetQuery`, `GetIncomeStatementQuery`, `ExportFinancialReportCommand`. Buat `FinancialReportsController` dengan endpoints.
    - Buat queries, commands, handlers, dan controller
    - _Requirements: 9.1.1, 9.1.5_

  - [ ]\* 22.6 Tulis unit tests untuk `FinancialReportService` — test: trial balance accuracy, balance sheet equation, income statement calculation, empty period
    - _Requirements: 9.1.1, 9.1.2, 9.1.3_

- [ ] 23. Modul 9: Reporting & Analytics — Laporan Operasional
  - [ ] 23.1 Implementasi `IOperationalReportService` — method `GenerateSalesReportAsync` (revenue per periode/journey/agent), `GenerateProfitabilityReportAsync` (margin analysis per booking), `GenerateCustomerReportAsync` (top customers, spending, retention), `GenerateSupplierReportAsync` (top suppliers, payment, rating). Support filter range tanggal dan dimensi lainnya. Support export ke PDF dan Excel.
    - Buat interface, report DTOs, dan implementasi service
    - Query data dari booking, payment, dan review tables
    - Buat QuestPDF templates untuk setiap laporan
    - _Requirements: 9.2.1, 9.2.2, 9.2.3, 9.2.4, 9.2.5, 9.2.6_

  - [ ] 23.2 Buat MediatR Queries: `GetSalesReportQuery`, `GetProfitabilityReportQuery`, `GetCustomerReportQuery`, `GetSupplierReportQuery`, `ExportOperationalReportCommand`. Buat `OperationalReportsController` dengan endpoints.
    - Buat queries, commands, handlers, dan controller
    - _Requirements: 9.2.1, 9.2.5, 9.2.6_

  - [ ]\* 23.3 Tulis unit tests untuk `OperationalReportService` — test: sales aggregation, profitability margin calculation, empty data handling
    - _Requirements: 9.2.1, 9.2.2_

- [ ] 24. Checkpoint — Pastikan semua tests Modul 8 dan 9 pass
  - Ensure all tests pass, ask the user if questions arise.

- [x] 25. Modul 10: Master Service Type Management
  - [x] 25.1 Buat entity `ServiceTypeMaster` di Domain layer dengan field: `Id` (Guid), `AgencyId` (Guid nullable untuk platform-level master), `ServiceType` (string: hotel/flight/visa), `Name` (string), `Description` (string nullable), `SchemaDefinition` (JSON string - field definitions), `DefaultValues` (JSON string - default values untuk auto-fill), `IsActive` (bool), `CreatedBy` (Guid), `CreatedAt` (DateTime), `UpdatedAt` (DateTime). Tambahkan field `ServiceTypeMasterId` (Guid nullable) pada entity `SupplierService` sebagai foreign key reference. Buat EF Core migration dengan unique constraint pada (AgencyId, ServiceType, Name). Terapkan RLS berdasarkan AgencyId (null AgencyId = platform-level, accessible by all).
    - Buat entity `ServiceTypeMaster` di `TourTravel.Domain/Entities/`
    - Tambahkan field `ServiceTypeMasterId` pada entity `SupplierService`
    - Buat EF Core Fluent API configuration untuk relationship dan constraints
    - Tambahkan DbSet `ServiceTypeMasters` di ApplicationDbContext
    - Buat migration: `dotnet ef migrations add AddServiceTypeMasterEntity`
    - Terapkan RLS filter: platform-level master (AgencyId = null) visible untuk semua, agency-level master hanya visible untuk agency pemilik
    - _Requirements: 10.1.1, 10.1.2, 10.1.3, 10.1.4_

  - [x] 25.2 Implementasi `IServiceTypeMasterService` di Application layer — method `CreateMasterAsync`: validasi ServiceType dalam list valid (hotel, flight, visa), validasi SchemaDefinition adalah valid JSON, validasi unique name per agency per service type. Method `UpdateMasterAsync`: update master data dengan validasi sama. Method `DeactivateMasterAsync`: soft delete dengan set IsActive = false. Method `GetMastersByServiceTypeAsync`: return list master berdasarkan service type, include platform-level dan agency-level master. Method `GetMasterByIdAsync`: return detail master dengan schema dan default values.
    - Buat interface `IServiceTypeMasterService` di Application/Interfaces
    - Buat implementasi `ServiceTypeMasterService` di Application/Services
    - Validasi ServiceType: hanya terima "hotel", "flight", "visa"
    - Validasi SchemaDefinition: parse JSON untuk memastikan valid structure
    - Validasi unique constraint: check existing master dengan same AgencyId + ServiceType + Name
    - Query logic: return platform-level masters (AgencyId = null) + agency-level masters (AgencyId = current user's agency)
    - Register service di DI container
    - _Requirements: 10.1.5, 10.1.6, 10.1.7, 10.1.8, 10.1.9_

  - [ ]\* 25.3 Tulis property test untuk master data uniqueness (Property 20)
    - **Property 20: Master data uniqueness — tidak ada duplikasi (AgencyId, ServiceType, Name)**
    - Gunakan FsCheck: untuk semua ServiceTypeMaster dalam satu agency, verifikasi tidak ada duplikasi kombinasi (AgencyId, ServiceType, Name)
    - **Validates: Requirements 10.1.4, 10.1.7**

  - [x] 25.4 Buat MediatR Commands dan Queries untuk Master CRUD: `CreateServiceTypeMasterCommand` (field: ServiceType, Name, Description, SchemaDefinition, DefaultValues), `UpdateServiceTypeMasterCommand` (field: Id, Name, Description, SchemaDefinition, DefaultValues, IsActive), `DeactivateServiceTypeMasterCommand` (field: Id), `GetServiceTypeMastersQuery` (filter: ServiceType, IsActive), `GetServiceTypeMasterByIdQuery` (param: Id). Buat FluentValidation validators untuk semua commands. Buat handlers yang delegate ke `IServiceTypeMasterService`.
    - Buat command classes di Application/Commands/ServiceTypeMaster/
    - Buat query classes di Application/Queries/ServiceTypeMaster/
    - Buat validator classes dengan FluentValidation: required fields, ServiceType enum validation, JSON format validation
    - Buat handler classes yang inject `IServiceTypeMasterService` dan `ICurrentUserService`
    - Validasi authorization: hanya Platform Admin yang bisa create/update/delete master
    - _Requirements: 10.1.5, 10.1.6, 10.1.8_

  - [x] 25.5 Buat `ServiceTypeMasterController` di API layer dengan endpoints: `POST /api/admin/service-type-master` (create master, role: PlatformAdmin), `PUT /api/admin/service-type-master/{id}` (update master, role: PlatformAdmin), `DELETE /api/admin/service-type-master/{id}` (deactivate master, role: PlatformAdmin), `GET /api/admin/service-type-master` (list masters dengan filter ServiceType dan IsActive, role: PlatformAdmin), `GET /api/admin/service-type-master/{id}` (get master detail, role: PlatformAdmin). Tambahkan `[Authorize(Roles = "PlatformAdmin")]` attribute pada controller.
    - Buat controller `ServiceTypeMasterController` di API/Controllers/Admin/
    - Implementasi semua endpoints dengan proper HTTP verbs dan status codes
    - Return DTOs: `ServiceTypeMasterDto`, `ServiceTypeMasterListDto`
    - Handle errors: 400 Bad Request (validation), 404 Not Found, 403 Forbidden, 409 Conflict (duplicate)
    - Add Swagger documentation dengan XML comments
    - _Requirements: 10.1.5, 10.1.6, 10.1.8, 10.1.10_

  - [ ]\* 25.6 Tulis unit tests untuk `ServiceTypeMasterService` — test: create master success, create duplicate rejection, update master, deactivate master, get masters by service type (include platform + agency level), JSON validation
    - Test create: valid data → success, duplicate name → throw exception, invalid ServiceType → throw exception, invalid JSON → throw exception
    - Test update: valid data → success, change to duplicate name → throw exception
    - Test deactivate: existing master → IsActive = false
    - Test query: return platform-level + agency-level masters, filter by ServiceType, filter by IsActive
    - _Requirements: 10.1.5, 10.1.6, 10.1.7, 10.1.9_

  - [x] 25.6A Modul 10: Master Service Type — Frontend Admin UI (Angular)
    - **LOCATION**: New admin module at `/admin/service-type-master` accessible only by Platform Admin role
    - **APPROACH**: CRUD interface dengan list page, create/edit form modal, schema builder UI, default values editor
    - [x] 25.6A.1 Buat model dan interface TypeScript untuk Service Type Master di `src/app/features/admin/models/service-type-master.model.ts` — buat interface `ServiceTypeMaster`, `ServiceTypeMasterListItem`, `SchemaField`, `DefaultValue`. Buat enum `ServiceType` (Hotel, Flight, Visa).
      - Interface `ServiceTypeMaster`: `id`, `agencyId`, `serviceType`, `name`, `description`, `schemaDefinition`, `defaultValues`, `isActive`, `createdBy`, `createdAt`, `updatedAt`
      - Interface `ServiceTypeMasterListItem`: subset untuk list view (id, serviceType, name, description, isActive, createdAt)
      - Interface `SchemaField`: `fieldName`, `fieldType` (string/number/boolean/date/enum), `label`, `required`, `options` (untuk enum type)
      - Interface `DefaultValue`: `fieldName`, `value`
      - Enum `ServiceType`: `Hotel = 'hotel'`, `Flight = 'flight'`, `Visa = 'visa'`
      - _Requirements: 10.1.1, 10.1.2_

    - [x] 25.6A.2 Buat service `ServiceTypeMasterApiService` di `src/app/features/admin/services/service-type-master-api.service.ts` — implementasi method `getMasters(serviceType?: string, isActive?: boolean): Observable<ServiceTypeMasterListItem[]>`, `getMasterById(id: string): Observable<ServiceTypeMaster>`, `createMaster(data: CreateServiceTypeMasterRequest): Observable<ServiceTypeMaster>`, `updateMaster(id: string, data: UpdateServiceTypeMasterRequest): Observable<ServiceTypeMaster>`, `deactivateMaster(id: string): Observable<void>`.
      - Base URL: `/api/admin/service-type-master`
      - Method `getMasters`: GET dengan query params `serviceType` dan `isActive`
      - Method `getMasterById`: GET `/{id}`
      - Method `createMaster`: POST dengan body `{ serviceType, name, description, schemaDefinition, defaultValues }`
      - Method `updateMaster`: PUT `/{id}` dengan body `{ name, description, schemaDefinition, defaultValues, isActive }`
      - Method `deactivateMaster`: DELETE `/{id}`
      - Handle HTTP errors dan return user-friendly error messages
      - _Requirements: 10.1.5, 10.1.6, 10.1.8_

    - [x] 25.6A.3 Buat komponen `ServiceTypeMasterListComponent` di `src/app/features/admin/components/service-type-master-list/` — UI untuk menampilkan list master data dengan filter ServiceType dan IsActive, button Create New Master, button Edit/Deactivate per row.
      - Template: PrimeNG Table dengan columns: Service Type, Name, Description, Status (Active/Inactive), Created At, Actions (Edit, Deactivate)
      - Filter: Dropdown ServiceType (All, Hotel, Flight, Visa), Toggle IsActive (All, Active, Inactive)
      - Button "Create New Master" di header → open create modal
      - Button "Edit" per row → open edit modal dengan pre-filled data
      - Button "Deactivate" per row → confirmation dialog → call deactivate API
      - Show loading state saat fetch data
      - Show empty state jika tidak ada data
      - Pagination: 10 items per page
      - _Requirements: 10.1.8, 10.1.10_

    - [x] 25.6A.4 Buat komponen `ServiceTypeMasterFormComponent` di `src/app/features/admin/components/service-type-master-form/` — UI form untuk create/edit master data dengan fields: Service Type (dropdown, disabled saat edit), Name (text input), Description (textarea), Schema Definition (schema builder UI), Default Values (key-value editor), Is Active (checkbox, hanya tampil saat edit).
      - Form fields:
        - Service Type: PrimeNG Dropdown dengan options Hotel, Flight, Visa (required, disabled saat edit mode)
        - Name: PrimeNG InputText (required, max 100 chars)
        - Description: PrimeNG Textarea (optional, max 500 chars)
        - Schema Definition: Custom schema builder component (see 25.6A.5)
        - Default Values: Custom key-value editor component (see 25.6A.6)
        - Is Active: PrimeNG Checkbox (hanya tampil saat edit mode)
      - Validation: required fields, max length, JSON format validation
      - Button: Save (submit form), Cancel (close modal)
      - Show validation errors inline
      - Show loading state saat submit
      - _Requirements: 10.1.5, 10.1.6, 10.1.10_

    - [x] 25.6A.5 Buat komponen `SchemaBuilderComponent` di `src/app/features/admin/components/schema-builder/` — UI untuk build schema definition dengan add/remove/edit fields. Setiap field memiliki: Field Name, Field Type (dropdown: string/number/boolean/date/enum), Label, Required (checkbox), Options (jika type = enum, comma-separated values).
      - Template: List of schema fields dengan button "Add Field"
      - Per field row: Field Name (input), Field Type (dropdown), Label (input), Required (checkbox), Options (input, visible jika type = enum), Remove button
      - Button "Add Field" → tambah row baru ke list
      - Button "Remove" per row → hapus field dari list
      - Output: array of `SchemaField` objects
      - Validation: Field Name harus unique, Field Name harus alphanumeric + underscore, Label required
      - _Requirements: 10.1.2, 10.1.5_

    - [x] 25.6A.6 Buat komponen `DefaultValuesEditorComponent` di `src/app/features/admin/components/default-values-editor/` — UI untuk set default values berdasarkan schema definition. Tampilkan list fields dari schema, untuk setiap field tampilkan input sesuai field type (text input untuk string, number input untuk number, checkbox untuk boolean, datepicker untuk date, dropdown untuk enum).
      - Input: `schemaDefinition` (array of SchemaField)
      - Template: List of fields dari schema dengan input sesuai type
      - Per field row: Field Label, Input (sesuai field type), Clear button
      - Output: object `{ [fieldName]: value }`
      - Validation: value harus sesuai dengan field type
      - _Requirements: 10.1.2, 10.1.5_

    - [ ] 25.6A.7 Buat NGXS state management untuk Service Type Master — state, actions, dan selectors di `src/app/features/admin/store/service-type-master/`.
      - State: `masters` (array), `selectedMaster` (object), `loading` (boolean), `error` (string)
      - Actions: `LoadMasters`, `LoadMastersSuccess`, `LoadMastersFailure`, `LoadMasterById`, `LoadMasterByIdSuccess`, `CreateMaster`, `CreateMasterSuccess`, `UpdateMaster`, `UpdateMasterSuccess`, `DeactivateMaster`, `DeactivateMasterSuccess`, `ResetState`
      - Selectors: `selectMasters`, `selectSelectedMaster`, `selectLoading`, `selectError`, `selectMastersByServiceType`
      - _Requirements: 10.1.8_
      - **NOTE**: Optional - current implementation uses API service directly

    - [x] 25.6A.8 Implementasi routing dan navigation — tambahkan route `/admin/service-type-master` di admin routing module, tambahkan menu item "Master Service Type" di admin sidebar navigation dengan icon `pi pi-database`, guard dengan `PlatformAdminGuard`.
      - Route config: `{ path: 'service-type-master', component: ServiceTypeMasterListComponent, canActivate: [PlatformAdminGuard] }`
      - Menu item di admin sidebar: label "Master Service Type", icon `pi pi-database`, routerLink `/admin/service-type-master`
      - Guard: check user role = PlatformAdmin, redirect ke 403 page jika bukan admin
      - _Requirements: 10.1.10_

    - [ ]\* 25.6A.9 Tulis unit tests untuk `ServiceTypeMasterApiService` dan komponen — test: API calls, form validation, schema builder add/remove field, default values editor.
      - Test service: mock HTTP calls, test error handling
      - Test list component: test filter, test pagination, test deactivate confirmation
      - Test form component: test validation, test submit
      - Test schema builder: test add field, test remove field, test validation
      - Test default values editor: test value input per type
      - _Requirements: 10.1.5, 10.1.6, 10.1.8_

  - [x] 25.7 Modul 10: Master Service Type — Supplier Service Form Integration (Frontend)
    - **LOCATION**: Integrate into existing `service-form-v2.component` at `/supplier/services/create` and `/supplier/services/edit/:id`
    - **APPROACH**: Add "Select from Master" button/section before service details form, show master selector modal, auto-fill form fields from selected master's default values, allow supplier to override any field
    - [x] 25.7.1 Update `service-form-v2.component.ts` — tambahkan property `availableMasters: ServiceTypeMaster[] = []`, `selectedMaster: ServiceTypeMaster | null = null`, `showMasterSelectorModal = false`. Tambahkan method `onSelectMaster(master: ServiceTypeMaster)` yang auto-fill form fields dari `master.defaultValues`. Tambahkan method `onClearMaster()` yang reset form dan clear selected master.
      - Di `ngOnInit`: fetch available masters berdasarkan selected service type via `ServiceTypeMasterApiService.getMasters(serviceType, true)`
      - Property `availableMasters`: list master yang available untuk service type yang dipilih
      - Property `selectedMaster`: master yang dipilih oleh supplier (null jika belum pilih atau manual entry)
      - Method `onSelectMaster`: parse `master.defaultValues` JSON, patch form dengan values, set `selectedMaster`, show success toast "Master data applied. You can override any field."
      - Method `onClearMaster`: reset form ke empty state, set `selectedMaster = null`
      - Update `onSubmit`: include `serviceTypeMasterId` dalam payload jika `selectedMaster` tidak null
      - _Requirements: 10.2.1, 10.2.2, 10.2.3, 10.2.4_

    - [x] 25.7.2 Update `service-form-v2.component.html` — tambahkan section "Master Data" setelah Service Type field dan sebelum service details form. Section ini tampil hanya jika `availableMasters.length > 0`. Tampilkan button "Select from Master" yang open modal selector. Jika `selectedMaster` tidak null, tampilkan info card dengan master name, description, dan button "Clear Master" untuk reset.
      - Section "Master Data": tampil setelah Service Type field dipilih dan `availableMasters.length > 0`
      - Button "Select from Master": icon `pi pi-database`, label "Select from Master", click → set `showMasterSelectorModal = true`
      - Info card (tampil jika `selectedMaster` tidak null): show master name, description, badge "Using Master Data", button "Clear Master" (icon `pi pi-times`)
      - Hint text: "You can select a master template to auto-fill form fields, or continue with manual entry."
      - _Requirements: 10.2.1, 10.2.5_

    - [x] 25.7.3 Buat komponen `MasterSelectorModalComponent` di `src/app/features/supplier/components/master-selector-modal/` — UI modal untuk memilih master data. Tampilkan list available masters dalam card grid layout dengan master name, description, service type badge. Button "Select" per card untuk pilih master. Button "Manual Entry" di footer untuk skip master selection.
      - Input: `availableMasters` (array of ServiceTypeMaster), `visible` (boolean untuk show/hide modal)
      - Output: `masterSelected` (EventEmitter<ServiceTypeMaster>), `manualEntry` (EventEmitter<void>)
      - Template: PrimeNG Dialog dengan grid layout (2-3 columns)
      - Per master card: Master Name (heading), Description (text), Service Type badge, Button "Select"
      - Footer: Button "Manual Entry" (secondary style) → emit `manualEntry` event
      - Button "Select" per card → emit `masterSelected` event dengan selected master
      - Show empty state jika `availableMasters.length === 0`: "No master data available. Please continue with manual entry."
      - _Requirements: 10.2.1, 10.2.5_

    - [x] 25.7.4 Update `DynamicServiceFormComponent` — tambahkan visual indicator jika field value berasal dari master data (badge "From Master" atau icon). Supplier tetap bisa override value dengan edit field. Jika field di-override, tampilkan badge "Overridden" atau icon berbeda.
      - Input tambahan: `masterDefaultValues` (object dengan default values dari master)
      - Logic: compare current field value dengan `masterDefaultValues[fieldName]`
      - Visual indicator: jika value === master default → show badge "From Master" (blue), jika value !== master default dan master default exists → show badge "Overridden" (orange)
      - Supplier tetap bisa edit semua fields tanpa restriction
      - _Requirements: 10.2.3, 10.2.4_

    - [x] 25.7.5 Update `SupplierService` entity mapping — saat create/update service, jika `serviceTypeMasterId` ada dalam payload, simpan reference ke `ServiceTypeMaster`. Saat load service untuk edit, include `ServiceTypeMaster` data untuk show info "Created from Master: {masterName}".
      - Backend: update `CreateSupplierServiceCommand` dan `UpdateSupplierServiceCommand` untuk accept `serviceTypeMasterId` field
      - Backend: update `SupplierService` entity dengan navigation property `ServiceTypeMaster`
      - Backend: update query untuk include `ServiceTypeMaster` saat load service detail
      - Frontend: saat load service untuk edit, jika `serviceTypeMasterId` ada, fetch master data dan set `selectedMaster`
      - Frontend: tampilkan info badge "Created from Master: {masterName}" di form header jika service dibuat dari master
      - _Requirements: 10.2.2, 10.2.6_

    - [x] 25.7.6 Implementasi error handling dan user feedback — toast notifications, loading states, error messages.
      - Loading state: "Loading master data..." saat fetch masters
      - Success toast: "Master data applied successfully! You can override any field."
      - Info toast: "Master data cleared. Continue with manual entry."
      - Error toast: "Failed to load master data. Please try manual entry."
      - Validation: jika supplier pilih master tapi kemudian clear semua required fields → show validation error
      - _Requirements: 10.2.5_

    - [ ]\* 25.7.7 Tulis unit tests untuk master selector integration — test: fetch masters, select master, auto-fill form, override field, clear master, submit with master reference.
      - Test fetch masters: mock API call, verify `availableMasters` populated
      - Test select master: verify form auto-filled dengan default values
      - Test override field: verify badge change dari "From Master" ke "Overridden"
      - Test clear master: verify form reset dan `selectedMaster = null`
      - Test submit: verify payload include `serviceTypeMasterId` jika master selected
      - _Requirements: 10.2.1, 10.2.2, 10.2.3, 10.2.4_

  - [x] 25.8 Checkpoint — Pastikan semua tests Modul 10 pass
    - Ensure all tests pass, ask the user if questions arise.
    - Verifikasi Platform Admin bisa CRUD master data
    - Verifikasi Supplier bisa select master dan auto-fill form
    - Verifikasi Supplier bisa override fields dari master
    - Verifikasi RLS: platform-level master visible untuk semua, agency-level master hanya visible untuk agency pemilik
    - Verifikasi unique constraint: tidak ada duplikasi (AgencyId, ServiceType, Name)
    - _Requirements: 10.1.10, 10.2.6_

---

### CROSS-MODULE: Audit Trail, RLS, dan Integrasi

---

- [ ] 26. Cross-Module: Audit Trail dan Multi-Tenant RLS
  - [ ] 26.1 Buat entity `AuditLog` (AgencyId, UserId, ActionType enum: Create/Update/Delete, EntityType, EntityId, OldValues JSON, NewValues JSON, Timestamp). Buat EF Core migration. Implementasi `IAuditTrailService` dengan method `LogAsync` dan `QueryAsync` (support filter tanggal, user, entity type). Konfigurasi retensi data minimal 7 tahun.
    - Buat entity, EF Core configuration
    - Implementasi service dengan pagination
    - Integrasikan sebagai EF Core interceptor atau MediatR pipeline behavior untuk auto-logging pada entity keuangan (COA, JournalEntry, ARRecord, APRecord, Invoice)
    - _Requirements: 10.2.1, 10.2.2, 10.2.3, 10.2.4_

  - [ ] 26.2 Verifikasi dan terapkan Row-Level Security (RLS) pada semua entity baru Phase 2. Pastikan semua CQRS commands dan queries memfilter berdasarkan `AgencyId` dari JWT token context. Buat integration test untuk validasi isolasi data antar agency.
    - Review semua entity baru dan pastikan RLS policy terpasang
    - Validasi semua query handlers menggunakan agency filter
    - Buat test untuk cross-agency data access prevention
    - _Requirements: 10.1.1, 10.1.2, 10.1.3, 10.1.4_

  - [ ]\* 26.3 Tulis integration tests untuk RLS enforcement dan audit trail — test: cross-agency access blocked, audit log created on financial entity changes
    - _Requirements: 10.1.3, 10.2.1_

- [ ] 27. Cross-Module: Wiring dan Integrasi Antar Modul
  - [ ] 27.1 Integrasikan semua domain events antar modul: `BookingConfirmedEvent` → auto-create AR + auto-journal, `PaymentReceivedEvent` → update AR + auto-journal, `BillApprovedEvent` → auto-create AP + auto-journal, `SupplierPaymentEvent` → update AP + auto-journal. Pastikan event handlers terdaftar di MediatR pipeline.
    - Wire semua event handlers di DI registration
    - Verifikasi event flow end-to-end
    - _Requirements: 7.3.1, 7.3.2, 7.3.3, 7.3.4_

  - [ ] 27.2 Integrasikan Invoice module dengan Finance module: saat invoice dibuat → link ke AR record, saat invoice dibayar → trigger payment event. Integrasikan TravelerType pricing dengan Invoice line items.
    - Wire invoice creation ke AR creation
    - Wire payment recording ke AR update dan GL journal
    - Pastikan pricing breakdown per TravelerType muncul di invoice
    - _Requirements: 3.4.4, 3.4.5, 7.4.1_

  - [ ]\* 27.3 Tulis integration tests untuk cross-module event flow — test: booking confirmed → AR created + journal entry created, payment received → AR updated + journal entry created
    - _Requirements: 7.3.1, 7.3.2, 7.4.1_

- [ ] 28. Final Checkpoint — Pastikan semua tests pass dan semua modul terintegrasi
  - Ensure all tests pass, ask the user if questions arise.
  - Verifikasi semua 10 modul berfungsi dan terintegrasi
  - Verifikasi performa: API response < 500ms (p95), PDF generation < 3 detik, report generation < 10 detik
  - _Requirements: 10.3.1, 10.3.2, 10.3.3, 10.3.4, 10.3.5_

## Notes

- Tasks bertanda `*` bersifat opsional dan bisa di-skip untuk MVP lebih cepat
- Setiap task mereferensikan requirements spesifik untuk traceability
- Checkpoints memastikan validasi inkremental di setiap fase
- Property tests memvalidasi correctness properties universal dari design document
- Unit tests memvalidasi contoh spesifik dan edge cases
- Gunakan FsCheck sebagai library property-based testing untuk .NET 8
- Semua entity baru HARUS menerapkan RLS berdasarkan AgencyId
- Semua operasi write HARUS melalui MediatR Command pipeline (validation + transaction)
