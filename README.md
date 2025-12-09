# 🧪 QA Testing Guide - Sports Booking Platform

> **Panduan lengkap untuk melakukan Quality Assurance testing**  
> **Author:** Mainow Team  
> **Version:** 2.0  
> **Last Updated:** December 2025

---

## 👋 Selamat Datang, QA Tester!

Dokumen ini adalah panduan utama untuk melakukan testing pada Sports Booking Platform. Struktur dirancang agar mudah diikuti, terutama untuk **pemula di bidang QA**.

---

## 📚 Cara Membaca Dokumentasi Ini

### Urutan Testing yang Direkomendasikan

```
┌─────────────────────────────────────────────────────────────────┐
│  1️⃣  BACA DULU                                                  │
│      ├── README.md (file ini)                                   │
│      ├── _templates/00-getting-started.md                       │
│      └── _templates/01-testing-environment.md                   │
├─────────────────────────────────────────────────────────────────┤
│  2️⃣  TEST USER SIDE (Lebih simpel, mulai dari sini)            │
│      ├── 01-user/01-beranda.md                                  │
│      ├── 01-user/02-cari-venue.md                               │
│      ├── 01-user/03-booking-flow.md                             │
│      └── 01-user/04-profile.md                                  │
├─────────────────────────────────────────────────────────────────┤
│  3️⃣  TEST OWNER SIDE (Lebih kompleks)                          │
│      ├── 02-owner/01-dashboard.md                               │
│      ├── 02-owner/02-venue-management.md                        │
│      ├── 02-owner/03-booking-management.md                      │
│      ├── 02-owner/04-keuangan.md                                │
│      ├── 02-owner/05-pelanggan.md                               │
│      └── 02-owner/06-analitik.md                                │
├─────────────────────────────────────────────────────────────────┤
│  4️⃣  TEST FITUR KHUSUS (Jika ada perubahan/release baru)       │
│      └── 03-features/                                           │
└─────────────────────────────────────────────────────────────────┘
```

---

## 📁 Struktur Folder

```
testing-v2/
│
├── 📄 README.md                    ← Kamu di sini!
│
├── 📁 _templates/                  ← Template & panduan dasar
│   ├── 00-getting-started.md       # Panduan untuk pemula
│   ├── 01-testing-environment.md   # Browser & device yang ditest
│   ├── 02-bug-report-template.md   # Cara report bug
│   └── 03-signoff-template.md      # Template sign-off
│
├── 📁 _common-suites/              ← Test cases yang dipakai berulang
│   ├── auth-tests.md               # Login, logout, permission
│   ├── mobile-ux-tests.md          # Touch, haptic, responsive
│   ├── desktop-ux-tests.md         # Mouse, keyboard, hover
│   ├── performance-tests.md        # Loading time, animations
│   ├── dark-mode-tests.md          # Dark mode support
│   └── accessibility-tests.md      # Screen reader, contrast
│
├── 📁 01-user/                     ← Testing untuk User/Customer
│   ├── 01-beranda.md               # Home page
│   ├── 02-cari-venue.md            # Search & explore
│   ├── 03-booking-flow.md          # Booking process
│   └── 04-profile.md               # User profile
│
├── 📁 02-owner/                    ← Testing untuk Owner/Pemilik Venue
│   ├── 01-dashboard.md             # Dashboard owner
│   ├── 02-venue-management.md      # Kelola venue & court
│   ├── 03-booking-management.md    # Kelola booking
│   ├── 04-keuangan.md              # Revenue & transactions
│   ├── 05-pelanggan.md             # Customer management
│   └── 06-analitik.md              # Analytics
│
└── 📁 03-features/                 ← Fitur khusus/cross-cutting
    ├── minimum-down-payment.md     # Fitur DP minimum
    ├── booking-payment-fixes.md    # Auto-expire & race condition
    └── eticket-visibility.md       # E-ticket feature
```

---

## 🎯 Testing Priority (P0-P3)

Setiap test case memiliki priority level:

| Priority | Nama | Deskripsi | Wajib Test? |
|----------|------|-----------|-------------|
| **P0** | 🔴 Critical | App crash, tidak bisa dipakai sama sekali | ✅ WAJIB |
| **P1** | 🟠 High | Fitur utama tidak berfungsi | ✅ WAJIB |
| **P2** | 🟡 Medium | Fitur berfungsi tapi ada masalah UX | ⚠️ Sebaiknya |
| **P3** | 🟢 Low | Edge case, rare scenario | ⏭️ Jika sempat |

