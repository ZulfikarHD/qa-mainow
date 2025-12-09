# ⚡ Performance Test Suite

> **Test cases standar untuk performance testing**  
> **Reusable di semua halaman**

---

## Usage

Include test suite ini di checklist dengan menambahkan:
```markdown
### Performance Tests
> 📎 Apply: `_common-suites/performance-tests.md`
```

---

## 📊 Core Web Vitals

Target metrics berdasarkan Google standards:

| ID | Metric | Target | Good | Needs Work | Poor |
|----|--------|--------|------|------------|------|
| PERF-01 | LCP (Largest Contentful Paint) | < 2.5s | ≤ 2.5s | 2.5-4s | > 4s |
| PERF-02 | FID (First Input Delay) | < 100ms | ≤ 100ms | 100-300ms | > 300ms |
| PERF-03 | CLS (Cumulative Layout Shift) | < 0.1 | ≤ 0.1 | 0.1-0.25 | > 0.25 |
| PERF-04 | FCP (First Contentful Paint) | < 1.8s | ≤ 1.8s | 1.8-3s | > 3s |
| PERF-05 | TTI (Time to Interactive) | < 3.8s | ≤ 3.8s | 3.8-7.3s | > 7.3s |

---

## ⏱️ Page Load Tests

| ID | Test Case | Target | Desktop | Mobile | Actual | Status |
|----|-----------|--------|---------|--------|--------|--------|
| PERF-L01 | Initial page load (first visit) | < 3s | ☐ | ☐ | ___s | |
| PERF-L02 | Cached page load (repeat visit) | < 1.5s | ☐ | ☐ | ___s | |
| PERF-L03 | Navigation between pages | < 1s | ☐ | ☐ | ___s | |
| PERF-L04 | Page load di slow 3G | < 8s | ☐ | ☐ | ___s | |
| PERF-L05 | No loading spinner hang | Pass/Fail | ☐ | ☐ | | |

---

## 🎬 Animation Performance

| ID | Test Case | Priority | Desktop | Mobile | Status |
|----|-----------|----------|---------|--------|--------|
| PERF-A01 | Page transition animations smooth (60fps) | P1 | ☐ | ☐ | |
| PERF-A02 | Spring animations tidak laggy | P1 | ☐ | ☐ | |
| PERF-A03 | Scroll tidak stuttering | P1 | ☐ | ☐ | |
| PERF-A04 | Modal open/close smooth | P2 | ☐ | ☐ | |
| PERF-A05 | Staggered list animations smooth | P2 | ☐ | ☐ | |
| PERF-A06 | Hover transitions smooth | P2 | ☐ | ☐ | |
| PERF-A07 | Chart animations smooth | P2 | ☐ | ☐ | |

---

## 🔄 Data Loading

| ID | Test Case | Priority | Desktop | Mobile | Status |
|----|-----------|----------|---------|--------|--------|
| PERF-D01 | Skeleton loader tampil saat data loading | P1 | ☐ | ☐ | |
| PERF-D02 | Deferred props load progressively | P2 | ☐ | ☐ | |
| PERF-D03 | API response time < 500ms | P1 | ☐ | ☐ | |
| PERF-D04 | Polling tidak drain battery/resources | P2 | ☐ | ☐ | |
| PERF-D05 | Infinite scroll load smooth | P2 | ☐ | ☐ | |
| PERF-D06 | Debounced search tidak spam request | P1 | ☐ | ☐ | |

---

## 📦 Resource Loading

| ID | Test Case | Priority | Desktop | Mobile | Status |
|----|-----------|----------|---------|--------|--------|
| PERF-R01 | Images lazy loaded | P1 | ☐ | ☐ | |
| PERF-R02 | No render-blocking resources | P1 | ☐ | ☐ | |
| PERF-R03 | Assets properly cached (check network tab) | P2 | ☐ | ☐ | |
| PERF-R04 | Bundle size reasonable (< 500KB gzipped) | P2 | ☐ | ☐ | |
| PERF-R05 | Fonts load tidak cause layout shift | P2 | ☐ | ☐ | |

---

## 🧠 Memory & CPU

| ID | Test Case | Priority | Desktop | Mobile | Status |
|----|-----------|----------|---------|--------|--------|
| PERF-M01 | No memory leak setelah navigasi berulang | P2 | ☐ | ☐ | |
| PERF-M02 | Memory usage stable saat idle | P2 | ☐ | ☐ | |
| PERF-M03 | CPU tidak spike saat idle | P2 | ☐ | ☐ | |
| PERF-M04 | Scroll tidak cause memory increase | P3 | ☐ | ☐ | |

---

## 🌐 Network Conditions

Test di berbagai kondisi network:

| ID | Condition | Speed | Latency | Test Result |
|----|-----------|-------|---------|-------------|
| PERF-N01 | No throttling | Full | Low | ☐ |
| PERF-N02 | Fast 3G | 1.5 Mbps | 500ms | ☐ |
| PERF-N03 | Slow 3G | 750 Kbps | 2000ms | ☐ |
| PERF-N04 | Offline | 0 | - | ☐ |

---

## 📏 How to Measure

### Using Chrome DevTools

1. **Open DevTools** → Press F12
2. **Go to Performance tab**
3. **Click Record** (⏺️)
4. **Perform action** (page load, scroll, etc)
5. **Stop recording**
6. **Analyze results**

### Using Lighthouse

1. **Open DevTools** → Press F12
2. **Go to Lighthouse tab**
3. **Select categories:** Performance, Accessibility, etc
4. **Click "Analyze page load"**
5. **Review scores and recommendations**

### Key Metrics to Check

```
┌─────────────────────────────────────────────┐
│ DevTools > Performance Tab                  │
├─────────────────────────────────────────────┤
│ FCP: ____ms  │  LCP: ____ms  │  CLS: ____  │
│ TTI: ____ms  │  TBT: ____ms  │             │
└─────────────────────────────────────────────┘
```

---

## 📋 Quick Performance Checklist

```markdown
### Performance Quick Check
| Metric | Target | Actual | Pass? |
|--------|--------|--------|-------|
| Page Load | < 3s | ___s | ☐ |
| LCP | < 2.5s | ___s | ☐ |
| CLS | < 0.1 | ___ | ☐ |
| Animations | 60fps | ___fps | ☐ |
| API Response | < 500ms | ___ms | ☐ |
```

---

## 🚨 Common Performance Issues

| Issue | Symptom | How to Check |
|-------|---------|--------------|
| Large images | Slow load | Network tab → sort by size |
| Too many requests | Slow load | Network tab → count requests |
| Unoptimized JS | Slow TTI | Performance tab → main thread |
| Layout shift | CLS > 0.1 | Lighthouse → CLS score |
| Memory leak | Tab becomes slow | Memory tab → heap snapshots |

---

*Include test IDs (PERF-XXX) di bug report untuk reference*

