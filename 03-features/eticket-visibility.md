# 🎫 E-Ticket Visibility

> **Feature:** QR Code & E-Ticket Display  
> **Affects:** User Booking Confirmation, User Booking Detail, Owner Check-in  
> **Priority:** P2  
> **Est. Time:** 30 menit  
> **Author:** Mainow

---

## 📋 Overview

Feature untuk menampilkan E-Ticket dengan QR Code:
- User dapat melihat QR code untuk check-in
- Owner dapat scan QR untuk verify booking
- E-Ticket hanya tampil untuk booking confirmed

---

## ✅ Prerequisites

| Requirement | Status |
|-------------|--------|
| User dengan confirmed booking | ☐ |
| Owner account untuk scan test | ☐ |

---

## 🧪 Test Cases

### Phase 1: P0 - Core Display (5 menit)

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| TICK-001 | QR Code tampil di confirmation page | ☐ | ☐ | |
| TICK-002 | QR Code tampil di booking detail | ☐ | ☐ | |
| TICK-003 | QR Code scannable (test dengan owner app) | ☐ | ☐ | |

---

### Phase 2: P1 - Display Rules (15 menit)

#### 2.1 User Side - Confirmation Page

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| TICK-101 | Status "confirmed" → QR TAMPIL | ☐ | ☐ | |
| TICK-102 | Status "pending_payment" → QR TIDAK TAMPIL | ☐ | ☐ | |
| TICK-103 | Status "cancelled" → QR TIDAK TAMPIL | ☐ | ☐ | |
| TICK-104 | Booking code tampil di bawah QR | ☐ | ☐ | |
| TICK-105 | "Scan untuk check-in" instruction | ☐ | ☐ | |

#### 2.2 User Side - Booking Detail

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| TICK-106 | QR Code section di booking detail | ☐ | ☐ | |
| TICK-107 | Full screen QR option (mobile) | N/A | ☐ | |
| TICK-108 | Download/share QR option | ☐ | ☐ | |
| TICK-109 | Booking info: venue, court, date, time | ☐ | ☐ | |

#### 2.3 Owner Side - Modal

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| TICK-110 | QR tampil di booking detail modal | ☐ | ☐ | |
| TICK-111 | QR format "MAINOW:{BOOKING_CODE}" | ☐ | ☐ | |
| TICK-112 | Check-in button di modal | ☐ | ☐ | |

---

### Phase 3: P2 - Edge Cases (10 menit)

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| TICK-201 | Booking sudah checked_in → still show QR | ☐ | ☐ | |
| TICK-202 | QR tidak tampil untuk past booking (>24h) | ☐ | ☐ | |
| TICK-203 | QR readable di low light (contrast check) | N/A | ☐ | |
| TICK-204 | QR size responsive (tidak terlalu kecil) | ☐ | ☐ | |
| TICK-205 | Invalid QR scan → error message | ☐ | ☐ | |
| TICK-206 | QR dari booking user lain → error | ☐ | ☐ | |

---

## 🔗 Common Test Suites

### Dark Mode
> 📎 Apply: `_common-suites/dark-mode-tests.md`
```
☐ QR Code visible di dark mode
☐ Text contrast OK di dark mode
```

---

## 📝 Test Execution

### Summary
| Priority | Total | Passed | Failed | Blocked |
|----------|-------|--------|--------|---------|
| P0 | 3 | | | |
| P1 | 12 | | | |
| P2 | 6 | | | |
| **Total** | **21** | | | |

---

## ✅ Sign-off

| Role | Name | Date |
|------|------|------|
| QA Tester | | |
| Developer | | |