### Cara Testing Berdasarkan Priority

```
Waktu Terbatas (30 menit)?
└── Test P0 + P1 saja

Waktu Cukup (1-2 jam)?
└── Test P0 + P1 + P2

Waktu Lengkap (3+ jam)?
└── Test semua P0 + P1 + P2 + P3
```

---

## ✅ Status Legend

Gunakan simbol ini saat mengisi checklist:

| Simbol | Arti | Kapan Digunakan |
|--------|------|-----------------|
| ☐ | Belum ditest | Status awal |
| ✅ | Pass | Test berhasil, sesuai ekspektasi |
| ❌ | Fail | Test gagal, ada bug |
| ⚠️ | Warning | Berfungsi tapi ada minor issue |
| ⏸️ | Blocked | Tidak bisa ditest (ada dependency) |
| ⏭️ | Skipped | Sengaja di-skip (N/A atau waktu terbatas) |
| 🔄 | In Progress | Sedang ditest |

---

## 🚀 Quick Start untuk Pemula

### Step 1: Setup Environment
1. Buka browser Chrome (recommended)
2. Buka DevTools (F12 atau Cmd+Option+I)
3. Aktifkan device emulation untuk test mobile

### Step 2: Siapkan Test Account
```
User Account:
- Email: user@test.com
- Password: [ask developer]

Owner Account:
- Email: owner@test.com  
- Password: [ask developer]
```

### Step 3: Mulai Testing
1. Buka file `01-user/01-beranda.md`
2. Ikuti test cases dari atas ke bawah
3. Isi status (✅/❌) setelah test
4. Jika menemukan bug, catat di bagian "Issues Found"

### Step 4: Report Hasil
1. Screenshot semua bugs yang ditemukan
2. Isi test summary di bagian bawah checklist
3. Submit report ke team lead

---

## 📞 Butuh Bantuan?

- **Technical Issue:** Hubungi Developer Team
- **Test Data:** Hubungi QA Lead
- **Akses Account:** Hubungi Admin

---

## 📋 Checklist Overview

### User Side Testing

| No | Page | Priority | Est. Time | File |
|----|------|----------|-----------|------|
| 1 | Beranda (Home) | P1 | 30 min | `01-user/01-beranda.md` |
| 2 | Cari Venue | P0 | 45 min | `01-user/02-cari-venue.md` |
| 3 | Booking Flow | P0 | 60 min | `01-user/03-booking-flow.md` |
| 4 | Profile | P2 | 20 min | `01-user/04-profile.md` |

### Owner Side Testing

| No | Page | Priority | Est. Time | File |
|----|------|----------|-----------|------|
| 1 | Dashboard | P1 | 45 min | `02-owner/01-dashboard.md` |
| 2 | Venue Management | P0 | 60 min | `02-owner/02-venue-management.md` |
| 3 | Booking Management | P0 | 60 min | `02-owner/03-booking-management.md` |
| 4 | Keuangan | P1 | 45 min | `02-owner/04-keuangan.md` |
| 5 | Pelanggan | P2 | 30 min | `02-owner/05-pelanggan.md` |
| 6 | Analitik | P2 | 30 min | `02-owner/06-analitik.md` |

### Feature Testing

| No | Feature | Priority | Est. Time | File |
|----|---------|----------|-----------|------|
| 1 | Minimum Down Payment | P1 | 45 min | `03-features/minimum-down-payment.md` |
| 2 | Booking Payment Fixes | P0 | 60 min | `03-features/booking-payment-fixes.md` |
| 3 | E-Ticket Visibility | P2 | 30 min | `03-features/eticket-visibility.md` |

---

## 📊 Total Estimated Testing Time

| Module | Est. Time |
|--------|-----------|
| User Side | ~2.5 jam |
| Owner Side | ~4.5 jam |
| Features | ~2.5 jam |
| **Total** | **~9.5 jam** |

> 💡 **Tips:** Untuk regression testing, fokus pada P0 dan P1 saja (~4 jam)

---

*Happy Testing! 🎉*

