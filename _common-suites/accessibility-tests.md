# ♿ Accessibility Test Suite

> **Test cases standar untuk accessibility (a11y)**  
> **Reusable di semua halaman**

---

## Usage

Include test suite ini di checklist dengan menambahkan:
```markdown
### Accessibility Tests
> 📎 Apply: `_common-suites/accessibility-tests.md`
```

---

## ⌨️ Keyboard Navigation

| ID | Test Case | Priority | Status | Notes |
|----|-----------|----------|--------|-------|
| A11Y-K01 | Semua interactive elements dapat di-Tab | P1 | ☐ | |
| A11Y-K02 | Tab order logical (top-to-bottom, left-to-right) | P1 | ☐ | |
| A11Y-K03 | Focus visible pada semua focusable elements | P0 | ☐ | |
| A11Y-K04 | Enter/Space activate buttons dan links | P1 | ☐ | |
| A11Y-K05 | Escape closes modals/dialogs | P1 | ☐ | |
| A11Y-K06 | Arrow keys untuk dropdown/menu navigation | P2 | ☐ | |
| A11Y-K07 | Skip link ke main content (jika ada) | P3 | ☐ | |

---

## 🔊 Screen Reader

| ID | Test Case | Priority | Status | Notes |
|----|-----------|----------|--------|-------|
| A11Y-SR01 | Page title descriptive | P1 | ☐ | |
| A11Y-SR02 | Heading hierarchy logical (H1 → H2 → H3) | P1 | ☐ | |
| A11Y-SR03 | Images memiliki alt text | P1 | ☐ | |
| A11Y-SR04 | Decorative images memiliki alt="" | P2 | ☐ | |
| A11Y-SR05 | Links memiliki descriptive text (bukan "click here") | P1 | ☐ | |
| A11Y-SR06 | Form inputs memiliki labels | P0 | ☐ | |
| A11Y-SR07 | Error messages announced | P1 | ☐ | |
| A11Y-SR08 | Loading states announced | P2 | ☐ | |
| A11Y-SR09 | Dynamic content updates announced | P2 | ☐ | |

---

## 🎨 Color Contrast

| ID | Test Case | Target | Status | Notes |
|----|-----------|--------|--------|-------|
| A11Y-C01 | Normal text contrast ratio | ≥ 4.5:1 | ☐ | |
| A11Y-C02 | Large text contrast ratio (18px+) | ≥ 3:1 | ☐ | |
| A11Y-C03 | UI component contrast (buttons, inputs) | ≥ 3:1 | ☐ | |
| A11Y-C04 | No information conveyed by color alone | Pass | ☐ | |
| A11Y-C05 | Error states not just red color | Pass | ☐ | |

---

## 📏 Text & Typography

| ID | Test Case | Priority | Status | Notes |
|----|-----------|----------|--------|-------|
| A11Y-T01 | Text scalable hingga 200% tanpa break | P1 | ☐ | |
| A11Y-T02 | Minimum font size 14px | P1 | ☐ | |
| A11Y-T03 | Line height adequate (1.5x minimum) | P2 | ☐ | |
| A11Y-T04 | Paragraph width max 80 characters | P3 | ☐ | |
| A11Y-T05 | No justified text (left-aligned preferred) | P3 | ☐ | |

---

## 🖱️ Pointer & Touch

| ID | Test Case | Priority | Status | Notes |
|----|-----------|----------|--------|-------|
| A11Y-P01 | Touch targets minimum 44x44px | P1 | ☐ | |
| A11Y-P02 | Click targets minimum 24x24px (desktop) | P1 | ☐ | |
| A11Y-P03 | Adequate spacing between targets | P1 | ☐ | |
| A11Y-P04 | Drag actions have alternative | P2 | ☐ | |
| A11Y-P05 | Gestures have alternative (pinch, swipe) | P2 | ☐ | |

---

## 🎥 Motion & Animation

