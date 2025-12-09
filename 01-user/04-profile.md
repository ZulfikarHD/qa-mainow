# 👤 User Profile

> **Module:** User  
> **Routes:** `/profile`, `/bookings`, `/settings`  
> **Priority:** P2  
> **Est. Time:** 20 menit  
> **Author:** Mainow

---

## 📋 Overview

User Profile module meliputi:
- Profile info (nama, email, phone)
- Booking history
- Favorites venues
- Settings & preferences
- Logout

---

## ✅ Prerequisites

| Requirement | Status |
|-------------|--------|
| User account (verified) | ☐ |
| User memiliki booking history | ☐ |
| User memiliki favorite venues | ☐ |

---

## 🧪 Test Cases

### Phase 1: P0 - Smoke Test (3 menit)

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| PROF-001 | Profile page load (auth required) | ☐ | ☐ | |
| PROF-002 | User info tampil | ☐ | ☐ | |
| PROF-003 | Booking history accessible | ☐ | ☐ | |
| PROF-004 | Logout berfungsi | ☐ | ☐ | |

**🛑 STOP jika ada yang FAIL - report sebagai Critical bug**

---

### Phase 2: P1 - Happy Path (10 menit)

#### 2.1 Profile Information

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| PROF-101 | Avatar/photo tampil | ☐ | ☐ | |
| PROF-102 | Nama lengkap tampil | ☐ | ☐ | |
| PROF-103 | Email tampil | ☐ | ☐ | |
| PROF-104 | Phone number tampil (masked) | ☐ | ☐ | |
| PROF-105 | Edit profile button berfungsi | ☐ | ☐ | |

#### 2.2 Edit Profile

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| PROF-106 | Edit form tampil dengan data prefilled | ☐ | ☐ | |
| PROF-107 | Update nama → success | ☐ | ☐ | |
| PROF-108 | Update phone → verification required | ☐ | ☐ | |
| PROF-109 | Cancel edit → no changes | ☐ | ☐ | |

#### 2.3 Booking History

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| PROF-110 | Booking list tampil | ☐ | ☐ | |
| PROF-111 | Booking card: venue, date, status | ☐ | ☐ | |
| PROF-112 | Click booking → detail page | ☐ | ☐ | |
| PROF-113 | Filter by status (upcoming, completed, cancelled) | ☐ | ☐ | |
| PROF-114 | Empty state jika tidak ada booking | ☐ | ☐ | |

#### 2.4 Booking Detail

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| PROF-115 | QR Code tampil (confirmed booking) | ☐ | ☐ | |
| PROF-116 | Booking code tampil | ☐ | ☐ | |
| PROF-117 | Venue info tampil | ☐ | ☐ | |
| PROF-118 | Court, date, time tampil | ☐ | ☐ | |
| PROF-119 | Payment info tampil | ☐ | ☐ | |
| PROF-120 | Cancel booking button (jika eligible) | ☐ | ☐ | |

#### 2.5 Session & Logout

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| PROF-121 | Logout button visible | ☐ | ☐ | |
| PROF-122 | Logout → redirect ke home | ☐ | ☐ | |
| PROF-123 | Session cleared setelah logout | ☐ | ☐ | |

---

### Phase 3: P2 - Negative & Edge Cases (7 menit)

#### 3.1 Form Validation

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| PROF-201 | Empty name → validation error | ☐ | ☐ | |
| PROF-202 | Invalid phone format → error | ☐ | ☐ | |
| PROF-203 | Email not editable (security) | ☐ | ☐ | |

#### 3.2 Booking Cancellation

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| PROF-204 | Cancel eligible booking → success | ☐ | ☐ | |
| PROF-205 | Cancel not eligible (< 24h) → error | ☐ | ☐ | |
| PROF-206 | Confirmation dialog sebelum cancel | ☐ | ☐ | |
| PROF-207 | Refund info tampil setelah cancel | ☐ | ☐ | |

#### 3.3 Empty States

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| PROF-208 | No bookings → empty state | ☐ | ☐ | |
| PROF-209 | No favorites → empty state | ☐ | ☐ | |

---

## 🔗 Common Test Suites

### Authentication
> 📎 Apply: `_common-suites/auth-tests.md` - Section USER
```
☐ AUTH-U02: Protected page redirect ke login
☐ AUTH-S03: Logout clear session
```

### Mobile UX
> 📎 Apply: `_common-suites/mobile-ux-tests.md`
```
☐ MOB-T01: Touch targets 44px+
☐ MOB-K01: Keyboard tidak menutupi input
```

### Desktop UX
> 📎 Apply: `_common-suites/desktop-ux-tests.md`
```
☐ DSK-K01: Tab navigation logical
☐ DSK-F01: Form fields dapat di-tab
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
| P0 | 4 | | | |
| P1 | 23 | | | |
| P2 | 9 | | | |
| **Total** | **36** | | | |

### Issues Found
| # | Test ID | Severity | Description |
|---|---------|----------|-------------|
| 1 | | | |
| 2 | | | |

---

## ✅ Sign-off

- [ ] All P0 tests passed
- [ ] All P1 tests passed

| Role | Name | Date |
|------|------|------|
| QA Tester | | |
| Developer | | |

---

*User Module Complete! Next: `02-owner/01-dashboard.md` - Owner Dashboard*

