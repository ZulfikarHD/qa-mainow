# 🔐 Authentication & Authorization Test Suite

> **Test cases standar untuk authentication dan authorization**  
> **Reusable di semua halaman yang memerlukan login**

---

## Usage

Include test suite ini di checklist dengan menambahkan:
```markdown
### Authentication Tests
> 📎 Apply: `_common-suites/auth-tests.md` - Section [USER/OWNER/BOTH]
```

---

## 👤 USER Authentication Tests

Untuk halaman yang diakses user/customer:

| ID | Test Case | Priority | Desktop | Mobile | Status |
|----|-----------|----------|---------|--------|--------|
| AUTH-U01 | Page public bisa diakses tanpa login | P1 | ☐ | ☐ | |
| AUTH-U02 | Action yang butuh login redirect ke login page | P0 | ☐ | ☐ | |
| AUTH-U03 | Setelah login, redirect kembali ke halaman asal | P1 | ☐ | ☐ | |
| AUTH-U04 | Session expired menampilkan prompt re-login | P1 | ☐ | ☐ | |
| AUTH-U05 | User tidak bisa akses halaman owner (403) | P0 | ☐ | ☐ | |

---

## 🏢 OWNER Authentication Tests

Untuk halaman owner/dashboard:

| ID | Test Case | Priority | Desktop | Mobile | Status |
|----|-----------|----------|---------|--------|--------|
| AUTH-O01 | Guest redirect ke `/owner/login` | P0 | ☐ | ☐ | |
| AUTH-O02 | User type 'user' mendapat 403 atau redirect | P0 | ☐ | ☐ | |
| AUTH-O03 | Owner belum verified redirect ke verification page | P1 | ☐ | ☐ | |
| AUTH-O04 | Owner belum setup venue redirect ke setup wizard | P1 | ☐ | ☐ | |
| AUTH-O05 | Owner verified + setup complete bisa akses | P0 | ☐ | ☐ | |
| AUTH-O06 | Session expired redirect ke login dengan message | P1 | ☐ | ☐ | |
| AUTH-O07 | Login dari device berbeda tidak kick session lama | P2 | ☐ | ☐ | |

---

## 🔄 Session Management Tests

| ID | Test Case | Priority | Desktop | Mobile | Status |
|----|-----------|----------|---------|--------|--------|
| AUTH-S01 | Session persist setelah browser refresh | P1 | ☐ | ☐ | |
| AUTH-S02 | Session persist setelah close & reopen browser | P2 | ☐ | ☐ | |
| AUTH-S03 | Logout clear session dan redirect ke home/login | P0 | ☐ | ☐ | |
| AUTH-S04 | Multiple tabs share session yang sama | P2 | ☐ | N/A | |
| AUTH-S05 | Session timeout setelah idle (jika ada) | P3 | ☐ | ☐ | |

---

## 🛡️ Authorization Tests

| ID | Test Case | Priority | Desktop | Mobile | Status |
|----|-----------|----------|---------|--------|--------|
| AUTH-Z01 | User tidak bisa edit data user lain | P0 | ☐ | ☐ | |
| AUTH-Z02 | Owner hanya bisa lihat data venue sendiri | P0 | ☐ | ☐ | |
| AUTH-Z03 | Direct URL access ke resource orang lain → 403 | P0 | ☐ | ☐ | |
| AUTH-Z04 | API endpoint dengan auth check berfungsi | P0 | ☐ | ☐ | |

---

## 📋 Quick Checklist

### Untuk User Pages
```
☐ AUTH-U01: Public access OK
☐ AUTH-U02: Protected action redirect
☐ AUTH-U03: Return URL after login
☐ AUTH-U04: Session expired handling
```

### Untuk Owner Pages  
```
☐ AUTH-O01: Guest redirect
☐ AUTH-O02: Wrong user type blocked
☐ AUTH-O03: Unverified owner redirect
☐ AUTH-O04: No venue redirect
☐ AUTH-O05: Valid owner can access
☐ AUTH-O06: Session expired handling
```

---

*Include test IDs (AUTH-XXX) di bug report untuk reference*

