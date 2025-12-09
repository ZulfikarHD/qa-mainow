# 👥 Owner Pelanggan (Customers)

> **Module:** Owner  
> **Route:** `/owner/customers`  
> **Priority:** P2  
> **Est. Time:** 30 menit  
> **Author:** Mainow

---

## 📋 Overview

Modul Pelanggan untuk owner melihat:
- Daftar pelanggan
- Detail pelanggan & history booking
- Customer stats

---

## ✅ Prerequisites

| Requirement | Status |
|-------------|--------|
| Owner account dengan venue aktif | ☐ |
| Customer data (min 10 customers) | ☐ |

---

## 🧪 Test Cases

### Phase 1: P0 - Smoke Test (2 menit)

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| CUST-001 | Page load tanpa error | ☐ | ☐ | |
| CUST-002 | Customer list tampil | ☐ | ☐ | |

---

### Phase 2: P1 - Happy Path (18 menit)

#### 2.1 Customer List

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| CUST-101 | Customer list dengan avatar, nama, contact | ☐ | ☐ | |
| CUST-102 | Total bookings per customer | ☐ | ☐ | |
| CUST-103 | Total spend per customer | ☐ | ☐ | |
| CUST-104 | Last visit date | ☐ | ☐ | |
| CUST-105 | Search by name | ☐ | ☐ | |
| CUST-106 | Search by phone | ☐ | ☐ | |
| CUST-107 | Sort by total bookings | ☐ | ☐ | |
| CUST-108 | Sort by total spend | ☐ | ☐ | |
| CUST-109 | Pagination | ☐ | ☐ | |

#### 2.2 Customer Detail

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| CUST-110 | Click customer → detail view | ☐ | ☐ | |
| CUST-111 | Customer info (nama, phone, email) | ☐ | ☐ | |
| CUST-112 | Customer stats (total bookings, total spent, avg) | ☐ | ☐ | |
| CUST-113 | Booking history list | ☐ | ☐ | |
| CUST-114 | Click booking → booking detail | ☐ | ☐ | |
| CUST-115 | Call customer button (tel: link) | ☐ | ☐ | |
| CUST-116 | WhatsApp button | ☐ | ☐ | |

---

### Phase 3: P2 - Edge Cases (10 menit)

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| CUST-201 | No customers → empty state | ☐ | ☐ | |
| CUST-202 | Customer tanpa booking history | ☐ | ☐ | |
| CUST-203 | Search no results → empty state | ☐ | ☐ | |
| CUST-204 | Customer dengan nama sangat panjang | ☐ | ☐ | |
| CUST-205 | Customer tanpa phone number | ☐ | ☐ | |

---

## 🔗 Common Test Suites

### Authentication
> 📎 Apply: `_common-suites/auth-tests.md` - Section OWNER

### Mobile UX
> 📎 Apply: `_common-suites/mobile-ux-tests.md`

---

## 📝 Test Execution

### Summary
| Priority | Total | Passed | Failed | Blocked |
|----------|-------|--------|--------|---------|
| P0 | 2 | | | |
| P1 | 16 | | | |
| P2 | 5 | | | |
| **Total** | **23** | | | |

---

## ✅ Sign-off

| Role | Name | Date |
|------|------|------|
| QA Tester | | |
| Developer | | |

---

*Next: `06-analitik.md` - Analytics*

