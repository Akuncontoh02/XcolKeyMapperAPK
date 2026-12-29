# Xcol KeyMapper Pro (APK Project)

Proyek Android Kotlin/Gradle yang sudah siap langsung memaketkan **`xcol_mapper-release.aar`** kamu menjadi aplikasi APK KeyMapper Gamepad untuk Android 8.0 – Android 15 (dioptimalkan untuk layar ~6.8" 20:9 dan gamepad **JK02N** / HID / X-Input).

## Isi Penting AAR yang Terdeteksi
Hasil inspeksi `xcol_mapper-release.aar`:
- **Package**: `com.xcol.mapper`
- **minSdkVersion**: `26` (Android 8.0) · **Java**: `17`
- **Service**: `com.xcol.mapper.XcolAccessibilityService` (`canPerformGestures="true"`)
- **Bridge Singleton**: `com.xcol.mapper.GodotKeyMapperBridge.INSTANCE`
  - `isServiceActive(): Boolean`
  - `dispatchTap(x: Float, y: Float): Boolean`
  - `dispatchSwipe(x1: Float, y1: Float, x2: Float, y2: Float, durationMs: Long): Boolean`

> **Catatan Teknis Penting:**
> `GodotKeyMapperBridge` di dalam AAR kamu saat ini **tidak** mewarisi `GodotPlugin` v2, sehingga lebih cocok langsung dipakai di proyek APK Android Native ini (bukan ditaruh sebagai singleton Godot `Engine.has_singleton(...)`). Selain itu, untuk menangkap tombol gamepad **saat berada di dalam game lain** di latar belakang, pastikan nanti saat rebuild AAR kamu menambahkan `override fun onKeyEvent(event: KeyEvent): Boolean` dan `android:canRequestFilterKeyEvents="true"` pada `accessibility_service_config.xml`.

## Cara Build APK Tanpa Boros Kuota (via GitHub Actions)
1. Ekstrak file `XcolKeyMapper_APK_Project.zip`.
2. Buat repository baru di GitHub (mis. `XcolKeyMapper`), lalu upload semua isi folder proyek ini (termasuk folder `.github/workflows/build_apk.yml` dan `app/libs/xcol_mapper-release.aar`).
3. Buka tab **Actions** → pilih **Build Xcol KeyMapper APK** → klik **Run workflow**.
4. Tunggu ~2–3 menit sampai hijau, lalu download artifact **`XcolKeyMapper-debug-apk`**.
5. Ekstrak dan install `app-debug.apk` di HP kamu.

## Fitur Utama
- **Status Izin Otomatis**: Cek live `GodotKeyMapperBridge.INSTANCE.isServiceActive()` + tombol cepat ke Pengaturan Aksesibilitas & Izin Overlay.
- **Tombol Tes Tap**: Memastikan AAR langsung menyuntikkan sentuhan nyata di tengah layar.
- **Monitor Input JK02N / HID / X-Input**: Menampilkan nama gamepad, VID/PID, tombol ditekan, dan sumbu analog kiri/kanan.
- **Overlay Mengambang**: Toolbar mini (`EDIT`, `HIDE`, `+BTN`, `α`, `✕`), drag-and-drop tombol, **R3 Smart Cursor** (tetap 100% terlihat walau `HIDE`/opasitas diturunkan), mode `NORMAL`/`TOGGLE`/`TURBO`, dan pemilih warna visual tanpa hex.
- **Profil Unlimited**: Bawaan **FPS Pro (R3 Smart Cursor)**, **BUSSID / Driving**, dan **MOBA / Action**, bisa tambah, duplikat, dan hapus.
