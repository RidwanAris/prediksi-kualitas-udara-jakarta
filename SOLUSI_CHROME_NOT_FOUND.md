# 🔧 Solusi: "Chrome was not found"

Jika Anda mendapat error **"Chrome was not found"**, jangan khawatir! Ada beberapa solusi mudah:

## ✅ Solusi 1: Gunakan Web Server (PALING MUDAH - TIDAK PERLU CHROME)

Ini adalah solusi terbaik karena **tidak memerlukan Chrome** dan bisa menggunakan browser apapun!

### Cara Menggunakan:

1. **Dari VS Code:**
   - Tekan `F5`
   - Pilih: **"Flutter: Run di Web Server (RECOMMENDED)"**
   - Tunggu sampai muncul pesan: `Serving at http://localhost:8080`

2. **Buka Browser:**
   - Buka browser apapun (Chrome, Edge, Firefox, Opera, dll)
   - Ketik di address bar: `http://localhost:8080`
   - Aplikasi akan muncul!

### Keuntungan:
- ✅ Tidak perlu install Chrome
- ✅ Bisa menggunakan browser apapun
- ✅ Lebih fleksibel
- ✅ Port bisa diubah (default: 8080)

---

## ✅ Solusi 2: Install Chrome

Jika Anda ingin menggunakan Chrome:

1. **Download Chrome:**
   - Kunjungi: https://www.google.com/chrome/
   - Download dan install Chrome

2. **Restart VS Code:**
   - Tutup VS Code
   - Buka kembali VS Code

3. **Coba Lagi:**
   - Tekan `F5`
   - Pilih: **"Flutter: Run di Chrome"**

---

## ✅ Solusi 3: Gunakan Microsoft Edge

Jika Anda menggunakan Windows, Edge biasanya sudah terinstall:

1. **Dari VS Code:**
   - Tekan `F5`
   - Pilih: **"Flutter: Run di Edge"**
   - Aplikasi akan otomatis terbuka di Edge

---

## ✅ Solusi 4: Pilih Device Manual

1. **Buka Command Palette:**
   - Tekan `Ctrl+Shift+P`

2. **Pilih Device:**
   - Ketik: `Flutter: Select Device`
   - Pilih: `Web Server` (atau browser lain yang tersedia)

3. **Run:**
   - Tekan `F5`

---

## 📋 Daftar Device yang Tersedia

Saat menjalankan `Flutter: Select Device`, Anda akan melihat:

- **web-server** ← **Gunakan ini jika Chrome tidak ada!**
- **chrome** (jika Chrome terinstall)
- **edge** (jika Edge terinstall)
- **firefox** (jika Firefox terinstall)

---

## 🎯 Rekomendasi

**Gunakan Web Server** karena:
- ✅ Tidak perlu install browser khusus
- ✅ Bisa menggunakan browser apapun
- ✅ Lebih universal
- ✅ Port bisa dikustomisasi

**Cara Cepat:**
1. Tekan `F5`
2. Pilih: **"Flutter: Run di Web Server (RECOMMENDED)"**
3. Buka browser → `http://localhost:8080`
4. Selesai! 🎉

---

## 💡 Tips

- Jika port 8080 sudah digunakan, Flutter akan otomatis menggunakan port lain (8081, 8082, dll)
- Cek terminal di VS Code untuk melihat URL yang digunakan
- Hot reload tetap berfungsi dengan web server!

---

## ❓ Masih Error?

Jika masih ada masalah:

1. **Cek Flutter Web Support:**
   ```bash
   flutter config --enable-web
   ```

2. **Cek Device yang Tersedia:**
   ```bash
   flutter devices
   ```

3. **Bersihkan Build:**
   ```bash
   flutter clean
   flutter pub get
   ```

4. **Restart VS Code**

---

**Catatan:** Konfigurasi di `.vscode/launch.json` sudah diupdate dengan **Web Server sebagai rekomendasi utama**, jadi tidak perlu khawatir tentang Chrome lagi! 🚀

