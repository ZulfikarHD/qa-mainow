# 🏟️ Owner Venue Management

> **Module:** Owner  
> **Routes:** `/owner/venue/*`  
> **Priority:** P0 (Core Setup)  
> **Est. Time:** 60 menit  
> **Author:** Mainow

---

## 📋 Overview

Venue Management adalah fitur core untuk owner mengatur venue. Meliputi:
- Informasi Venue (nama, alamat, deskripsi, foto)
- Courts/Lapangan (tambah, edit, hapus)
- Jam Operasional
- Pengaturan Harga
- Facilities/Amenities

---

## ✅ Prerequisites

| Requirement | Status |
|-------------|--------|
| Owner account (verified) | ☐ |
| Venue sudah di-setup (basic) | ☐ |
| Court data untuk testing | ☐ |

---

## 🧪 Test Cases

### Phase 1: P0 - Smoke Test (5 menit)

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| VENUE-001 | Venue info page load | ☐ | ☐ | |
| VENUE-002 | Courts page load | ☐ | ☐ | |
| VENUE-003 | Operating hours page load | ☐ | ☐ | |
| VENUE-004 | Pricing page load | ☐ | ☐ | |

---

### Phase 2: P1 - Happy Path (40 menit)

#### 2.1 Informasi Venue

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| VENUE-101 | View venue info (nama, alamat, deskripsi) | ☐ | ☐ | |
| VENUE-102 | Edit nama venue → save success | ☐ | ☐ | |
| VENUE-103 | Edit alamat venue → save success | ☐ | ☐ | |
| VENUE-104 | Edit deskripsi → save success | ☐ | ☐ | |
| VENUE-105 | Upload foto venue → preview & save | ☐ | ☐ | |
| VENUE-106 | Reorder foto (drag & drop) | ☐ | ☐ | |
| VENUE-107 | Delete foto → confirmation → success | ☐ | ☐ | |
| VENUE-108 | Edit contact info (phone, email) | ☐ | ☐ | |
| VENUE-109 | Edit location (map picker jika ada) | ☐ | ☐ | |
| VENUE-110 | Select facilities/amenities | ☐ | ☐ | |

#### 2.2 Courts Management

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| VENUE-111 | View courts list | ☐ | ☐ | |
| VENUE-112 | Add new court button → form | ☐ | ☐ | |
| VENUE-113 | Fill court name → required | ☐ | ☐ | |
| VENUE-114 | Select sport type → required | ☐ | ☐ | |
| VENUE-115 | Set base price → required | ☐ | ☐ | |
| VENUE-116 | Save court → success message | ☐ | ☐ | |
| VENUE-117 | Edit existing court | ☐ | ☐ | |
| VENUE-118 | Toggle court active/inactive | ☐ | ☐ | |
| VENUE-119 | Delete court → confirmation → success | ☐ | ☐ | |
| VENUE-120 | Upload court photo | ☐ | ☐ | |

#### 2.3 Operating Hours

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| VENUE-121 | View operating hours per day | ☐ | ☐ | |
| VENUE-122 | Set open time (time picker) | ☐ | ☐ | |
| VENUE-123 | Set close time | ☐ | ☐ | |
| VENUE-124 | Toggle day open/closed | ☐ | ☐ | |
| VENUE-125 | Set break time (multiple breaks) | ☐ | ☐ | |
| VENUE-126 | Copy to all days button | ☐ | ☐ | |
| VENUE-127 | Save operating hours → success | ☐ | ☐ | |

#### 2.4 Pricing Settings

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| VENUE-128 | View base price per court | ☐ | ☐ | |
| VENUE-129 | Set weekend pricing (different rate) | ☐ | ☐ | |
| VENUE-130 | Set peak hour pricing | ☐ | ☐ | |
| VENUE-131 | Set holiday pricing | ☐ | ☐ | |
| VENUE-132 | Price format Rupiah validation | ☐ | ☐ | |
| VENUE-133 | Save pricing → success | ☐ | ☐ | |

#### 2.5 Booking Settings

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| VENUE-134 | Toggle require deposit | ☐ | ☐ | |
| VENUE-135 | Set deposit percentage | ☐ | ☐ | |
| VENUE-136 | Set cancellation policy | ☐ | ☐ | |
| VENUE-137 | Set advance booking limit (days) | ☐ | ☐ | |

---

### Phase 3: P2 - Negative & Edge Cases (15 menit)

#### 3.1 Form Validation

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| VENUE-201 | Empty venue name → error | ☐ | ☐ | |
| VENUE-202 | Empty court name → error | ☐ | ☐ | |
| VENUE-203 | Invalid price (negative) → error | ☐ | ☐ | |
| VENUE-204 | Close time before open time → error | ☐ | ☐ | |
| VENUE-205 | Deposit > 100% → error | ☐ | ☐ | |

#### 3.2 Image Upload

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| VENUE-206 | Upload file too large (>5MB) → error | ☐ | ☐ | |
| VENUE-207 | Upload invalid format → error | ☐ | ☐ | |
| VENUE-208 | Upload multiple images batch | ☐ | ☐ | |
| VENUE-209 | Upload progress indicator | ☐ | ☐ | |

#### 3.3 Court Edge Cases

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| VENUE-210 | Delete court dengan active bookings → warning | ☐ | ☐ | |
| VENUE-211 | Disable court dengan upcoming bookings → warning | ☐ | ☐ | |
| VENUE-212 | Duplicate court name allowed? | ☐ | ☐ | |

#### 3.4 Data Persistence

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| VENUE-213 | Unsaved changes → prompt saat navigate | ☐ | ☐ | |
| VENUE-214 | Browser refresh → data re-fetch | ☐ | ☐ | |
| VENUE-215 | Changes reflected immediately in user app | ☐ | ☐ | |

---

## 🔗 Common Test Suites

### Authentication
> 📎 Apply: `_common-suites/auth-tests.md` - Section OWNER

### Mobile UX
> 📎 Apply: `_common-suites/mobile-ux-tests.md`
```
☐ MOB-K01: Keyboard tidak menutupi input
☐ MOB-T01: Touch targets 44px+
```

### Desktop UX
> 📎 Apply: `_common-suites/desktop-ux-tests.md`
```
☐ DSK-F01: Form fields dapat di-tab
☐ DSK-M07: Drag & drop berfungsi
```

---

## 📝 Test Execution

### Summary
| Priority | Total | Passed | Failed | Blocked |
|----------|-------|--------|--------|---------|
| P0 | 4 | | | |
| P1 | 37 | | | |
| P2 | 15 | | | |
| **Total** | **56** | | | |

---

## ✅ Sign-off

| Role | Name | Date |
|------|------|------|
| QA Tester | | |
| Developer | | |

---

*Next: `03-booking-management.md` - Booking Management*

