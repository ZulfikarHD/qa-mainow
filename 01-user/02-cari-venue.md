# 🔍 User Cari Venue (Search & Explore)

> **Module:** User  
> **Route:** `/explore` atau `/venues`  
> **Priority:** P0 (Core Feature)  
> **Est. Time:** 45 menit  
> **Author:** Mainow

---

## 📋 Overview

Halaman Cari Venue adalah fitur inti untuk menemukan venue olahraga. Fitur meliputi:
- Search by keyword
- Filter by sport type, city, price range
- Sort by rating, price, distance
- Map view (jika ada)
- Venue cards dengan detail

---

## ✅ Prerequisites

| Requirement | Status |
|-------------|--------|
| Venue data tersedia (min 10 venues) | ☐ |
| Multiple sport types tersedia | ☐ |
| Multiple cities tersedia | ☐ |
| Location permission untuk test distance | ☐ |

---

## 🧪 Test Cases

### Phase 1: P0 - Smoke Test (5 menit)

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| SEARCH-001 | Halaman load tanpa error | ☐ | ☐ | |
| SEARCH-002 | Search input visible | ☐ | ☐ | |
| SEARCH-003 | Venue list tampil | ☐ | ☐ | |
| SEARCH-004 | Filter section accessible | ☐ | ☐ | |

**🛑 STOP jika ada yang FAIL - report sebagai Critical bug**

---

### Phase 2: P1 - Happy Path (25 menit)

#### 2.1 Search Functionality

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| SEARCH-101 | Search dengan nama venue → hasil sesuai | ☐ | ☐ | |
| SEARCH-102 | Search dengan lokasi → hasil sesuai | ☐ | ☐ | |
| SEARCH-103 | Clear search button berfungsi | ☐ | ☐ | |
| SEARCH-104 | Search result count tampil | ☐ | ☐ | |
| SEARCH-105 | Debounce search (tidak spam API) | ☐ | ☐ | |

#### 2.2 Filter - Sport Type

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| SEARCH-106 | Sport type filter tampil | ☐ | ☐ | |
| SEARCH-107 | Select sport type → hasil ter-filter | ☐ | ☐ | |
| SEARCH-108 | Multiple sport types dapat dipilih | ☐ | ☐ | |
| SEARCH-109 | Clear filter sport berfungsi | ☐ | ☐ | |

#### 2.3 Filter - City/Location

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| SEARCH-110 | City filter dropdown tampil | ☐ | ☐ | |
| SEARCH-111 | Select city → hasil ter-filter | ☐ | ☐ | |
| SEARCH-112 | "Terdekat" option (dengan location) | ☐ | ☐ | |

#### 2.4 Filter - Price Range

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| SEARCH-113 | Price range filter tampil | ☐ | ☐ | |
| SEARCH-114 | Set min price → hasil ter-filter | ☐ | ☐ | |
| SEARCH-115 | Set max price → hasil ter-filter | ☐ | ☐ | |
| SEARCH-116 | Price range preset buttons berfungsi | ☐ | ☐ | |
| SEARCH-116a | **Price preset ter-highlight setelah applied** | ☐ | ☐ | |
| SEARCH-116b | Re-open filter → preset tetap selected | ☐ | ☐ | |

#### 2.5 Sort

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| SEARCH-117 | Sort dropdown tampil | ☐ | ☐ | |
| SEARCH-118 | Sort by rating (tertinggi) | ☐ | ☐ | |
| SEARCH-119 | Sort by price (termurah) | ☐ | ☐ | |
| SEARCH-120 | Sort by distance (terdekat) - jika ada | ☐ | ☐ | |
| SEARCH-120a | **Sort dropdown tidak tertutup venue cards** | ☐ | ☐ | |
| SEARCH-120b | **Sort selected ter-highlight** | ☐ | ☐ | |

