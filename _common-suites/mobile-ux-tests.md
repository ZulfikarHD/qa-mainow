# 📱 Mobile UX Test Suite

> **Test cases standar untuk mobile user experience**  
> **Reusable di semua halaman**

---

## Usage

Include test suite ini di checklist dengan menambahkan:
```markdown
### Mobile UX Tests
> 📎 Apply: `_common-suites/mobile-ux-tests.md`
```

---

## 👆 Touch Interactions

| ID | Test Case | Priority | Status | Notes |
|----|-----------|----------|--------|-------|
| MOB-T01 | Touch targets minimal 44x44px | P1 | ☐ | Cek semua buttons |
| MOB-T02 | Tidak ada accidental taps pada adjacent elements | P1 | ☐ | |
| MOB-T03 | Tap feedback visible (scale/color change) | P2 | ☐ | |
| MOB-T04 | Long press tidak trigger unwanted action | P2 | ☐ | |
| MOB-T05 | Double tap tidak create duplicate action | P1 | ☐ | |
| MOB-T06 | Haptic feedback terasa (jika implemented) | P3 | ☐ | |

---

## 📜 Scroll & Gestures

| ID | Test Case | Priority | Status | Notes |
|----|-----------|----------|--------|-------|
| MOB-S01 | Vertical scroll smooth tanpa jank | P1 | ☐ | |
| MOB-S02 | Horizontal scroll pada carousels berfungsi | P1 | ☐ | |
| MOB-S03 | Swipe gestures berfungsi (jika ada) | P2 | ☐ | |
| MOB-S04 | Pull-to-refresh berfungsi (jika implemented) | P2 | ☐ | |
| MOB-S05 | Scroll momentum feels natural | P2 | ☐ | |
| MOB-S06 | Tidak ada horizontal scroll pada body | P1 | ☐ | |
| MOB-S07 | Scroll position preserved saat back | P2 | ☐ | |

---

## ⌨️ Keyboard Behavior

| ID | Test Case | Priority | Status | Notes |
|----|-----------|----------|--------|-------|
| MOB-K01 | Keyboard tidak menutupi input field aktif | P0 | ☐ | |
| MOB-K02 | Page scroll otomatis saat keyboard muncul | P1 | ☐ | |
| MOB-K03 | Numeric keyboard untuk input angka | P2 | ☐ | |
| MOB-K04 | Email keyboard untuk input email | P2 | ☐ | |
| MOB-K05 | "Done" button menutup keyboard | P2 | ☐ | |
| MOB-K06 | Tap di luar input menutup keyboard | P2 | ☐ | |
| MOB-K07 | Form submit bisa dari keyboard (Go/Return) | P2 | ☐ | |

---

## 📐 Layout & Responsive

| ID | Test Case | Priority | Status | Notes |
|----|-----------|----------|--------|-------|
| MOB-L01 | Layout tidak pecah di 375px (iPhone SE) | P0 | ☐ | |
| MOB-L02 | Layout tidak pecah di 390px (iPhone 14) | P0 | ☐ | |
| MOB-L03 | Layout tidak pecah di 360px (Android) | P0 | ☐ | |
| MOB-L04 | Text readable (min 14px font) | P1 | ☐ | |
| MOB-L05 | Images tidak stretch/squash | P1 | ☐ | |
| MOB-L06 | Content tidak terpotong di edge | P1 | ☐ | |
| MOB-L07 | Safe area respected (notch, home indicator) | P1 | ☐ | |

---

## 🧭 Navigation

| ID | Test Case | Priority | Status | Notes |
|----|-----------|----------|--------|-------|
| MOB-N01 | Bottom navigation visible dan accessible | P0 | ☐ | |
| MOB-N02 | Header/navbar tidak menutupi content | P1 | ☐ | |
| MOB-N03 | Back button/gesture navigasi berfungsi | P0 | ☐ | |
| MOB-N04 | Hamburger menu berfungsi (jika ada) | P1 | ☐ | |
| MOB-N05 | Modal/drawer bisa di-close dengan gesture | P2 | ☐ | |
| MOB-N06 | FAB (floating button) tidak menutupi content | P2 | ☐ | |

---

## 🔄 Orientation

| ID | Test Case | Priority | Status | Notes |
|----|-----------|----------|--------|-------|
| MOB-O01 | Portrait mode layout correct | P0 | ☐ | |
| MOB-O02 | Landscape mode layout correct | P2 | ☐ | |
| MOB-O03 | Orientation change tidak break layout | P2 | ☐ | |
| MOB-O04 | State preserved saat orientation change | P2 | ☐ | |

---

## ⚡ Performance

| ID | Test Case | Priority | Status | Notes |
|----|-----------|----------|--------|-------|
| MOB-P01 | Page load < 3 detik di 4G | P1 | ☐ | |
| MOB-P02 | Animations smooth (no jank) | P1 | ☐ | |
| MOB-P03 | Scroll smooth saat banyak content | P1 | ☐ | |
| MOB-P04 | Images lazy load | P2 | ☐ | |
| MOB-P05 | No memory leak setelah navigasi | P3 | ☐ | |

---

## 📋 Quick Checklist per Page

```markdown
### Mobile UX Quick Check
| Check | Status |
|-------|--------|
| ☐ Touch targets OK (44px+) | |
| ☐ No horizontal scroll | |
| ☐ Keyboard tidak menutupi input | |
| ☐ Layout OK di 375px | |
| ☐ Navigation berfungsi | |
| ☐ Scroll smooth | |
```

---

## 🎯 Device Priority

Test di device ini dengan urutan prioritas:

| Priority | Device | Screen |
|----------|--------|--------|
| P0 | iPhone 14 Pro | 393 x 852 |
| P0 | iPhone SE | 375 x 667 |
| P0 | Samsung Galaxy S20 | 360 x 800 |
| P1 | iPhone 12/13 | 390 x 844 |
| P1 | Pixel 7 | 412 x 915 |
| P2 | iPad | 768 x 1024 |

---

*Include test IDs (MOB-XXX) di bug report untuk reference*

