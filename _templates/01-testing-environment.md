# 🖥️ Testing Environment

> **Dokumen ini berisi standar browser, device, dan resolusi yang ditest**

---

## 🌐 Desktop Browsers

Test di browser berikut dengan versi terbaru:

| Browser | Version | Priority | Notes |
|---------|---------|----------|-------|
| Chrome | Latest | P0 | Primary browser |
| Firefox | Latest | P1 | Secondary |
| Safari | Latest | P1 | macOS only |
| Edge | Latest | P2 | Windows |

### Cara Check Browser Version
1. Buka browser
2. Ketik di address bar:
   - Chrome: `chrome://version`
   - Firefox: `about:support`
   - Safari: Safari menu → About Safari
   - Edge: `edge://version`

---

## 📱 Mobile Devices

### Physical Devices (Jika tersedia)
| Device | OS | Screen Size | Priority |
|--------|-----|-------------|----------|
| iPhone 14 Pro | iOS 17 | 390 x 844 | P0 |
| iPhone 12 | iOS 16 | 390 x 844 | P1 |
| iPhone SE | iOS 16 | 375 x 667 | P1 |
| Samsung Galaxy S21 | Android 13 | 360 x 800 | P0 |
| Pixel 7 | Android 13 | 412 x 915 | P1 |

### Chrome DevTools Emulation (Recommended)
| Device | Width | Height | Use For |
|--------|-------|--------|---------|
| iPhone 14 Pro | 393px | 852px | Modern iPhone |
| iPhone SE | 375px | 667px | Small iPhone |
| iPhone 12/13 | 390px | 844px | Standard iPhone |
| Pixel 7 | 412px | 915px | Modern Android |
| Samsung Galaxy S20 | 360px | 800px | Standard Android |
| iPad | 768px | 1024px | Tablet |
| iPad Pro | 1024px | 1366px | Large Tablet |

---

## 📐 Screen Resolutions to Test

### Desktop Breakpoints
| Resolution | Name | % Users | Priority |
|------------|------|---------|----------|
| 1920 x 1080 | Full HD | ~35% | P0 |
| 1440 x 900 | Laptop L | ~20% | P1 |
| 1366 x 768 | Laptop | ~15% | P1 |
| 1280 x 720 | HD | ~10% | P2 |
| 2560 x 1440 | 2K | ~5% | P3 |

### Tablet Breakpoints
| Resolution | Device | Priority |
|------------|--------|----------|
| 768 x 1024 | iPad | P1 |
| 800 x 1280 | Android Tablet | P2 |
| 1024 x 1366 | iPad Pro | P2 |

### Mobile Breakpoints
| Resolution | Device | Priority |
|------------|--------|----------|
| 375 x 812 | iPhone X/11/12 | P0 |
| 390 x 844 | iPhone 12/13/14 | P0 |
| 360 x 800 | Android Standard | P0 |
| 393 x 852 | iPhone 14 Pro | P1 |
| 412 x 915 | Pixel 7 | P1 |
| 320 x 568 | iPhone 5/SE (old) | P3 |

---

## 🔧 Setup Chrome DevTools

### Step 1: Open DevTools
- **Windows/Linux:** `F12` atau `Ctrl + Shift + I`
- **macOS:** `Cmd + Option + I`

### Step 2: Toggle Device Mode
- Click icon 📱 di toolbar DevTools
- Atau tekan `Ctrl + Shift + M` (Win) / `Cmd + Shift + M` (Mac)

### Step 3: Select Device
```
┌─────────────────────────────────────────────┐
│ [Responsive ▼] [Dimensions: 390 x 844 ▼]   │
│                                             │
│  Pilih dari dropdown atau set custom size   │
└─────────────────────────────────────────────┘
```

### Step 4: Additional Settings
- **DPR (Device Pixel Ratio):** Set ke 2 atau 3 untuk retina
- **Touch simulation:** Enable untuk test touch events
- **Throttling:** Set ke "Slow 3G" untuk test slow network

---

## 🌐 Network Conditions to Test

| Condition | Download | Latency | Test For |
|-----------|----------|---------|----------|
| Fast 3G | 1.5 Mbps | 500ms | Mobile network |
| Slow 3G | 750 Kbps | 2000ms | Poor connection |
| Offline | 0 | - | No internet |
| No Throttling | - | - | Normal testing |

### How to Set Network Throttling
1. Open DevTools → Network tab
2. Click "No throttling" dropdown
3. Select condition (Fast 3G, Slow 3G, Offline)

---

## ✅ Environment Checklist

Sebelum mulai testing, pastikan:

### Browser Setup
- [ ] Chrome installed & updated
- [ ] Firefox installed & updated
- [ ] Safari available (macOS)
- [ ] DevTools bisa dibuka

### Mobile Emulation
- [ ] Device toolbar bisa di-toggle
- [ ] iPhone 14 Pro preset tersedia
- [ ] Samsung Galaxy preset tersedia
- [ ] Touch simulation enabled

### Network
- [ ] Bisa set network throttling
- [ ] Bisa simulate offline mode

### Account Ready
- [ ] User test account ready
- [ ] Owner test account ready
- [ ] Admin account (jika perlu)

---

## 📋 Quick Reference Card

```
╔══════════════════════════════════════════════════════════╗
║                  TESTING ENVIRONMENT                      ║
╠══════════════════════════════════════════════════════════╣
║  BROWSERS          │  MOBILE              │  DESKTOP     ║
║  ─────────────     │  ──────────────      │  ────────    ║
║  • Chrome (P0)     │  • 390x844 (P0)      │  • 1920x1080 ║
║  • Firefox (P1)    │  • 375x667 (P0)      │  • 1440x900  ║
║  • Safari (P1)     │  • 360x800 (P0)      │  • 1366x768  ║
║  • Edge (P2)       │  • 768x1024 (P1)     │  • 1280x720  ║
╠══════════════════════════════════════════════════════════╣
║  SHORTCUTS                                               ║
║  • Open DevTools: F12 / Cmd+Option+I                     ║
║  • Device Mode: Ctrl+Shift+M / Cmd+Shift+M               ║
║  • Console: Ctrl+Shift+J / Cmd+Option+J                  ║
╚══════════════════════════════════════════════════════════╝
```

---

*Next: Baca `02-bug-report-template.md` untuk cara report bug*

