# 📅 User Booking Flow

> **Module:** User  
> **Routes:** `/venues/:id` → `/checkout` → `/booking/confirmation`  
> **Priority:** P0 (Critical Flow)  
> **Est. Time:** 60 menit  
> **Author:** Mainow

---

## 📋 Overview

Booking Flow adalah flow paling critical di aplikasi. Meliputi:
1. Venue Detail - Lihat info venue
2. Slot Selection - Pilih lapangan, tanggal, waktu
3. Checkout - Review, promo code, payment type
4. Payment - Proses pembayaran
5. Confirmation - E-ticket

---

## ✅ Prerequisites

| Requirement | Status |
|-------------|--------|
| User account (verified) | ☐ |
| Venue dengan court aktif | ☐ |
| Slot tersedia untuk booking | ☐ |
| Promo code aktif (untuk test) | ☐ |
| Payment gateway ready (staging) | ☐ |

---

## 🧪 Test Cases

### Phase 1: P0 - Smoke Test (5 menit)

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| BOOK-001 | Venue detail page load | ☐ | ☐ | |
| BOOK-002 | Court selection visible | ☐ | ☐ | |
| BOOK-003 | Date picker berfungsi | ☐ | ☐ | |
| BOOK-004 | Slot grid tampil | ☐ | ☐ | |
| BOOK-005 | Checkout page accessible | ☐ | ☐ | |

**🛑 STOP jika ada yang FAIL - report sebagai Critical bug**

---

### Phase 2: P1 - Happy Path (35 menit)

#### 2.1 Venue Detail Page

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| BOOK-101 | Venue images gallery tampil | ☐ | ☐ | |
| BOOK-102 | Venue name, address, description | ☐ | ☐ | |
| BOOK-103 | Rating & review count | ☐ | ☐ | |
| BOOK-104 | Operating hours tampil | ☐ | ☐ | |
| BOOK-105 | Facilities/amenities list | ☐ | ☐ | |
| BOOK-106 | Court list dengan pricing | ☐ | ☐ | |

#### 2.2 Court Selection

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| BOOK-107 | Court cards tampil dengan info | ☐ | ☐ | |
| BOOK-108 | Select court → highlighted | ☐ | ☐ | |
| BOOK-109 | Court price per hour tampil | ☐ | ☐ | |
| BOOK-110 | Court availability indicator | ☐ | ☐ | |

#### 2.3 Date & Time Selection

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| BOOK-111 | Date picker default hari ini | ☐ | ☐ | |
| BOOK-112 | Tanggal yang sudah lewat disabled | ☐ | ☐ | |
| BOOK-113 | Select tanggal → slot grid update | ☐ | ☐ | |
| BOOK-114 | Available slots bisa dipilih (green) | ☐ | ☐ | |
| BOOK-115 | Booked slots disabled (gray/red) | ☐ | ☐ | |
| BOOK-116 | Select slot → visual feedback | ☐ | ☐ | |
| BOOK-117 | Multiple consecutive slots dapat dipilih | ☐ | ☐ | |
| BOOK-118 | Maximum 3 jam per booking enforced | ☐ | ☐ | |
| BOOK-119 | Non-consecutive slots ditolak | ☐ | ☐ | |

#### 2.4 Price Preview

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| BOOK-120 | Selected slots summary tampil | ☐ | ☐ | |
| BOOK-121 | Total price calculated correctly | ☐ | ☐ | |
| BOOK-122 | Price breakdown per slot | ☐ | ☐ | |
| BOOK-123 | "Lanjut ke Checkout" button enabled | ☐ | ☐ | |

#### 2.5 Checkout Page

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| BOOK-124 | Booking summary tampil (venue, court, date, time) | ☐ | ☐ | |
| BOOK-125 | Price breakdown tampil | ☐ | ☐ | |
| BOOK-126 | Promo code input tampil | ☐ | ☐ | |
| BOOK-127 | Apply valid promo → discount applied | ☐ | ☐ | |
| BOOK-128 | Invalid promo → error message | ☐ | ☐ | |
| BOOK-129 | Payment type selector (jika venue support DP) | ☐ | ☐ | |
| BOOK-130 | Terms checkbox tampil | ☐ | ☐ | |
| BOOK-131 | Accept terms → submit enabled | ☐ | ☐ | |

#### 2.6 Payment

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| BOOK-132 | Redirect ke payment gateway | ☐ | ☐ | |
| BOOK-133 | Payment countdown timer (5 menit) tampil | ☐ | ☐ | |
| BOOK-134 | Successful payment → confirmation page | ☐ | ☐ | |

