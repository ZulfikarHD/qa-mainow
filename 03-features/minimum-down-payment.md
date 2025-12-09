# 💳 Minimum Down Payment

> **Feature:** Payment Type Selector (DP / Full / Custom)  
> **Affects:** User Checkout, Owner Check-in  
> **Priority:** P1  
> **Est. Time:** 45 menit  
> **Author:** Mainow

---

## 📋 Overview

Feature untuk memilih jenis pembayaran saat booking:
- Bayar DP (Down Payment) - Persentase dari total
- Bayar Penuh - 100% langsung
- Nominal Lainnya - Custom amount (min = DP)

---

## ✅ Prerequisites

| Requirement | Status |
|-------------|--------|
| User account verified | ☐ |
| Venue dengan `require_deposit = true` | ☐ |
| Venue dengan `deposit_percentage` terisi | ☐ |
| Venue tanpa deposit requirement (untuk comparison) | ☐ |

---

## 🧪 Test Cases

### Phase 1: P0 - Display Conditions (5 menit)

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| DP-001 | Venue `require_deposit=true` → selector MUNCUL | ☐ | ☐ | |
| DP-002 | Venue `require_deposit=false` → selector TIDAK MUNCUL | ☐ | ☐ | |
| DP-003 | Venue `deposit_percentage=100` → selector TIDAK MUNCUL | ☐ | ☐ | |

---

### Phase 2: P1 - Happy Path (25 menit)

#### 2.1 Payment Options Display

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| DP-101 | Opsi "Bayar DP" dengan amount (% dari total) | ☐ | ☐ | |
| DP-102 | Opsi "Bayar Penuh" dengan total amount | ☐ | ☐ | |
| DP-103 | Opsi "Nominal Lainnya" dengan min = DP amount | ☐ | ☐ | |
| DP-104 | Default selection = "Bayar Penuh" | ☐ | ☐ | |
| DP-105 | Amount ter-format Rupiah | ☐ | ☐ | |

#### 2.2 Selection & Calculation

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| DP-106 | Select "Bayar DP" → price summary update | ☐ | ☐ | |
| DP-107 | Select "Bayar Penuh" → price summary update | ☐ | ☐ | |
| DP-108 | Select "Nominal Lainnya" → input field muncul | ☐ | ☐ | |
| DP-109 | Remaining payment calculated correctly | ☐ | ☐ | |
| DP-110 | Radio button visual feedback | ☐ | ☐ | |

#### 2.3 Custom Amount Input

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| DP-111 | Input field muncul saat "Nominal Lainnya" selected | ☐ | ☐ | |
| DP-112 | Input numeric only | ☐ | ☐ | |
| DP-113 | Input < minimum DP → error | ☐ | ☐ | |
| DP-114 | Input > total amount → error | ☐ | ☐ | |
| DP-115 | Error message dalam Bahasa Indonesia | ☐ | ☐ | |

#### 2.4 Promo Code Interaction

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| DP-116 | Apply promo → total berubah | ☐ | ☐ | |
| DP-117 | Apply promo → DP amount ter-recalculate | ☐ | ☐ | |
| DP-118 | Remove promo → options reset | ☐ | ☐ | |

#### 2.5 Confirmation Page

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| DP-119 | "Tipe Pembayaran" label tampil | ☐ | ☐ | |
| DP-120 | "Dibayar Sekarang" amount correct | ☐ | ☐ | |
| DP-121 | "Sisa Pembayaran" MUNCUL jika ada | ☐ | ☐ | |
| DP-122 | Notice card dengan progress bar | ☐ | ☐ | |
| DP-123 | Progress bar persentase correct | ☐ | ☐ | |

---

### Phase 3: P2 - Edge Cases (10 menit)

#### 3.1 Boundary Values

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| DP-201 | Custom = minimum DP → success | ☐ | ☐ | |
| DP-202 | Custom = total amount → success (= full) | ☐ | ☐ | |
| DP-203 | Custom = min DP - 1 → rejected | ☐ | ☐ | |
| DP-204 | Custom = 0 → rejected | ☐ | ☐ | |

#### 3.2 Venue Settings Edge Cases

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| DP-205 | deposit_percentage = 1% → DP = 1% | ☐ | ☐ | |
| DP-206 | deposit_percentage = 99% → DP = 99% | ☐ | ☐ | |
| DP-207 | Total amount sangat kecil (10.000) | ☐ | ☐ | |
| DP-208 | Total amount sangat besar (10.000.000) | ☐ | ☐ | |

---

### Phase 4: P1 - Owner Side (5 menit)

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| DP-301 | Owner dapat lihat payment type booking | ☐ | ☐ | |
| DP-302 | Owner dapat lihat remaining amount | ☐ | ☐ | |
| DP-303 | "Collect Payment" button muncul jika ada sisa | ☐ | ☐ | |
| DP-304 | Collect remaining → booking confirmed | ☐ | ☐ | |

---

## 📝 Test Execution

### Summary
| Priority | Total | Passed | Failed | Blocked |
|----------|-------|--------|--------|---------|
| P0 | 3 | | | |
| P1 | 27 | | | |
| P2 | 8 | | | |
| **Total** | **38** | | | |

---

## ✅ Sign-off

| Role | Name | Date |
|------|------|------|
| QA Tester | | |
| Developer | | |

