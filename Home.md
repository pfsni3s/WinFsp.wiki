# 🚀 WinFsp 2026 (v2.2)

**More secure. More stable. Better FUSE support.**

📦 [Download Latest Release](https://github.com/winfsp/winfsp/releases/latest)  
🌐 [Official Website](https://winfsp.dev)  
📂 [GitHub Repository](https://github.com/winfsp/winfsp)

---

### ✨ Highlights

- 🛡️ Multiple critical security vulnerabilities fixed
- 🔒 Improved overall stability and reliability
- 🐛 Several important deadlock fixes
- 🔌 Enhanced FUSE compatibility and new options
- 🖥️ Better shell integration for network file systems

---

### 🔐 Security Fixes

This release addresses multiple vulnerabilities reported by security researchers:

- CVE-2026-3006
- CVE-2026-7162
- Several additional security issues reported by independent researchers

**Strongly recommended update** for all users.

---

### 🛠️ Stability & Bug Fixes

- Fixed deadlock during cached writes under memory pressure
- Fixed deadlock in file system notification mechanism with concurrent renames
- Fixed deadlocks related to forced file system termination
- Fixed issue with `NtCreateFile` and relative opens
- Fixed mounting problems with trailing backslash
- Improved WinFsp Network Provider shell support

---

### 🔌 FUSE Improvements

- Added new option: `FlushOnCleanup`
- Added new option: `AddWriteEaAccess`
- FUSE now correctly respects the `direct_io` flag

---

### 📥 Download

| File                        | Description                  |
|----------------------------|------------------------------|
| `winfsp-2.2.xxxx.msi`       | Main installer               |
| `winfsp-tests-2.2.xxxx.zip` | Test suite                   |

➡️ [Go to Releases page](https://github.com/winfsp/winfsp/releases/latest)

---

### ⚠️ Recommendation

All users are strongly advised to update to **WinFsp 2026 (v2.2)** as soon as possible due to the security fixes included in this release.

---

**WinFsp 2026** — safer and more reliable than ever.