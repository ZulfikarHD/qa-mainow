# 💰 Owner Keuangan (Financial)

> **Module:** Owner  
> **Routes:** `/owner/financial/*`  
> **Priority:** P1  
> **Est. Time:** 45 menit  
> **Author:** Mainow

---

## 📋 Overview

Modul Keuangan owner meliputi:
- Pendapatan (Revenue overview)
- Transaksi (Transaction list)
- Pending Payments
- Refunds
- Payouts (Pencairan)

---

## ✅ Prerequisites

| Requirement | Status |
|-------------|--------|
| Owner account dengan venue aktif | ☐ |
| Transaction data untuk testing | ☐ |
| Pending payments data | ☐ |

---

## 🧪 Test Cases

### Phase 1: P0 - Smoke Test (3 menit)

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| FIN-001 | Revenue page load | ☐ | ☐ | |
| FIN-002 | Transactions page load | ☐ | ☐ | |
| FIN-003 | Navigation between pages | ☐ | ☐ | |

---

### Phase 2: P1 - Happy Path (30 menit)

#### 2.1 Revenue Page (Pendapatan)

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| FIN-101 | Hero card "Total Pendapatan" tampil | ☐ | ☐ | |
| FIN-102 | Revenue amount format Rupiah | ☐ | ☐ | |
| FIN-103 | Growth indicator (% vs period lalu) | ☐ | ☐ | |
| FIN-104 | Period selector (Hari, Minggu, Bulan, Tahun) | ☐ | ☐ | |
| FIN-105 | Change period → data update | ☐ | ☐ | |
| FIN-106 | Stats cards (Total Transaksi, Rata-rata, Tertinggi, Pending) | ☐ | ☐ | |
| FIN-107 | Revenue trend chart | ☐ | ☐ | |
| FIN-108 | Revenue breakdown by source | ☐ | ☐ | |
| FIN-109 | Top performing courts | ☐ | ☐ | |

#### 2.2 Transactions Page

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| FIN-110 | Transaction list tampil | ☐ | ☐ | |
| FIN-111 | Search by booking code | ☐ | ☐ | |
| FIN-112 | Search by customer name | ☐ | ☐ | |
| FIN-113 | Filter by status (Pending, Completed, Failed) | ☐ | ☐ | |
| FIN-114 | Filter by date range | ☐ | ☐ | |
| FIN-115 | Filter by payment method | ☐ | ☐ | |
| FIN-116 | Sort by amount, date | ☐ | ☐ | |
| FIN-117 | Pagination | ☐ | ☐ | |
| FIN-118 | Export CSV button | ☐ | ☐ | |
| FIN-119 | Export download dengan data | ☐ | ☐ | |
| FIN-120 | Mobile: card view | N/A | ☐ | |
| FIN-121 | Desktop: table view | ☐ | N/A | |

#### 2.3 Pending Payments

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| FIN-122 | Pending payments list | ☐ | ☐ | |
| FIN-123 | Total pending amount | ☐ | ☐ | |
| FIN-124 | Time since pending indicator | ☐ | ☐ | |
| FIN-125 | Urgency badge (overdue) | ☐ | ☐ | |
| FIN-126 | WhatsApp reminder button | ☐ | ☐ | |
| FIN-127 | Mark as paid button | ☐ | ☐ | |
| FIN-128 | Empty state: "Tidak ada pembayaran tertunda" | ☐ | ☐ | |

#### 2.4 Payouts (Pencairan)

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| FIN-129 | Next payout schedule tampil | ☐ | ☐ | |
| FIN-130 | Countdown ke payout date | ☐ | ☐ | |
| FIN-131 | Estimated amount | ☐ | ☐ | |
| FIN-132 | Payout breakdown (gross, fees, net) | ☐ | ☐ | |
| FIN-133 | Payout history list | ☐ | ☐ | |
| FIN-134 | Download statement button | ☐ | ☐ | |
| FIN-135 | Bank account info (masked) | ☐ | ☐ | |

---

### Phase 3: P2 - Negative & Edge Cases (12 menit)

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| FIN-201 | No revenue → Rp 0 display | ☐ | ☐ | |
| FIN-202 | No transactions → empty state | ☐ | ☐ | |
| FIN-203 | Very large amounts (>999.999.999) | ☐ | ☐ | |
| FIN-204 | Export dengan filters applied | ☐ | ☐ | |
| FIN-205 | Chart handle zero data | ☐ | ☐ | |
| FIN-206 | Negative growth percentage display | ☐ | ☐ | |

---

## 🔗 Common Test Suites

### Authentication
> 📎 Apply: `_common-suites/auth-tests.md` - Section OWNER

### Mobile UX
> 📎 Apply: `_common-suites/mobile-ux-tests.md`

### Performance
> 📎 Apply: `_common-suites/performance-tests.md`

### Dark Mode
> 📎 Apply: `_common-suites/dark-mode-tests.md`

---

## 📝 Test Execution

### Summary
| Priority | Total | Passed | Failed | Blocked |
|----------|-------|--------|--------|---------|
| P0 | 3 | | | |
| P1 | 35 | | | |
| P2 | 6 | | | |
| **Total** | **44** | | | |

---

## ✅ Sign-off

| Role | Name | Date |
|------|------|------|
| QA Tester | | |
| Developer | | |

---

*Next: `05-pelanggan.md` - Customer Management*