#### 2.6 Venue Cards

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| SEARCH-121 | Venue image tampil | ☐ | ☐ | |
| SEARCH-122 | Venue name tampil (truncate jika panjang) | ☐ | ☐ | |
| SEARCH-123 | Venue address/city tampil | ☐ | ☐ | |
| SEARCH-124 | Rating stars tampil | ☐ | ☐ | |
| SEARCH-125 | Starting price tampil (Rp format) | ☐ | ☐ | |
| SEARCH-126 | Sport type badges tampil | ☐ | ☐ | |
| SEARCH-127 | Click card → venue detail page | ☐ | ☐ | |
| SEARCH-128a | **Availability badge tampil** (Tersedia/Limited/Fully booked) | ☐ | ☐ | |
| SEARCH-128b | **Fully booked card ter-dimmed** | ☐ | ☐ | |
| SEARCH-128c | **Closed venue badge merah** | ☐ | ☐ | |

#### 2.7 Pagination/Infinite Scroll

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| SEARCH-128 | Pagination atau infinite scroll berfungsi | ☐ | ☐ | |
| SEARCH-129 | Load more tidak duplicate data | ☐ | ☐ | |
| SEARCH-130 | Page/scroll position preserved saat back | ☐ | ☐ | |

---

### Phase 3: P2 - Negative & Edge Cases (15 menit)

#### 3.1 Empty & No Results

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| SEARCH-201 | No results → empty state dengan message | ☐ | ☐ | |
| SEARCH-202 | Empty state suggest clear filters | ☐ | ☐ | |
| SEARCH-203 | Filter combination dengan 0 result | ☐ | ☐ | |

#### 3.2 Filter Edge Cases

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| SEARCH-204 | Min price > Max price handling | ☐ | ☐ | |
| SEARCH-205 | Multiple filters kombinasi berfungsi | ☐ | ☐ | |
| SEARCH-206 | Clear all filters button | ☐ | ☐ | |
| SEARCH-207 | Active filter chips tampil | ☐ | ☐ | |

#### 3.3 URL & State

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| SEARCH-208 | Filters reflected di URL params | ☐ | ☐ | |
| SEARCH-209 | Share URL dengan filters → filters applied | ☐ | ☐ | |
| SEARCH-210 | Browser back → previous filter state | ☐ | ☐ | |

#### 3.4 Mobile Filter UX

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| SEARCH-211 | Filter button opens bottom sheet/modal | N/A | ☐ | |
| SEARCH-212 | Apply filter button berfungsi | N/A | ☐ | |
| SEARCH-213 | Close/dismiss filter sheet | N/A | ☐ | |
| SEARCH-214 | Filter count badge pada filter button | N/A | ☐ | |

---

### Phase 4: P3 - Edge Cases (Optional, 5 menit)

| ID | Test Case | Desktop | Mobile | Status |
|----|-----------|---------|--------|--------|
| SEARCH-301 | Search dengan special characters | ☐ | ☐ | |
| SEARCH-302 | Very long search query (100+ chars) | ☐ | ☐ | |
| SEARCH-303 | Rapid filter changes (race condition) | ☐ | ☐ | |
| SEARCH-304 | 100+ venues performance | ☐ | ☐ | |
| SEARCH-305 | Location permission denied → graceful fallback | ☐ | ☐ | |

---

## 🔗 Common Test Suites

### Mobile UX
> 📎 Apply: `_common-suites/mobile-ux-tests.md`
```
☐ MOB-T01: Touch targets 44px+
☐ MOB-K01: Keyboard tidak menutupi input
☐ MOB-S01: Scroll smooth
☐ MOB-L01: Layout OK di 375px
```

### Desktop UX
> 📎 Apply: `_common-suites/desktop-ux-tests.md`
```
☐ DSK-M01: Hover states work
☐ DSK-K01: Tab navigation logical
☐ DSK-B01: Browser back button works
☐ DSK-W01: Window resize responsive
```

### Performance
> 📎 Apply: `_common-suites/performance-tests.md`
```
☐ PERF-L01: Page load < 3s
☐ PERF-D03: API response < 500ms
☐ PERF-D06: Debounced search
```

### Dark Mode
> 📎 Apply: `_common-suites/dark-mode-tests.md`
```
☐ DARK-01: Theme toggle works
☐ DARK-CP05: Filter dropdowns readable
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
| P2 | 14 | | | |
| P3 | 5 | | | |
| **Total** | **53** | | | |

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

*Next: `03-booking-flow.md` - Booking Process*

