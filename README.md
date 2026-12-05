# Rifqi's Bakery Compose UI

Projek latihan antarmuka layar autentikasi aplikasi toko roti Rifqi's Bakery berbasis Kotlin dan Jetpack Compose.

## Fitur Utama
- **Layar Login Bakery:** Implementasi antarmuka Login dan Register menggunakan Jetpack Compose.
- **Compose Preview:** Pratinjau UI langsung di Android Studio via LoginScreenPreview.

## Tech Stack
- **Bahasa & Framework:** Kotlin, Jetpack Compose (Material 3)
- **Database / Backend:** Local UI State
- **Autentikasi & Tools:** AndroidX Activity Compose, Compose Preview

## Struktur Projek
```text
RifqisBakery/
├── app/src/main/java/com/example/rifqisbakery/
│   ├── MainActivity.kt
│   └── ui/theme/
└── build.gradle.kts
```

## Cara Menjalankan / Build
1. Buka folder projek menggunakan **Android Studio**.
2. Tunggu hingga proses **Gradle Sync** selesai mengunduh seluruh dependensi.
3. Pilih emulator Android atau perangkat fisik (USB Debugging aktif), lalu klik **Run (`Shift + F10`)** atau jalankan:
   ```bash
   ./gradlew assembleDebug
   ```
