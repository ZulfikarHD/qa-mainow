# 🖥️ Desktop UX Test Suite

> **Test cases standar untuk desktop user experience**  
> **Reusable di semua halaman**

---

## Usage

Include test suite ini di checklist dengan menambahkan:
```markdown
### Desktop UX Tests
> 📎 Apply: `_common-suites/desktop-ux-tests.md`
```

---

## 🖱️ Mouse Interactions

| ID | Test Case | Priority | Status | Notes |
|----|-----------|----------|--------|-------|
| DSK-M01 | Hover states pada semua interactive elements | P1 | ☐ | |
| DSK-M02 | Cursor berubah sesuai context (pointer, text, etc) | P2 | ☐ | |
| DSK-M03 | Click feedback visible | P2 | ☐ | |
| DSK-M04 | Double-click tidak create duplicate action | P1 | ☐ | |
| DSK-M05 | Right-click tidak break functionality | P3 | ☐ | |
| DSK-M06 | Mouse wheel scroll smooth | P1 | ☐ | |
| DSK-M07 | Drag & drop berfungsi (jika ada) | P2 | ☐ | |

---

## ⌨️ Keyboard Navigation

| ID | Test Case | Priority | Status | Notes |
|----|-----------|----------|--------|-------|
| DSK-K01 | Tab navigation berfungsi (logical order) | P1 | ☐ | |
| DSK-K02 | Shift+Tab reverse navigation | P2 | ☐ | |
| DSK-K03 | Enter key triggers action pada focused element | P1 | ☐ | |
| DSK-K04 | Escape key closes modals/dropdowns | P1 | ☐ | |
| DSK-K05 | Arrow keys untuk navigation (dropdown, etc) | P2 | ☐ | |
| DSK-K06 | Space key untuk checkbox/toggle | P2 | ☐ | |
| DSK-K07 | Focus ring visible pada semua focusable elements | P1 | ☐ | |
| DSK-K08 | Focus trapped di modal saat terbuka | P2 | ☐ | |

---

## 🔍 Browser Features

| ID | Test Case | Priority | Status | Notes |
|----|-----------|----------|--------|-------|
| DSK-B01 | Browser back button berfungsi dengan benar | P0 | ☐ | |
| DSK-B02 | Browser forward button berfungsi | P1 | ☐ | |
| DSK-B03 | Browser refresh tidak duplicate action | P1 | ☐ | |
| DSK-B04 | URL bookmarkable dan shareable | P2 | ☐ | |
| DSK-B05 | Deep link ke halaman spesifik berfungsi | P1 | ☐ | |
| DSK-B06 | Multiple tabs tidak conflict | P2 | ☐ | |
| DSK-B07 | Ctrl+F (find) tidak blocked | P3 | ☐ | |

---

## 📐 Window Resizing

| ID | Test Case | Priority | Status | Notes |
|----|-----------|----------|--------|-------|
| DSK-W01 | Layout responsive saat window di-resize | P1 | ☐ | |
| DSK-W02 | Content reflows correctly | P1 | ☐ | |
| DSK-W03 | No content cut-off di edge sizes | P1 | ☐ | |
| DSK-W04 | Minimum supported width (1024px) berfungsi | P1 | ☐ | |
| DSK-W05 | Maximum width constraint applied | P2 | ☐ | |
| DSK-W06 | Zoom 100%, 125%, 150% layout OK | P2 | ☐ | |

---

## 📏 Layout & Spacing

| ID | Test Case | Priority | Status | Notes |
|----|-----------|----------|--------|-------|
| DSK-L01 | Layout correct di 1920x1080 | P0 | ☐ | |
| DSK-L02 | Layout correct di 1440x900 | P1 | ☐ | |
| DSK-L03 | Layout correct di 1366x768 | P1 | ☐ | |
| DSK-L04 | Layout correct di 1280x720 | P2 | ☐ | |
| DSK-L05 | Sidebar visible dan navigable | P1 | ☐ | |
| DSK-L06 | Content area proper padding | P2 | ☐ | |
| DSK-L07 | Grid/columns aligned properly | P2 | ☐ | |

---

## 🎨 Visual Feedback

| ID | Test Case | Priority | Status | Notes |
|----|-----------|----------|--------|-------|
| DSK-V01 | Hover state jelas (color/shadow change) | P1 | ☐ | |
| DSK-V02 | Active/pressed state visible | P2 | ☐ | |
| DSK-V03 | Disabled state jelas (grayed out) | P1 | ☐ | |
| DSK-V04 | Loading state visible | P1 | ☐ | |
| DSK-V05 | Success/error feedback visible | P1 | ☐ | |
| DSK-V06 | Tooltips muncul saat hover (jika ada) | P2 | ☐ | |

---

## 📋 Forms

| ID | Test Case | Priority | Status | Notes |
|----|-----------|----------|--------|-------|
| DSK-F01 | Form fields dapat di-tab | P1 | ☐ | |
| DSK-F02 | Labels clickable untuk focus input | P2 | ☐ | |
| DSK-F03 | Autocomplete berfungsi di browser | P2 | ☐ | |
| DSK-F04 | Password manager compatible | P2 | ☐ | |
| DSK-F05 | Form validation inline | P1 | ☐ | |
| DSK-F06 | Error focus ke field yang error | P2 | ☐ | |

---

## 📋 Quick Checklist per Page

```markdown
### Desktop UX Quick Check
| Check | Status |
|-------|--------|
| ☐ Hover states work | |
| ☐ Tab navigation logical | |
| ☐ Back button works | |
| ☐ Layout OK di 1920px | |
| ☐ Layout OK di 1280px | |
| ☐ Focus visible | |
```

---

## 🎯 Resolution Priority

Test di resolusi ini dengan urutan prioritas:

| Priority | Resolution | Common Use |
|----------|------------|------------|
| P0 | 1920 x 1080 | Full HD Monitor |
| P1 | 1440 x 900 | Laptop 15" |
| P1 | 1366 x 768 | Laptop 14" |
| P2 | 1280 x 720 | Laptop Small |
| P3 | 2560 x 1440 | 2K Monitor |

---

## 🌐 Browser Priority

| Priority | Browser | Notes |
|----------|---------|-------|
| P0 | Chrome | Primary, test first |
| P1 | Firefox | Secondary |
| P1 | Safari | macOS users |
| P2 | Edge | Windows users |

---

*Include test IDs (DSK-XXX) di bug report untuk reference*