| ID | Test Case | Priority | Status | Notes |
|----|-----------|----------|--------|-------|
| A11Y-M01 | No auto-playing content yang flash | P0 | ☐ | |
| A11Y-M02 | Animations dapat di-pause/stop | P2 | ☐ | |
| A11Y-M03 | Respects prefers-reduced-motion | P2 | ☐ | |
| A11Y-M04 | No content flashing > 3x per second | P0 | ☐ | |

---

## 📝 Forms

| ID | Test Case | Priority | Status | Notes |
|----|-----------|----------|--------|-------|
| A11Y-F01 | All inputs have associated labels | P0 | ☐ | |
| A11Y-F02 | Required fields indicated | P1 | ☐ | |
| A11Y-F03 | Error messages linked to inputs | P1 | ☐ | |
| A11Y-F04 | Error messages descriptive | P1 | ☐ | |
| A11Y-F05 | Form can be submitted via keyboard | P1 | ☐ | |
| A11Y-F06 | Autocomplete attributes present | P2 | ☐ | |

---

## 🔲 Focus Management

| ID | Test Case | Priority | Status | Notes |
|----|-----------|----------|--------|-------|
| A11Y-FM01 | Focus visible dengan outline/ring | P0 | ☐ | |
| A11Y-FM02 | Focus tidak hilang/lost | P1 | ☐ | |
| A11Y-FM03 | Modal focus trapped inside | P1 | ☐ | |
| A11Y-FM04 | Focus returns after modal close | P1 | ☐ | |
| A11Y-FM05 | Focus tidak skip hidden elements | P2 | ☐ | |

---

## 📋 ARIA Attributes

| ID | Test Case | Priority | Status | Notes |
|----|-----------|----------|--------|-------|
| A11Y-A01 | Interactive elements have roles | P1 | ☐ | |
| A11Y-A02 | aria-label untuk icon buttons | P1 | ☐ | |
| A11Y-A03 | aria-expanded untuk accordions | P2 | ☐ | |
| A11Y-A04 | aria-live untuk dynamic content | P2 | ☐ | |
| A11Y-A05 | aria-invalid untuk form errors | P2 | ☐ | |

---

## 🔍 How to Test

### Using Chrome DevTools

1. **Open DevTools** → F12
2. Go to **Lighthouse** tab
3. Check **Accessibility**
4. Click **Analyze page load**
5. Review score and issues

### Using aXe DevTools Extension

1. Install aXe DevTools extension
2. Open DevTools → aXe tab
3. Click **Analyze**
4. Review violations

### Manual Keyboard Testing

1. Unplug mouse
2. Navigate entire page using only:
   - `Tab` / `Shift+Tab` - move focus
   - `Enter` / `Space` - activate
   - `Arrow keys` - navigate menus
   - `Escape` - close dialogs

### Screen Reader Testing

**macOS VoiceOver:**
- Enable: `Cmd + F5`
- Navigate: Use VoiceOver commands

**Windows Narrator:**
- Enable: `Win + Ctrl + Enter`
- Navigate: Use Tab and arrow keys

---

## 📋 Quick Accessibility Checklist

```markdown
### Accessibility Quick Check
| Check | Status |
|-------|--------|
| ☐ Tab navigation works | |
| ☐ Focus visible | |
| ☐ Images have alt text | |
| ☐ Form labels present | |
| ☐ Color contrast OK | |
| ☐ Text scalable to 200% | |
```

---

## 🎯 Priority Guidelines

| Priority | When to Test |
|----------|--------------|
| P0 | Every page, setiap release |
| P1 | Setiap page baru, major changes |
| P2 | Periodic audits |
| P3 | Full accessibility audit |

---

## 📚 Resources

- [WCAG 2.1 Guidelines](https://www.w3.org/WAI/WCAG21/quickref/)
- [aXe DevTools](https://www.deque.com/axe/)
- [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/)

---

*Include test IDs (A11Y-XXX) di bug report untuk reference*

