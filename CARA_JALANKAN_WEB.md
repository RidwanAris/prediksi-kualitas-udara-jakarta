# Cara Menjalankan Aplikasi di Browser

## 🎯 Cara Menjalankan dari Code Editor (TANPA CMD)

### VS Code (Recommended)

1. **Install Extension Flutter:**
   - Buka VS Code
   - Tekan `Ctrl+Shift+X` untuk membuka Extensions
   - Cari dan install: **"Flutter"** (by Dart Code)
   - Restart VS Code setelah install

2. **Buka Project:**
   - File → Open Folder → Pilih folder `uasmc`

3. **Jalankan Aplikasi:**
   - Tekan `F5` atau klik tombol **Run** di bagian atas
   - Atau klik menu **Run → Start Debugging**
   - Pilih konfigurasi: **"Flutter: Run di Chrome"**

4. **Alternatif dengan Menu:**
   - Tekan `Ctrl+Shift+P` (Command Palette)
   - Ketik: `Flutter: Select Device`
   - Pilih: `Chrome` atau `Web Server`
   - Tekan `F5` untuk run

### Android Studio / IntelliJ IDEA

1. **Install Plugin Flutter:**
   - File → Settings → Plugins
   - Cari dan install: **"Flutter"** dan **"Dart"**
   - Restart IDE

2. **Buka Project:**
   - File → Open → Pilih folder `uasmc`

3. **Jalankan Aplikasi:**
   - Di bagian atas, ada dropdown device selector
   - Pilih: **Chrome (web)** atau **Web Server**
   - Klik tombol **Run** (ikon play hijau) atau tekan `Shift+F10`

### Cursor (VS Code Fork)

- Sama seperti VS Code, install extension Flutter dan tekan `F5`

---

## 📝 Langkah-langkah Manual (Dari CMD/Terminal):

### 1. Pastikan Flutter Terinstall
Pastikan Flutter sudah terinstall dan ditambahkan ke PATH sistem Anda.

### 2. Enable Web Support
Jalankan perintah berikut di terminal (PowerShell atau Command Prompt):
```bash
flutter config --enable-web
```

### 3. Buat Folder Web (jika belum ada)
Jalankan perintah:
```bash
flutter create . --platforms=web
```

Atau jika folder web sudah ada, langkah ini bisa dilewati.

### 4. Install Dependencies
```bash
flutter pub get
```

### 5. Jalankan di Browser

**Opsi 1: Chrome (Recommended)**
```bash
flutter run -d chrome
```

**Opsi 2: Browser Default**
```bash
flutter run -d web-server
```

**Opsi 3: Browser Tertentu**
```bash
flutter run -d edge
```
atau
```bash
flutter run -d web-server --web-port=8080
```

### 6. Build untuk Production (Opsional)
Jika ingin membuat build untuk deploy:
```bash
flutter build web
```
File hasil build akan ada di folder `build/web/`

## Troubleshooting

### Jika muncul error "web support not enabled"
- Pastikan sudah menjalankan: `flutter config --enable-web`
- Restart terminal setelah enable web support

### Jika folder web tidak ada
- Jalankan: `flutter create . --platforms=web`

### Jika ada masalah dengan dependencies
- Hapus folder `.dart_tool` dan `build`
- Jalankan: `flutter clean`
- Jalankan: `flutter pub get`

## Catatan
- Pastikan menggunakan Flutter versi terbaru (minimal 3.0.0)
- Browser yang didukung: Chrome, Edge, Firefox, Safari
- Untuk development, Chrome biasanya memberikan pengalaman terbaik

