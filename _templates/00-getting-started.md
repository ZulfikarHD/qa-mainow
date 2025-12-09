# 🎓 Getting Started - Panduan QA untuk Pemula

> **Dokumen ini menjelaskan dasar-dasar QA testing untuk pemula**

---

## 🤔 Apa itu QA Testing?

**Quality Assurance (QA) Testing** adalah proses memastikan aplikasi bekerja dengan benar sebelum digunakan oleh user.

Sebagai QA Tester, tugas kamu adalah:
1. ✅ Memastikan fitur berfungsi sesuai requirement
2. 🐛 Menemukan bug sebelum user menemukannya
3. 📝 Melaporkan masalah dengan jelas
4. ✨ Memastikan user experience yang baik

---

## 📋 Jenis Testing yang Akan Kamu Lakukan

### 1. Functional Testing
> "Apakah fitur ini berfungsi?"

**Contoh:**
- Click tombol "Login" → user berhasil login
- Isi form booking → booking tersimpan
- Click "Bayar" → redirect ke payment

### 2. UI/UX Testing  
> "Apakah tampilan dan pengalaman user baik?"

**Contoh:**
- Tombol tidak terpotong di layar kecil
- Loading tidak terlalu lama
- Error message jelas dan membantu

### 3. Cross-Browser Testing
> "Apakah berfungsi di semua browser?"

**Browser yang ditest:**
- Chrome ✅
- Firefox ✅
- Safari ✅
- Edge ✅

### 4. Responsive Testing
> "Apakah berfungsi di semua ukuran layar?"

**Device yang ditest:**
- Desktop (1920px, 1440px, 1280px)
- Tablet (768px)
- Mobile (375px, 390px, 360px)

---

## 🔄 Testing Flow (Alur Testing)

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   PREPARE   │ ──▶ │    TEST     │ ──▶ │   REPORT    │
└─────────────┘     └─────────────┘     └─────────────┘
      │                   │                   │
      ▼                   ▼                   ▼
 • Setup account     • Run test cases    • Mark status
 • Open browser      • Check results     • Log bugs
 • Read checklist    • Take screenshots  • Submit report
```

---

## 🎯 Priority Level Explained

### P0 - Critical (🔴 Merah)
**Definisi:** Aplikasi tidak bisa digunakan sama sekali

**Contoh P0 Bug:**
- Halaman blank/error 500
- Login selalu gagal
- Data hilang saat submit
- App crash

**Action:** ⛔ STOP testing, report immediately!

---

### P1 - High (🟠 Orange)
**Definisi:** Fitur utama tidak berfungsi dengan benar

**Contoh P1 Bug:**
- Booking berhasil tapi tidak tersimpan di database
- Payment redirect ke halaman salah
- Search tidak menampilkan hasil yang benar

**Action:** Report bug, lanjut test fitur lain

---

### P2 - Medium (🟡 Kuning)
**Definisi:** Fitur berfungsi tapi ada masalah UX/minor

**Contoh P2 Bug:**
- Button agak keluar di mobile
- Loading terlalu lama (>3 detik)
- Typo di text
- Animation tidak smooth

**Action:** Catat, report nanti, lanjut testing

---

### P3 - Low (🟢 Hijau)
**Definisi:** Edge case, jarang terjadi

**Contoh P3 Bug:**
- Error hanya muncul di IE11
- Bug hanya di screen size 320px
- Issue saat double-click sangat cepat

**Action:** Catat jika sempat, optional fix

---

## 📱 Cara Test Mobile di Desktop

### Menggunakan Chrome DevTools

1. **Buka Chrome** → tekan `F12` atau `Cmd+Option+I`

2. **Click icon device** (atau tekan `Cmd+Shift+M`)
   ```
   ┌─────────────────────────────────────┐
   │ 📱 ← Click icon ini                 │
   │ Elements  Console  Sources  Network │
   └─────────────────────────────────────┘
   ```

3. **Pilih device** dari dropdown:
   - iPhone 14 Pro (390 x 844)
   - iPhone SE (375 x 667)
   - Samsung Galaxy S20 (360 x 800)
   - iPad (768 x 1024)

4. **Refresh halaman** untuk apply perubahan

---

## ✍️ Cara Mengisi Checklist

### Format Table Test Case

```markdown
| # | Test Case | Desktop | Mobile | Status |
|---|-----------|---------|--------|--------|
| 1.1 | Page load tanpa error | ✅ | ✅ | Pass |
| 1.2 | Button login berfungsi | ✅ | ❌ | Fail |
| 1.3 | Form validation | ⏸️ | ⏸️ | Blocked |
```

### Cara Mengisi:

1. **Test di Desktop dulu**
   - Buka halaman
   - Jalankan test case
   - Isi kolom "Desktop" dengan ✅/❌

2. **Test di Mobile**
   - Switch ke mobile view
   - Refresh halaman
   - Jalankan test case yang sama
   - Isi kolom "Mobile" dengan ✅/❌

3. **Tentukan Status**
   - Jika Desktop ✅ DAN Mobile ✅ → Status: **Pass**
   - Jika salah satu ❌ → Status: **Fail**
   - Jika tidak bisa ditest → Status: **Blocked**

---

## 🐛 Cara Report Bug yang Baik

### Template Bug Report

```markdown
## Bug Title
[Judul singkat yang jelas]

