# 📅 Owner Booking Management

> **Module:** Owner  
> **Routes:** `/owner/bookings/*`  
> **Priority:** P0 (Core Operations)  
> **Est. Time:** 60 menit  
> **Author:** Mainow

---

## 📋 Overview

Booking Management adalah fitur operasional harian owner:
- Daftar Booking (list semua booking)
- Kalender Booking (calendar view)
- Manual Booking (buat booking langsung)
- Check-in (proses check-in customer)
- Block Time (blok waktu tertentu)

---

## ✅ Prerequisites

| Requirement | Status |
|-------------|--------|
| Owner account dengan venue aktif | ☐ |
| Booking data untuk testing | ☐ |
| Customer untuk manual booking test | ☐ |

---

## 🧪 Test Cases

### Phase 1: P0 - Smoke Test (5 menit)

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| BKM-001 | Daftar booking page load | ☐ | ☐ | |
| BKM-002 | Kalender booking page load | ☐ | ☐ | |
| BKM-003 | Manual booking page load | ☐ | ☐ | |
| BKM-004 | Check-in page load | ☐ | ☐ | |

---

### Phase 2: P1 - Happy Path (40 menit)

#### 2.1 Daftar Booking (List)

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| BKM-101 | Booking list tampil dengan data | ☐ | ☐ | |
| BKM-102 | Columns: Kode, Customer, Court, Tanggal, Status | ☐ | ☐ | |
| BKM-103 | Filter by status (all, pending, confirmed, etc) | ☐ | ☐ | |
| BKM-104 | Filter by date range | ☐ | ☐ | |
| BKM-105 | Search by booking code | ☐ | ☐ | |
| BKM-106 | Search by customer name | ☐ | ☐ | |
| BKM-107 | Sort by date (newest/oldest) | ☐ | ☐ | |
| BKM-108 | Pagination berfungsi | ☐ | ☐ | |
| BKM-109 | Click row → booking detail | ☐ | ☐ | |
| BKM-110 | Status badge dengan warna | ☐ | ☐ | |

#### 2.2 Kalender Booking

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| BKM-111 | Calendar view tampil (month/week/day) | ☐ | ☐ | |
| BKM-112 | Bookings tampil sebagai blocks | ☐ | ☐ | |
| BKM-113 | Color coding per status | ☐ | ☐ | |
| BKM-114 | Navigate next/previous month | ☐ | ☐ | |
| BKM-115 | Click booking → detail popup | ☐ | ☐ | |
| BKM-116 | Filter by court | ☐ | ☐ | |
| BKM-117 | Today indicator | ☐ | ☐ | |

#### 2.3 Manual Booking

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| BKM-118 | Select customer (search/create new) | ☐ | ☐ | |
| BKM-119 | Select court | ☐ | ☐ | |
| BKM-120 | Select date | ☐ | ☐ | |
| BKM-121 | Select time slots (available only) | ☐ | ☐ | |
| BKM-122 | Max 3 slots enforced | ☐ | ☐ | |
| BKM-123 | Price calculated automatically | ☐ | ☐ | |
| BKM-124 | Payment method selection | ☐ | ☐ | |
| BKM-125 | Notes field | ☐ | ☐ | |
| BKM-126 | Create booking → success | ☐ | ☐ | |
| BKM-127 | Booking reflected di calendar | ☐ | ☐ | |

#### 2.4 Check-in

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| BKM-128 | Check-in page dengan scanner (mobile) | N/A | ☐ | |
| BKM-129 | Manual input booking code | ☐ | ☐ | |
| BKM-130 | Search customer name | ☐ | ☐ | |
| BKM-131 | Today's bookings list | ☐ | ☐ | |
| BKM-132 | Click "Check-in" button → confirmation | ☐ | ☐ | |
| BKM-133 | Check-in success → status update | ☐ | ☐ | |
| BKM-134 | Collect remaining payment (jika ada) | ☐ | ☐ | |
| BKM-135 | Cannot check-in: not today | ☐ | ☐ | |
| BKM-136 | Cannot check-in: already checked in | ☐ | ☐ | |

#### 2.5 Block Time

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| BKM-137 | View existing blocks | ☐ | ☐ | |
| BKM-138 | Create new block | ☐ | ☐ | |
| BKM-139 | Select court(s) untuk block | ☐ | ☐ | |
| BKM-140 | Select date range | ☐ | ☐ | |
| BKM-141 | Select time range | ☐ | ☐ | |
| BKM-142 | Add reason for block | ☐ | ☐ | |
| BKM-143 | Save block → slots unavailable | ☐ | ☐ | |
| BKM-144 | Edit existing block | ☐ | ☐ | |
| BKM-145 | Delete block → slots available again | ☐ | ☐ | |

---

### Phase 3: P2 - Negative & Edge Cases (15 menit)

#### 3.1 Manual Booking Edge Cases

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| BKM-201 | Create booking pada slot yang sudah di-book → error | ☐ | ☐ | |
| BKM-202 | Create booking pada blocked time → error | ☐ | ☐ | |
| BKM-203 | Create booking untuk waktu yang sudah lewat → error | ☐ | ☐ | |

#### 3.2 Check-in Edge Cases

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| BKM-204 | Scan invalid QR code → error message | ☐ | ☐ | |
| BKM-205 | Check-in cancelled booking → error | ☐ | ☐ | |
| BKM-206 | Check-in pending_payment → warning/option | ☐ | ☐ | |

#### 3.3 Block Time Edge Cases

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| BKM-207 | Block time dengan existing bookings → warning | ☐ | ☐ | |
| BKM-208 | Overlapping blocks handling | ☐ | ☐ | |

#### 3.4 Data Consistency

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| BKM-209 | New booking dari user muncul di list (polling) | ☐ | ☐ | |
| BKM-210 | Status change reflected immediately | ☐ | ☐ | |
| BKM-211 | Calendar sync dengan list view | ☐ | ☐ | |

---

## 🔗 Common Test Suites

### Authentication
> 📎 Apply: `_common-suites/auth-tests.md` - Section OWNER

### Mobile UX
> 📎 Apply: `_common-suites/mobile-ux-tests.md`

### Performance
> 📎 Apply: `_common-suites/performance-tests.md`
```
☐ PERF-D03: API response < 500ms
☐ PERF-D06: Debounced search
```

---

## 📝 Test Execution

### Summary
| Priority | Total | Passed | Failed | Blocked |
|----------|-------|--------|--------|---------|
| P0 | 4 | | | |
| P1 | 45 | | | |
| P2 | 11 | | | |
| **Total** | **60** | | | |

---

## ✅ Sign-off

| Role | Name | Date |
|------|------|------|
| QA Tester | | |
| Developer | | |

---

*Next: `04-keuangan.md` - Financial Management*

