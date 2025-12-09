# ⏱️ Booking Payment Fixes

> **Feature:** Auto-expire, Race Condition Prevention, Slot Limit  
> **Affects:** User Booking Flow, Owner Check-in  
> **Priority:** P0 (Critical)  
> **Est. Time:** 60 menit  
> **Author:** Mainow

---

## 📋 Overview

Feature ini mencakup perbaikan critical pada booking flow:
1. **Auto-expire** - Booking pending otomatis expire setelah 5 menit
2. **Race Condition Prevention** - Mencegah double booking
3. **Slot Limit** - Maksimal 3 jam per booking

---

## ✅ Prerequisites

| Requirement | Status |
|-------------|--------|
| User account verified | ☐ |
| Venue dengan slot available | ☐ |
| Promo code aktif (untuk revert test) | ☐ |
| Scheduler command dapat dijalankan | ☐ |

---

## 🧪 Test Cases

### Phase 1: P0 - Auto-Expire (20 menit)

#### 1.1 Booking Creation & Pending

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| PAY-001 | Create booking → status pending_payment | ☐ | ☐ | |
| PAY-002 | Countdown timer 5 menit tampil | ☐ | ☐ | |
| PAY-003 | Slot berubah status "booked" | ☐ | ☐ | |
| PAY-004 | Slot tidak bisa dipilih user lain | ☐ | ☐ | |

#### 1.2 Auto-Expire Mechanism

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| PAY-005 | Booking pending > 5 menit → expired | ☐ | ☐ | |
| PAY-006 | Booking pending < 5 menit → tetap pending | ☐ | ☐ | |
| PAY-007 | Booking confirmed tidak terpengaruh | ☐ | ☐ | |

#### 1.3 Slot Release After Expiry

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| PAY-008 | Slot expired → kembali "available" | ☐ | ☐ | |
| PAY-009 | Slot dapat dipilih user lain | ☐ | ☐ | |
| PAY-010 | Multiple slots dari 1 booking semua release | ☐ | ☐ | |

#### 1.4 Promo Code Revert

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| PAY-011 | Booking expired + promo → usage count dikurangi | ☐ | ☐ | |
| PAY-012 | Promo dapat digunakan lagi | ☐ | ☐ | |

---

### Phase 2: P0 - Race Condition Prevention (15 menit)

#### 2.1 Concurrent Booking Same Slot

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| PAY-013 | 2 user pilih slot sama → hanya 1 berhasil | ☐ | ☐ | |
| PAY-014 | User kedua dapat error message jelas | ☐ | ☐ | |
| PAY-015 | No double booking di database | ☐ | ☐ | |

#### 2.2 Prevent Double Submit

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| PAY-016 | Double-click submit → tidak duplicate | ☐ | ☐ | |
| PAY-017 | Back button + resubmit → tidak duplicate | ☐ | ☐ | |
| PAY-018 | Button disabled saat loading | ☐ | ☐ | |

---

### Phase 3: P0 - Slot Limit 3 Jam (10 menit)

#### 3.1 Frontend Validation

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| PAY-019 | Select 1 slot (1 jam) → OK | ☐ | ☐ | |
| PAY-020 | Select 2 slots (2 jam) → OK | ☐ | ☐ | |
| PAY-021 | Select 3 slots (3 jam) → OK | ☐ | ☐ | |
| PAY-022 | Select 4+ slots → blocked + error message | ☐ | ☐ | |
| PAY-023 | Counter "X/3 jam dipilih" tampil | ☐ | ☐ | |

#### 3.2 Backend Validation

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| PAY-024 | API reject > 3 slots request | ☐ | ☐ | |
| PAY-025 | Non-consecutive slots rejected | ☐ | ☐ | |

---

### Phase 4: P1 - Payment Flow (10 menit)

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| PAY-026 | Payment dalam 5 menit → success | ☐ | ☐ | |
| PAY-027 | Payment attempt > 5 menit → expired error | ☐ | ☐ | |
| PAY-028 | Payment success → status confirmed | ☐ | ☐ | |
| PAY-029 | Payment failed → slot released | ☐ | ☐ | |

---

### Phase 5: P2 - Edge Cases (5 menit)

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| PAY-030 | Payment tepat di menit ke-5:00 | ☐ | ☐ | |
| PAY-031 | 10+ users booking slot sama simultaneously | ☐ | ☐ | |
| PAY-032 | User A expired → User B book → User A retry | ☐ | ☐ | |

---

## 📝 Test Execution

### Summary
| Priority | Total | Passed | Failed | Blocked |
|----------|-------|--------|--------|---------|
| P0 | 25 | | | |
| P1 | 4 | | | |
| P2 | 3 | | | |
| **Total** | **32** | | | |

---

## ✅ Sign-off

| Role | Name | Date |
|------|------|------|
| QA Tester | | |
| Developer | | |

---

*Feature test complete!*

