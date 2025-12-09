# 🏠 Owner Dashboard

> **Module:** Owner  
> **Route:** `/owner/dashboard`  
> **Priority:** P1  
> **Est. Time:** 45 menit  
> **Author:** Mainow

---

## 📋 Overview

Dashboard Owner adalah landing page untuk owner setelah login. Menampilkan:
- Welcome header dengan stats pills
- Stats cards (Booking, Revenue, Pelanggan, Occupancy)
- Recent bookings
- Upcoming bookings
- Activity feed (real-time polling)
- Quick actions
- Occupancy chart
- Revenue breakdown

---

## ✅ Prerequisites

| Requirement | Status |
|-------------|--------|
| Owner account (verified) | ☐ |
| Venue sudah di-setup | ☐ |
| Memiliki booking data (untuk testing) | ☐ |

---

## 🧪 Test Cases

### Phase 1: P0 - Smoke Test (5 menit)

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| DASH-001 | Page load tanpa error | ☐ | ☐ | |
| DASH-002 | Auth check - redirect jika belum login | ☐ | ☐ | |
| DASH-003 | Stats cards tampil | ☐ | ☐ | |
| DASH-004 | Navigation sidebar berfungsi | ☐ | ☐ | |

**🛑 STOP jika ada yang FAIL - report sebagai Critical bug**

---

### Phase 2: P1 - Happy Path (25 menit)

#### 2.1 Welcome Header

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| DASH-101 | Business name tampil "Selamat Datang, [nama]!" | ☐ | ☐ | |
| DASH-102 | Venue name tampil di subtitle | ☐ | ☐ | |
| DASH-103 | Quick stats pills (Check-in, Akan Datang) | ☐ | ☐ | |

#### 2.2 Stats Cards

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| DASH-104 | 4 stats cards tampil (grid 4 di desktop, 2x2 di mobile) | ☐ | ☐ | |
| DASH-105 | Booking Hari Ini - jumlah benar | ☐ | ☐ | |
| DASH-106 | Pendapatan Bulan Ini - format Rupiah | ☐ | ☐ | |
| DASH-107 | Total Pelanggan - jumlah benar | ☐ | ☐ | |
| DASH-108 | Occupancy Rate - persentase | ☐ | ☐ | |
| DASH-109 | Growth indicator (↑/↓) dengan warna | ☐ | ☐ | |

#### 2.3 Recent Bookings

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| DASH-110 | Section "Booking Terbaru" tampil | ☐ | ☐ | |
| DASH-111 | Max 5 booking terbaru | ☐ | ☐ | |
| DASH-112 | Avatar, nama, court, tanggal, waktu | ☐ | ☐ | |
| DASH-113 | Status badge dengan warna | ☐ | ☐ | |
| DASH-114 | Click booking → modal detail | ☐ | ☐ | |
| DASH-115 | "Lihat Semua" → booking list page | ☐ | ☐ | |
| DASH-116 | Empty state jika tidak ada booking | ☐ | ☐ | |

#### 2.4 Upcoming Bookings

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| DASH-117 | Section "Akan Datang" tampil | ☐ | ☐ | |
| DASH-118 | Badge "SEGERA" untuk booking soon | ☐ | ☐ | |
| DASH-119 | Countdown timer (jam, menit) | ☐ | ☐ | |
| DASH-120 | Check-in button jika eligible | ☐ | ☐ | |
| DASH-121 | Phone button jika ada nomor | ☐ | ☐ | |

#### 2.5 Activity Feed

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| DASH-122 | Activity feed tampil | ☐ | ☐ | |
| DASH-123 | Filter tabs (Semua, Booking, Pembayaran, Review) | ☐ | ☐ | |
| DASH-124 | Polling indicator "Live update aktif" | ☐ | ☐ | |
| DASH-125 | Refresh button berfungsi | ☐ | ☐ | |
| DASH-126 | Click activity → detail modal | ☐ | ☐ | |

