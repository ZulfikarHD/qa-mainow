# 📊 Owner Analitik (Analytics)

> **Module:** Owner  
> **Route:** `/owner/analytics`  
> **Priority:** P2  
> **Est. Time:** 30 menit  
> **Author:** Mainow

---

## 📋 Overview

Halaman Analitik memberikan insight tentang:
- Overview stats (booking hari ini, bulan ini, dll)
- Trend booking
- Hari populer (distribusi per hari)
- Jam sibuk (distribusi per jam)
- Insights & recommendations

---

## ✅ Prerequisites

| Requirement | Status |
|-------------|--------|
| Owner account dengan venue aktif | ☐ |
| Booking data min 30 hari | ☐ |

---

## 🧪 Test Cases

### Phase 1: P0 - Smoke Test (2 menit)

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| ANLK-001 | Page load tanpa error | ☐ | ☐ | |
| ANLK-002 | Charts visible | ☐ | ☐ | |

---

### Phase 2: P1 - Happy Path (18 menit)

#### 2.1 Header & Period Selector

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| ANLK-101 | Header "Analitik Booking" tampil | ☐ | ☐ | |
| ANLK-102 | Period selector (7, 14, 30, 60 Hari) | ☐ | ☐ | |
| ANLK-103 | Default 30 hari selected | ☐ | ☐ | |
| ANLK-104 | Change period → data update | ☐ | ☐ | |

#### 2.2 Overview Stats

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| ANLK-105 | Stats cards (Booking Hari Ini, Bulan Ini, 7 Hari Ke Depan, Bulan Lalu) | ☐ | ☐ | |
| ANLK-106 | Growth indicator dengan persentase | ☐ | ☐ | |
| ANLK-107 | Color coding (positive green, negative red) | ☐ | ☐ | |

#### 2.3 Insights Section

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| ANLK-108 | Insights section tampil (jika ada data) | ☐ | ☐ | |
| ANLK-109 | "Hari Tersibuk" insight | ☐ | ☐ | |
| ANLK-110 | "Jam Sibuk" insight | ☐ | ☐ | |
| ANLK-111 | Section collapsible | ☐ | ☐ | |

#### 2.4 Trend Booking Chart

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| ANLK-112 | Bar chart tampil | ☐ | ☐ | |
| ANLK-113 | Weekend bars different color (amber) | ☐ | ☐ | |
| ANLK-114 | Weekday bars color (emerald) | ☐ | ☐ | |
| ANLK-115 | Hover/tap tooltip dengan tanggal & jumlah | ☐ | ☐ | |
| ANLK-116 | Summary row (Total, Rata-rata, Pertumbuhan) | ☐ | ☐ | |

#### 2.5 Hari Populer Chart

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| ANLK-117 | 7 bars untuk setiap hari | ☐ | ☐ | |
| ANLK-118 | Day labels (Min, Sen, Sel, dst) | ☐ | ☐ | |
| ANLK-119 | Count dan percentage tampil | ☐ | ☐ | |
| ANLK-120 | Legend (Hari Kerja, Weekend) | ☐ | ☐ | |

#### 2.6 Jam Sibuk Chart

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| ANLK-121 | Bars untuk jam 06:00-23:00 | ☐ | ☐ | |
| ANLK-122 | Peak hours highlighted (purple) | ☐ | ☐ | |
| ANLK-123 | Top 3 peak hours summary | ☐ | ☐ | |

---

### Phase 3: P2 - Edge Cases (10 menit)

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| ANLK-201 | Owner baru tanpa data → dummy data notice | ☐ | ☐ | |
| ANLK-202 | All bookings = 0 → minimal bar height | ☐ | ☐ | |
| ANLK-203 | No peak hours → "-" display | ☐ | ☐ | |
| ANLK-204 | 60 days data → chart scrollable | ☐ | ☐ | |
| ANLK-205 | Rapid period switching → no race condition | ☐ | ☐ | |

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
| P0 | 2 | | | |
| P1 | 23 | | | |
| P2 | 5 | | | |
| **Total** | **30** | | | |

---

## ✅ Sign-off

| Role | Name | Date |
|------|------|------|
| QA Tester | | |
| Developer | | |

---

*Owner Module Complete! Next: `03-features/` - Feature-specific testing*

