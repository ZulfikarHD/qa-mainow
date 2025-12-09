# 🐛 Bug Report Template

> **Template standar untuk melaporkan bug**

---

## Template Bug Report

Copy template ini saat menemukan bug:

```markdown
## 🐛 Bug Report

### Title
[Judul singkat dan deskriptif - max 80 karakter]

### Severity
- [ ] 🔴 P0 - Critical (App crash, tidak bisa dipakai)
- [ ] 🟠 P1 - High (Fitur utama broken)
- [ ] 🟡 P2 - Medium (Minor issue, UX problem)
- [ ] 🟢 P3 - Low (Edge case, cosmetic)

### Environment
| Field | Value |
|-------|-------|
| Browser | Chrome 120 |
| Device | Desktop / iPhone 14 (390x844) |
| OS | macOS 14 / iOS 17 / Windows 11 |
| URL | https://app.example.com/page |
| User Type | User / Owner |
| Test Account | user@test.com |

### Steps to Reproduce
1. Login sebagai [user/owner]
2. Navigasi ke [halaman]
3. [Action yang dilakukan]
4. [Action selanjutnya]
5. Observe: [Apa yang terjadi]

### Expected Result
[Apa yang seharusnya terjadi]

### Actual Result
[Apa yang sebenarnya terjadi]

### Screenshot / Video
[Attach file atau paste link]

### Console Errors (if any)
```
[Paste error dari browser console]
```

### Additional Notes
[Informasi tambahan yang relevan]

### Regression?
- [ ] Yes - Bug ini sebelumnya tidak ada
- [ ] No - Bug baru
- [ ] Unknown

### Workaround Available?
- [ ] Yes - [Jelaskan workaround]
- [ ] No
```

---

## 📝 Contoh Bug Report yang Baik

### ✅ Good Example

```markdown
## 🐛 Bug Report

### Title
[Mobile] Tombol "Booking Sekarang" terpotong di iPhone SE

### Severity
- [ ] 🔴 P0 - Critical
- [ ] 🟠 P1 - High
- [x] 🟡 P2 - Medium
- [ ] 🟢 P3 - Low

### Environment
| Field | Value |
|-------|-------|
| Browser | Chrome 120 (DevTools Emulation) |
| Device | iPhone SE (375x667) |
| OS | iOS Emulation |
| URL | https://app.mainow.com/venues/123/book |
| User Type | User |
| Test Account | user@test.com |

### Steps to Reproduce
1. Login sebagai user (user@test.com)
2. Buka venue detail page (/venues/123)
3. Pilih slot 08:00-09:00
4. Scroll ke bawah ke tombol "Booking Sekarang"
5. Observe: Tombol terpotong di sebelah kanan

### Expected Result
Tombol "Booking Sekarang" tampil penuh dengan text readable

### Actual Result
- Tombol terpotong ~20px di sebelah kanan
- Text berubah menjadi "Booking Seka..."
- Masih bisa di-click, tapi UX buruk

### Screenshot
![Bug Screenshot](./screenshots/bug-button-cut-off.png)

### Console Errors
Tidak ada console error

### Additional Notes
- Bug HANYA terjadi di iPhone SE (375px)
- iPhone 12 (390px) dan lebih besar tidak terpengaruh
- Kemungkinan karena padding/margin yang terlalu besar

### Regression?
- [ ] Yes
- [x] No - Bug baru

### Workaround Available?
- [x] Yes - User masih bisa click tombol, hanya visual issue
- [ ] No
```

---

### ❌ Bad Example

```markdown
## Bug Report

### Title
Button broken

### Severity
P2

### Steps to Reproduce
Click button

### Expected Result
Should work

### Actual Result
Doesn't work

### Screenshot
None
```

**Kenapa ini bad?**
- Title tidak spesifik
- Tidak ada environment info
- Steps tidak detail
- Tidak ada screenshot
- Tidak bisa di-reproduce

---

## 🏷️ Severity Guidelines

### 🔴 P0 - Critical
**Gunakan jika:**
- Aplikasi crash / blank page
- Data loss / corruption
- Security vulnerability
- Core flow completely broken
- Production down

**Contoh:**
- "Halaman checkout error 500"
- "Semua booking hilang dari database"
- "Login bypass tanpa password"

---

### 🟠 P1 - High
**Gunakan jika:**
- Core feature tidak berfungsi
- Blocking user dari completing task
- Data tidak tersimpan
- Payment issue

**Contoh:**
- "Booking berhasil tapi tidak masuk ke sistem"
- "Filter search tidak berfungsi"
- "User tidak bisa cancel booking"

---

### 🟡 P2 - Medium
**Gunakan jika:**
- Feature berfungsi tapi UX buruk
- Visual/layout issue
- Performance slow
- Error message tidak jelas

**Contoh:**
- "Loading lebih dari 5 detik"
- "Button terpotong di mobile"
- "Typo di halaman checkout"

---

### 🟢 P3 - Low
**Gunakan jika:**
- Cosmetic issue
- Edge case (rare scenario)
- Enhancement suggestion
- Documentation issue

**Contoh:**
- "Hover color tidak konsisten"
- "Error saat double-click sangat cepat"
- "Spacing tidak pixel-perfect"

---

## 📸 Screenshot Best Practices

### ✅ Good Screenshot
- Highlight area yang bermasalah
- Include relevant context
- Readable resolution
- Annotate jika perlu

### Tools untuk Screenshot
- **macOS:** `Cmd + Shift + 4` (area) atau `Cmd + Shift + 5` (options)
- **Windows:** `Win + Shift + S` (Snip & Sketch)
- **Chrome:** DevTools → More → Capture screenshot

### Tools untuk Annotation
- macOS Preview
- Windows Snip & Sketch
- [Skitch](https://evernote.com/products/skitch)
- [Monosnap](https://monosnap.com/)

---

## 📹 Video Recording Tips

Untuk complex bugs, video lebih baik dari screenshot:

### Tools
- **macOS:** QuickTime Player → New Screen Recording
- **Windows:** Xbox Game Bar (`Win + G`)
- **Chrome Extension:** Loom, Screencastify

### Best Practices
- Keep video < 60 seconds
- Narrate atau add captions
- Show browser URL
- Show console if relevant

---

## 📋 Bug Report Checklist

Sebelum submit bug report, pastikan:

- [ ] Title jelas dan spesifik
- [ ] Severity sudah ditentukan dengan benar
- [ ] Environment lengkap (browser, device, OS)
- [ ] Steps to reproduce bisa diikuti
- [ ] Expected vs Actual result jelas
- [ ] Screenshot/video attached
- [ ] Console errors dicek
- [ ] Sudah coba reproduce 2-3 kali

---

*Template ini digunakan di semua checklist untuk konsistensi reporting*