#### 2.7 Confirmation Page

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| BOOK-135 | Success message tampil | ☐ | ☐ | |
| BOOK-136 | Booking code tampil | ☐ | ☐ | |
| BOOK-137 | QR Code tampil | ☐ | ☐ | |
| BOOK-138 | Booking details lengkap | ☐ | ☐ | |
| BOOK-139 | "Lihat Booking" button | ☐ | ☐ | |

---

### Phase 3: P2 - Negative & Edge Cases (15 menit)

#### 3.1 Slot Validation

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| BOOK-201 | Select > 3 slots → error message | ☐ | ☐ | |
| BOOK-202 | Select non-consecutive → error message | ☐ | ☐ | |
| BOOK-203 | Slot sudah di-book user lain → error saat submit | ☐ | ☐ | |
| BOOK-204 | Slot yang sudah lewat waktunya disabled | ☐ | ☐ | |

#### 3.2 Payment Edge Cases

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| BOOK-205 | Payment timeout (>5 menit) → booking expired | ☐ | ☐ | |
| BOOK-206 | Payment failed → error message | ☐ | ☐ | |
| BOOK-207 | Cancel payment → slot released | ☐ | ☐ | |

#### 3.3 Promo Code Edge Cases

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| BOOK-208 | Expired promo code → error | ☐ | ☐ | |
| BOOK-209 | Usage limit exceeded → error | ☐ | ☐ | |
| BOOK-210 | Min purchase not met → error | ☐ | ☐ | |
| BOOK-211 | Remove promo code → price reset | ☐ | ☐ | |

#### 3.4 Authentication

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| BOOK-212 | Guest user → redirect ke login saat checkout | ☐ | ☐ | |
| BOOK-213 | Return ke checkout setelah login | ☐ | ☐ | |
| BOOK-214 | Session expired saat checkout → prompt re-login | ☐ | ☐ | |

#### 3.5 Down Payment Flow (Jika venue support)

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| BOOK-215 | Payment type selector tampil | ☐ | ☐ | |
| BOOK-216 | Select "Bayar DP" → amount update | ☐ | ☐ | |
| BOOK-217 | Remaining payment info tampil | ☐ | ☐ | |
| BOOK-218 | Confirmation page shows remaining amount | ☐ | ☐ | |

---

### Phase 4: P3 - Edge Cases (Optional, 5 menit)

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| BOOK-301 | Race condition: 2 users same slot | ☐ | ☐ | |
| BOOK-302 | Double click submit → no duplicate booking | ☐ | ☐ | |
| BOOK-303 | Browser back during checkout | ☐ | ☐ | |
| BOOK-304 | Refresh checkout page → state preserved | ☐ | ☐ | |
| BOOK-305 | Booking dengan promo + DP combination | ☐ | ☐ | |

---

## 🔗 Common Test Suites

### Authentication
> 📎 Apply: `_common-suites/auth-tests.md` - Section USER
```
☐ AUTH-U02: Protected action redirect ke login
☐ AUTH-U03: Return URL after login
```

### Mobile UX
> 📎 Apply: `_common-suites/mobile-ux-tests.md`
```
☐ MOB-T01: Touch targets 44px+
☐ MOB-K01: Keyboard tidak menutupi input
☐ MOB-T05: Double tap tidak duplicate action
```

### Desktop UX
> 📎 Apply: `_common-suites/desktop-ux-tests.md`
```
☐ DSK-M04: Double-click tidak duplicate action
☐ DSK-B01: Browser back button works
```

### Performance
> 📎 Apply: `_common-suites/performance-tests.md`
```
☐ PERF-L01: Page load < 3s
☐ PERF-D01: Skeleton loader tampil
```

---

## 📝 Test Execution

### Session Info
| Field | Value |
|-------|-------|
| Tester | |
| Date | |
| Browser | |
| Device | |

### Summary
| Priority | Total | Passed | Failed | Blocked |
|----------|-------|--------|--------|---------|
| P0 | 5 | | | |
| P1 | 39 | | | |
| P2 | 18 | | | |
| P3 | 5 | | | |
| **Total** | **67** | | | |

### Issues Found
| # | Test ID | Severity | Description |
|---|---------|----------|-------------|
| 1 | | | |
| 2 | | | |

---

## ✅ Sign-off

- [ ] All P0 tests passed
- [ ] All P1 tests passed
- [ ] P2 tests completed (critical path)

| Role | Name | Date |
|------|------|------|
| QA Tester | | |
| Developer | | |

---

*Next: `04-profile.md` - User Profile*

