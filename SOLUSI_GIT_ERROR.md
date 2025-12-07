# 🔧 Solusi: Error Git di PATH

Error yang muncul:
```
'WHERE' is not recognized as an internal or external command
Error: Unable to find git in your PATH.
```

Ini berarti **Git belum terinstall** atau **tidak ada di PATH Windows**.

## ✅ Solusi 1: Install Git (RECOMMENDED)

### Download Git untuk Windows:
1. Kunjungi: https://git-scm.com/download/win
2. Download installer (akan otomatis mendeteksi 64-bit atau 32-bit)
3. Install dengan **default settings** (akan otomatis menambahkan ke PATH)
4. Restart terminal/PowerShell setelah install

### Verifikasi Install:
```bash
git --version
```

Jika muncul versi Git, berarti sudah berhasil!

---

## ✅ Solusi 2: Tambahkan Git ke PATH Manual

Jika Git sudah terinstall tapi tidak terdeteksi:

### Cari Lokasi Git:
Biasanya ada di:
- `C:\Program Files\Git\cmd\`
- `C:\Program Files (x86)\Git\cmd\`

### Tambahkan ke PATH:
1. Tekan `Windows + R`
2. Ketik: `sysdm.cpl` → Enter
3. Tab **Advanced** → Klik **Environment Variables**
4. Di **System Variables**, cari **Path** → Klik **Edit**
5. Klik **New** → Tambahkan path Git (contoh: `C:\Program Files\Git\cmd`)
6. Klik **OK** di semua dialog
7. **Restart terminal/PowerShell**

### Verifikasi:
```bash
git --version
```

---

## ✅ Solusi 3: Install Git via Chocolatey (Jika Ada)

Jika Anda punya Chocolatey:
```bash
choco install git
```

---

## ✅ Solusi 4: Install Git via Winget (Windows 10/11)

```bash
winget install --id Git.Git -e --source winget
```

---

## 🔄 Setelah Install Git:

1. **Restart Terminal/PowerShell** (penting!)
2. **Cek Flutter:**
   ```bash
   flutter --version
   ```
3. **Cek Git:**
   ```bash
   git --version
   ```

Kedua command harus berjalan tanpa error.

---

## 📋 Langkah Selanjutnya untuk Project:

Setelah Git terinstall:

1. **Install Dependencies:**
   ```bash
   cd C:\xampp\htdocs\uasmc
   flutter pub get
   ```

2. **Cek Flutter Doctor:**
   ```bash
   flutter doctor
   ```

3. **Restart VS Code** setelah semua selesai

---

## ⚠️ Catatan Penting:

- **Git wajib** untuk Flutter development
- Flutter menggunakan Git untuk:
  - Download packages dari pub.dev
  - Clone dependencies
  - Version control

- Setelah install Git, **WAJIB restart terminal** agar PATH ter-update

---

## 🎯 Quick Fix:

**Cara Tercepat:**
1. Download Git: https://git-scm.com/download/win
2. Install dengan default settings
3. Restart terminal
4. Jalankan: `flutter --version`

Selesai! ✅