## Severity
[ ] P0 - Critical
[ ] P1 - High  
[ ] P2 - Medium
[ ] P3 - Low

## Environment
- Browser: Chrome 120
- Device: iPhone 14 (390x844)
- OS: iOS 17

## Steps to Reproduce
1. Buka halaman /booking
2. Pilih venue "Lapangan A"
3. Pilih slot 08:00-09:00
4. Click tombol "Booking Sekarang"

## Expected Result
User redirect ke halaman checkout

## Actual Result
Halaman blank, console error "TypeError: undefined"

## Screenshot/Video
[Attach screenshot atau video]

## Additional Notes
Bug hanya terjadi di mobile, desktop berfungsi normal
```

### Tips Bug Report yang Baik:

✅ **DO:**
- Jelaskan step-by-step cara reproduce
- Sertakan screenshot/video
- Sebutkan browser & device
- Bedakan expected vs actual result

❌ **DON'T:**
- "Aplikasinya error" (terlalu vague)
- Tidak ada screenshot
- Tidak bisa di-reproduce
- Report bug yang sama berkali-kali

---

## ⏱️ Time Management

### Estimasi Waktu per Test Case

| Tipe Test | Waktu per Case |
|-----------|----------------|
| Simple check (tampilan) | 30 detik |
| Interaction (click, input) | 1-2 menit |
| Flow (multi-step) | 3-5 menit |
| Edge case | 2-3 menit |

### Recommended Flow

```
Morning (2-3 jam):
├── 09:00 - Setup & read checklist (15 min)
├── 09:15 - P0 tests (30 min)
├── 09:45 - P1 tests (1 jam)
├── 10:45 - Break ☕ (15 min)
└── 11:00 - P2 tests (1 jam)

Afternoon (2-3 jam):
├── 13:00 - Continue P2 tests (1 jam)
├── 14:00 - P3 tests (1 jam)
├── 15:00 - Write bug reports (30 min)
└── 15:30 - Submit & review (30 min)
```

---

## 🎉 Tips untuk QA Pemula

### 1. Jangan Takut Bertanya
> Kalau tidak yakin, tanya! Lebih baik tanya daripada miss bug.

### 2. Screenshot Semua Bug
> Bukti visual sangat membantu developer fix bug.

### 3. Test Seperti User Awam
> Jangan assume user tau cara pakai. Test dari perspektif pemula.

### 4. Double Check Sebelum Report
> Pastikan bug bisa di-reproduce sebelum report.

### 5. Jangan Skip Edge Cases
> Bug sering muncul di skenario yang tidak umum.

---

## 📚 Glossary (Istilah-istilah QA)

| Term | Definisi |
|------|----------|
| **Bug** | Error atau masalah dalam aplikasi |
| **Test Case** | Skenario spesifik yang ditest |
| **Reproduce** | Mengulangi langkah untuk memunculkan bug |
| **Regression** | Bug yang muncul kembali setelah di-fix |
| **Edge Case** | Skenario tidak umum/rare |
| **Happy Path** | Skenario normal yang diharapkan |
| **Negative Test** | Test dengan input/kondisi salah |
| **Blocker** | Bug yang menghalangi testing lanjutan |
| **Severity** | Tingkat keparahan bug |
| **Priority** | Urgensi fix bug |

---

## ✅ Checklist Sebelum Mulai Testing

- [ ] Sudah baca README.md
- [ ] Sudah baca panduan ini sampai selesai
- [ ] Sudah setup Chrome DevTools
- [ ] Sudah punya test account (user & owner)
- [ ] Sudah tau cara screenshot
- [ ] Sudah buka checklist pertama (`01-user/01-beranda.md`)

**Ready? Let's start testing! 🚀**

---

*Next: Buka `01-testing-environment.md` untuk setup environment*

