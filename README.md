# Prediksi Kualitas Udara Jakarta

Aplikasi mobile Flutter untuk memantau dan memprediksi kualitas udara di Jakarta.

## Fitur

- **Dashboard**: Menampilkan nilai AQI harian dengan kategori warna (Hijau, Kuning, Merah, Ungu)
- **Grafik Polutan**: Visualisasi data polutan (PM2.5, PM10, SO2, CO, O3, NO2) dalam bentuk line chart
- **Info Stasiun**: Daftar stasiun pemantauan di Jakarta dengan status AQI

## Instalasi

1. Pastikan Flutter sudah terinstall di sistem Anda
2. Install dependencies:
   ```bash
   flutter pub get
   ```

## Menjalankan Aplikasi

### Di Browser (Web)

1. Enable web support (jika belum):
   ```bash
   flutter config --enable-web
   ```

2. Create web folder (jika belum ada):
   ```bash
   flutter create .
   ```

3. Jalankan di browser:
   ```bash
   flutter run -d chrome
   ```
   atau untuk browser default:
   ```bash
   flutter run -d web-server
   ```

### Di Emulator Android/iOS

```bash
flutter run
```

## Dependencies

- `fl_chart`: ^0.65.0 - Untuk visualisasi grafik
- `cupertino_icons`: ^1.0.2 - Icon iOS

## Struktur Project

```
lib/
  ├── main.dart          # Entry point dan navigasi
  ├── dashboard.dart     # Halaman dashboard AQI
  ├── chart.dart         # Halaman grafik polutan
  └── station.dart       # Halaman info stasiun
```

## Catatan

Aplikasi ini menggunakan data dummy untuk demonstrasi. Untuk implementasi produksi, perlu integrasi dengan API data kualitas udara yang sebenarnya.

