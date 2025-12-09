# 🌙 Dark Mode Test Suite

> **Test cases standar untuk dark mode support**  
> **Reusable di semua halaman yang support dark mode**

---

## Usage

Include test suite ini di checklist dengan menambahkan:
```markdown
### Dark Mode Tests
> 📎 Apply: `_common-suites/dark-mode-tests.md`
```

---

## 🔄 Theme Toggle

| ID | Test Case | Priority | Desktop | Mobile | Status |
|----|-----------|----------|---------|--------|--------|
| DARK-01 | Toggle dark mode via system preference | P1 | ☐ | ☐ | |
| DARK-02 | Toggle dark mode via app toggle (jika ada) | P1 | ☐ | ☐ | |
| DARK-03 | Theme persist setelah page refresh | P1 | ☐ | ☐ | |
| DARK-04 | Theme persist setelah navigation | P1 | ☐ | ☐ | |
| DARK-05 | Transition smooth saat toggle | P2 | ☐ | ☐ | |

---

## 🎨 Background Colors

| ID | Element | Light Mode | Dark Mode | Desktop | Mobile |
|----|---------|------------|-----------|---------|--------|
| DARK-BG01 | Page background | bg-white/gray-50 | bg-zinc-950 | ☐ | ☐ |
| DARK-BG02 | Card background | bg-white | bg-zinc-900 | ☐ | ☐ |
| DARK-BG03 | Modal background | bg-white | bg-zinc-900 | ☐ | ☐ |
| DARK-BG04 | Sidebar background | bg-white | bg-zinc-900 | ☐ | ☐ |
| DARK-BG05 | Input background | bg-white | bg-zinc-800 | ☐ | ☐ |
| DARK-BG06 | Header/navbar | bg-white | bg-zinc-900 | ☐ | ☐ |

---

## ✏️ Text Colors

| ID | Element | Light Mode | Dark Mode | Desktop | Mobile |
|----|---------|------------|-----------|---------|--------|
| DARK-TX01 | Heading text | text-zinc-900 | text-white | ☐ | ☐ |
| DARK-TX02 | Body text | text-zinc-700 | text-zinc-300 | ☐ | ☐ |
| DARK-TX03 | Secondary text | text-zinc-500 | text-zinc-400 | ☐ | ☐ |
| DARK-TX04 | Link text | text-emerald-600 | text-emerald-400 | ☐ | ☐ |
| DARK-TX05 | Placeholder text | text-zinc-400 | text-zinc-500 | ☐ | ☐ |

---

## 🔲 Border Colors

| ID | Element | Light Mode | Dark Mode | Desktop | Mobile |
|----|---------|------------|-----------|---------|--------|
| DARK-BD01 | Card border | border-zinc-200 | border-zinc-800 | ☐ | ☐ |
| DARK-BD02 | Input border | border-zinc-300 | border-zinc-700 | ☐ | ☐ |
| DARK-BD03 | Divider | border-zinc-200 | border-zinc-800 | ☐ | ☐ |
| DARK-BD04 | Table border | border-zinc-200 | border-zinc-700 | ☐ | ☐ |

---

## 🏷️ Component Colors

| ID | Component | Check | Desktop | Mobile |
|----|-----------|-------|---------|--------|
| DARK-CP01 | Buttons primary visible | ☐ | ☐ | ☐ |
| DARK-CP02 | Buttons secondary visible | ☐ | ☐ | ☐ |
| DARK-CP03 | Status badges readable | ☐ | ☐ | ☐ |
| DARK-CP04 | Icons visible | ☐ | ☐ | ☐ |
| DARK-CP05 | Charts/graphs visible | ☐ | ☐ | ☐ |
| DARK-CP06 | Progress bars visible | ☐ | ☐ | ☐ |
| DARK-CP07 | Dropdown menus readable | ☐ | ☐ | ☐ |
| DARK-CP08 | Toast/notifications readable | ☐ | ☐ | ☐ |
| DARK-CP09 | Loading skeleton visible | ☐ | ☐ | ☐ |
| DARK-CP10 | Empty state illustrations | ☐ | ☐ | ☐ |

---

## 👁️ Contrast & Readability

| ID | Test Case | Priority | Desktop | Mobile | Status |
|----|-----------|----------|---------|--------|--------|
| DARK-C01 | Text contrast ratio ≥ 4.5:1 | P1 | ☐ | ☐ | |
| DARK-C02 | Text readable tanpa strain | P1 | ☐ | ☐ | |
| DARK-C03 | Icons distinguishable from background | P1 | ☐ | ☐ | |
| DARK-C04 | Borders visible | P1 | ☐ | ☐ | |
| DARK-C05 | Active states distinguishable | P1 | ☐ | ☐ | |
| DARK-C06 | Hover states visible | P2 | ☐ | ☐ | |
| DARK-C07 | Focus states visible | P1 | ☐ | ☐ | |

---

## 🖼️ Images & Media

| ID | Test Case | Priority | Desktop | Mobile | Status |
|----|-----------|----------|---------|--------|--------|
| DARK-I01 | Images tidak too bright di dark mode | P2 | ☐ | ☐ | |
| DARK-I02 | Logo visible di dark mode | P1 | ☐ | ☐ | |
| DARK-I03 | Avatar/thumbnails visible | P1 | ☐ | ☐ | |
| DARK-I04 | Illustrations/SVGs visible | P2 | ☐ | ☐ | |

---

## ⚠️ Status Colors

Status colors harus tetap distinguishable:

| ID | Status | Light Mode | Dark Mode | Visible? |
|----|--------|------------|-----------|----------|
| DARK-S01 | Success | emerald-500 | emerald-400 | ☐ |
| DARK-S02 | Error | red-500 | red-400 | ☐ |
| DARK-S03 | Warning | amber-500 | amber-400 | ☐ |
| DARK-S04 | Info | blue-500 | blue-400 | ☐ |
| DARK-S05 | Pending | yellow-500 | yellow-400 | ☐ |

---

## 📋 Quick Dark Mode Checklist

```markdown
### Dark Mode Quick Check
| Check | Status |
|-------|--------|
| ☐ Toggle works | |
| ☐ Page background dark | |
| ☐ Cards background dark | |
| ☐ Text readable | |
| ☐ Borders visible | |
| ☐ Icons visible | |
| ☐ Status colors distinguishable | |
```

---

## 🔍 How to Test

### Test System Dark Mode

**macOS:**
1. System Preferences → Appearance
2. Select "Dark"
3. Refresh browser

**Windows:**
1. Settings → Personalization → Colors
2. Choose "Dark"
3. Refresh browser

**Chrome DevTools (Force):**
1. Open DevTools → More tools → Rendering
2. Find "Emulate CSS media feature prefers-color-scheme"
3. Select "prefers-color-scheme: dark"

---

## 🚨 Common Dark Mode Issues

| Issue | Symptom | Fix |
|-------|---------|-----|
| White flash | Brief white before dark loads | Add dark class to HTML early |
| Hardcoded colors | Element stays light | Use dark: variant classes |
| Low contrast | Text hard to read | Increase text brightness |
| Missing borders | Elements blend together | Add border-zinc-700/800 |
| Bright images | Images too intense | Add slight opacity or filter |

---

*Include test IDs (DARK-XXX) di bug report untuk reference*

