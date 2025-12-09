# 🏠 User Beranda (Home Page)

> **Module:** User  
> **Route:** `/` atau `/home`  
> **Priority:** P1  
> **Est. Time:** 30 menit  
> **Author:** Mainow

---

## 📋 Overview

Halaman Beranda adalah landing page utama untuk user/customer. Halaman ini menampilkan:
- Search bar untuk cari venue
- Sport types (kategori olahraga)
- Featured venues
- Popular venues
- Nearby venues (berdasarkan lokasi)
- List kota

---

## ✅ Prerequisites

| Requirement | Status |
|-------------|--------|
| User account ready (optional - page public) | ☐ |
| Venue data tersedia di database | ☐ |
| Location permission ready untuk test | ☐ |

---

## 🧪 Test Cases

### Phase 1: P0 - Smoke Test (5 menit)

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| HOME-001 | Halaman load tanpa error | ☐ | ☐ | |
| HOME-002 | Tidak ada console error | ☐ | ☐ | |
| HOME-003 | Content visible (tidak blank) | ☐ | ☐ | |
| HOME-004 | Navigation berfungsi (navbar/footer) | ☐ | ☐ | |

**🛑 STOP jika ada yang FAIL - report sebagai Critical bug**

---

### Phase 2: P1 - Happy Path (15 menit)

#### 2.1 Page Load & Display

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| HOME-101 | Skeleton loading tampil saat data dimuat | ☐ | ☐ | |
| HOME-102 | Page load time < 3 detik | ☐ | ☐ | |
| HOME-103 | Tidak ada flash of unstyled content (FOUC) | ☐ | ☐ | |

#### 2.2 Search Bar

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| HOME-104 | Search bar visible dan dapat di-focus | ☐ | ☐ | |
| HOME-105 | Placeholder text tampil | ☐ | ☐ | |
| HOME-106 | Keyboard muncul saat tap di mobile | N/A | ☐ | |
| HOME-107 | Search dengan keyword valid menampilkan hasil | ☐ | ☐ | |
| HOME-108 | Click hasil search navigasi ke venue detail | ☐ | ☐ | |

#### 2.3 Sport Types

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| HOME-109 | Sport type icons tampil (badminton, futsal, dll) | ☐ | ☐ | |
| HOME-110 | Click/tap sport type navigasi ke explore dengan filter | ☐ | ☐ | |
| HOME-111 | Horizontal scroll berfungsi jika banyak types | ☐ | ☐ | |

#### 2.4 Featured & Popular Venues

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| HOME-112 | Featured venues section tampil dengan data | ☐ | ☐ | |
| HOME-113 | Venue card: image, nama, alamat, rating tampil | ☐ | ☐ | |
| HOME-114 | Venue card: harga minimum tampil (format Rupiah) | ☐ | ☐ | |
| HOME-115 | Click venue card navigasi ke venue detail | ☐ | ☐ | |
| HOME-116 | Popular venues section tampil | ☐ | ☐ | |

#### 2.5 Cities Section

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| HOME-117 | Cities list tampil | ☐ | ☐ | |
| HOME-118 | Click city navigasi ke explore dengan filter city | ☐ | ☐ | |

---

### Phase 3: P2 - Negative & Edge Cases (10 menit)

#### 3.1 Search Edge Cases

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| HOME-201 | Search keyword tidak ditemukan → empty state | ☐ | ☐ | |
| HOME-202 | Search dengan special characters tidak error | ☐ | ☐ | |
| HOME-203 | Clear search button berfungsi | ☐ | ☐ | |
| HOME-204 | Debounce berfungsi (tidak spam request) | ☐ | ☐ | |

#### 3.2 Empty States

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| HOME-205 | Empty state tampil jika tidak ada featured venues | ☐ | ☐ | |
| HOME-206 | Venue tanpa rating → "Belum ada rating" | ☐ | ☐ | |
| HOME-207 | Venue tanpa gambar → placeholder image | ☐ | ☐ | |

#### 3.3 Location (Nearby Venues)

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| HOME-208 | Location permission prompt muncul | ☐ | ☐ | |
| HOME-209 | Jika diizinkan → nearby venues dengan jarak | ☐ | ☐ | |
| HOME-210 | Jika ditolak → section tetap tampil tanpa jarak | ☐ | ☐ | |

---

### Phase 4: P3 - Edge Cases (Optional, 5 menit)

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| HOME-301 | Venue dengan nama sangat panjang di-truncate | ☐ | ☐ | |
| HOME-302 | Price sangat besar ter-format dengan benar | ☐ | ☐ | |
| HOME-303 | Search dengan string >100 chars tidak error | ☐ | ☐ | |
| HOME-304 | Scroll performance dengan banyak venues | ☐ | ☐ | |

---

## 🔗 Common Test Suites

### Authentication
> 📎 Apply: `_common-suites/auth-tests.md` - Section USER
```
☐ AUTH-U01: Page public bisa diakses tanpa login
☐ AUTH-U02: Action booking redirect ke login jika belum login
```

### Mobile UX
> 📎 Apply: `_common-suites/mobile-ux-tests.md`
```
☐ MOB-T01: Touch targets 44px+
☐ MOB-L01: Layout OK di 375px
☐ MOB-S06: Tidak ada horizontal scroll
☐ MOB-N01: Bottom navigation visible
```

### Desktop UX
> 📎 Apply: `_common-suites/desktop-ux-tests.md`
```
☐ DSK-M01: Hover states work
☐ DSK-K01: Tab navigation logical
☐ DSK-B01: Browser back button works
```

### Performance
> 📎 Apply: `_common-suites/performance-tests.md`
```
☐ PERF-L01: Page load < 3s
☐ PERF-A01: Animations smooth
☐ PERF-R01: Images lazy loaded
```

### Dark Mode
> 📎 Apply: `_common-suites/dark-mode-tests.md`
```
☐ DARK-01: Theme toggle works
☐ DARK-C01: Text contrast OK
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
| P1 | 17 | | | |
| P2 | 10 | | | |
| P3 | 4 | | | |
| **Total** | **35** | | | |

### Issues Found
| # | Test ID | Severity | Description |
|---|---------|----------|-------------|
| 1 | | | |
| 2 | | | |

---

## ✅ Sign-off

- [ ] All P0 tests passed
- [ ] All P1 tests passed
- [ ] P2 tests completed

| Role | Name | Date |
|------|------|------|
| QA Tester | | |
| Developer | | |

---

*Next: `02-cari-venue.md` - Search & Explore*

