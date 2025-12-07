# 🚀 Cara Menjalankan dari Code Editor (Tanpa CMD)

## VS Code (Paling Mudah)

### Setup Awal (Hanya Sekali)

1. **Install Extension Flutter:**
   - Buka VS Code
   - Tekan `Ctrl+Shift+X` (atau klik ikon Extensions di sidebar kiri)
   - Cari: **"Flutter"** (by Dart Code)
   - Klik **Install**
   - Restart VS Code

2. **Buka Project:**
   - File → Open Folder
   - Pilih folder `uasmc`

### Menjalankan Aplikasi

**Cara 1: Menggunakan F5 (Paling Cepat)**
- Tekan `F5` pada keyboard
- Pilih konfigurasi: **"Flutter: Run di Web Server (RECOMMENDED)"**
- Aplikasi akan berjalan di web server
- Buka browser dan akses: `http://localhost:8080`

**Cara 2: Menggunakan Menu Run**
- Klik menu **Run** di bagian atas
- Pilih **Start Debugging** (atau tekan `F5`)
- Pilih device: **Chrome**

**Cara 3: Menggunakan Command Palette**
- Tekan `Ctrl+Shift+P`
- Ketik: `Flutter: Select Device`
- Pilih: `Chrome` atau `Web Server`
- Tekan `F5` untuk run

**Cara 4: Menggunakan Toolbar**
- Di bagian bawah VS Code, ada status bar
- Klik pada device selector (biasanya menampilkan "No Device")
- Pilih: `Chrome` atau `Web Server`
- Tekan `F5` atau klik tombol play

### Hot Reload (Update Tanpa Restart)

- Setelah aplikasi running, edit file Dart
- Tekan `Ctrl+S` untuk save
- Aplikasi akan otomatis update (hot reload)
- Atau tekan `r` di terminal untuk manual reload

### Stop Aplikasi

- Tekan `Shift+F5` (Stop Debugging)
- Atau klik tombol stop di toolbar

---

## Android Studio / IntelliJ IDEA

### Setup Awal

1. **Install Plugin:**
   - File → Settings (atau `Ctrl+Alt+S`)
   - Plugins → Marketplace
   - Cari: **"Flutter"** dan **"Dart"**
   - Install keduanya
   - Restart IDE

2. **Buka Project:**
   - File → Open
   - Pilih folder `uasmc`
   - Tunggu indexing selesai

### Menjalankan Aplikasi

1. **Pilih Device:**
   - Di toolbar atas, ada dropdown device selector
   - Klik dropdown tersebut
   - Pilih: **Chrome (web)** atau **Web Server**

2. **Run:**
   - Klik tombol **Run** (ikon play hijau) di toolbar
   - Atau tekan `Shift+F10`
   - Aplikasi akan terbuka di browser

### Hot Reload

- Setelah running, edit file
- Tekan `Ctrl+S` untuk save
- Atau klik tombol **Hot Reload** (ikon petir) di toolbar

---

## Cursor (VS Code Fork)

- Sama persis dengan VS Code
- Install extension Flutter
- Tekan `F5` untuk run

---

## Troubleshooting

### VS Code: Extension Flutter tidak muncul
- Pastikan VS Code versi terbaru
- Cek koneksi internet
- Coba install manual dari: https://marketplace.visualstudio.com/items?itemName=Dart-Code.flutter

### VS Code: "No device selected"
- Tekan `Ctrl+Shift+P`
- Ketik: `Flutter: Select Device`
- Pilih: `Web Server` (tidak perlu Chrome)

### Error: "Chrome was not found"
**Solusi 1: Gunakan Web Server (Paling Mudah)**
- Tekan `F5`
- Pilih: **"Flutter: Run di Web Server (RECOMMENDED)"**
- Buka browser dan akses: `http://localhost:8080`
- Bisa menggunakan browser apapun (Chrome, Edge, Firefox, dll)

**Solusi 2: Install Chrome**
- Download Chrome dari: https://www.google.com/chrome/
- Install Chrome
- Restart VS Code
- Coba lagi dengan konfigurasi Chrome

**Solusi 3: Gunakan Edge**
- Tekan `F5`
- Pilih: **"Flutter: Run di Edge"**
- Aplikasi akan terbuka di Microsoft Edge

### Android Studio: Device tidak muncul
- File → Invalidate Caches → Invalidate and Restart
- Pastikan Flutter SDK path sudah benar di Settings

### Error: "web support not enabled"
- Buka terminal di VS Code (`Ctrl+`` atau View → Terminal)
- Jalankan: `flutter config --enable-web`
- Restart editor

---

## Tips

✅ **Gunakan VS Code** - Paling ringan dan cepat untuk Flutter web development

✅ **Hot Reload** - Edit kode, save, langsung lihat perubahan tanpa restart

✅ **Debug Mode** - Set breakpoint dengan klik di margin kiri, tekan `F5` untuk debug

✅ **Multiple Configurations** - File `.vscode/launch.json` sudah dikonfigurasi untuk berbagai browser

---

## Konfigurasi yang Tersedia

Di file `.vscode/launch.json` sudah ada 4 konfigurasi:
1. **Flutter: Run di Chrome** - Run di Chrome browser
2. **Flutter: Run di Web Server** - Run di web server (bisa akses dari browser manapun)
3. **Flutter: Run di Edge** - Run di Microsoft Edge
4. **Flutter: Run (Default Device)** - Run di device default

Pilih salah satu saat menekan `F5`!