#### 2.6 Quick Actions

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| DASH-127 | Quick actions card tampil | ☐ | ☐ | |
| DASH-128 | Booking Manual → /owner/bookings/manual | ☐ | ☐ | |
| DASH-129 | Block Waktu → /owner/bookings/blocks | ☐ | ☐ | |
| DASH-130 | Lihat Kalender → /owner/bookings/calendar | ☐ | ☐ | |

#### 2.7 Occupancy Card

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| DASH-131 | Donut chart tampil | ☐ | ☐ | |
| DASH-132 | Persentase di center chart | ☐ | ☐ | |
| DASH-133 | Color coding (>70% green, 40-70% amber, <40% red) | ☐ | ☐ | |
| DASH-134 | Peak hours section | ☐ | ☐ | |

---

### Phase 3: P2 - Negative & Edge Cases (15 menit)

#### 3.1 Empty States

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| DASH-201 | Owner tanpa venue → redirect setup | ☐ | ☐ | |
| DASH-202 | Owner tanpa booking → stats 0, empty sections | ☐ | ☐ | |
| DASH-203 | Activity feed empty → appropriate message | ☐ | ☐ | |

#### 3.2 Data Edge Cases

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| DASH-204 | Revenue sangat besar (>999.999.999) formatted | ☐ | ☐ | |
| DASH-205 | Occupancy 100% display | ☐ | ☐ | |
| DASH-206 | Nama customer sangat panjang truncated | ☐ | ☐ | |
| DASH-207 | Negative growth percentage display | ☐ | ☐ | |

#### 3.3 Real-time Updates

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| DASH-208 | New booking muncul di activity feed | ☐ | ☐ | |
| DASH-209 | Polling setiap 5 detik | ☐ | ☐ | |
| DASH-210 | Polling stop saat page unmount | ☐ | ☐ | |

#### 3.4 Booking Detail Modal

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| DASH-211 | Modal tampil dengan detail booking | ☐ | ☐ | |
| DASH-212 | QR Code untuk confirmed booking | ☐ | ☐ | |
| DASH-213 | Check-in button di modal | ☐ | ☐ | |
| DASH-214 | Cancel button untuk pending_payment | ☐ | ☐ | |
| DASH-215 | Close modal berfungsi | ☐ | ☐ | |

---

## 🔗 Common Test Suites

### Authentication
> 📎 Apply: `_common-suites/auth-tests.md` - Section OWNER
```
☐ AUTH-O01: Guest redirect ke /owner/login
☐ AUTH-O02: User type 'user' blocked
☐ AUTH-O03: Unverified owner redirect
☐ AUTH-O05: Valid owner can access
```

### Mobile UX
> 📎 Apply: `_common-suites/mobile-ux-tests.md`
```
☐ MOB-T01: Touch targets 44px+
☐ MOB-S01: Scroll smooth
☐ MOB-L01: Layout OK di 375px
☐ MOB-N04: Hamburger menu berfungsi
```

### Desktop UX
> 📎 Apply: `_common-suites/desktop-ux-tests.md`
```
☐ DSK-L05: Sidebar visible
☐ DSK-M01: Hover states work
```

### Performance
> 📎 Apply: `_common-suites/performance-tests.md`
```
☐ PERF-L01: Page load < 3s
☐ PERF-A01: Animations smooth
☐ PERF-D04: Polling tidak drain resources
```

### Dark Mode
> 📎 Apply: `_common-suites/dark-mode-tests.md`
```
☐ DARK-01: Toggle works
☐ DARK-CP03: Status badges readable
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
| P1 | 30 | | | |
| P2 | 15 | | | |
| **Total** | **49** | | | |

### Issues Found
| # | Test ID | Severity | Description |
|---|---------|----------|-------------|
| 1 | | | |

---

## ✅ Sign-off

- [ ] All P0 tests passed
- [ ] All P1 tests passed

| Role | Name | Date |
|------|------|------|
| QA Tester | | |
| Developer | | |

---

*Next: `02-venue-management.md` - Venue & Court Management*

