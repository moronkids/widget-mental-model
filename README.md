# Clarity — Mental Checkpoint (Android)
Native Java / RemoteViews, tanpa library eksternal, backend, atau izin internet. Android 8+.

## Build APK
Buka folder ini di Android Studio, gunakan JDK 17, SDK 35, Gradle 8.9. Jika IDE meminta Gradle distribution, pilih 8.9. Jalankan `gradle assembleDebug` dengan Gradle 8.9 yang terpasang, atau Build > Build APK(s). Hasil: `app/build/outputs/apk/debug/app-debug.apk`.
Alternatif dari HP: unggah seluruh isi folder (termasuk `.github`) ke repository GitHub, jalankan Actions > Build Clarity APK, unduh artifact setelah build sukses dan ekstrak APK. Workflow belum dijalankan di sini.

## Instalasi
Install APK, izinkan instalasi dari sumber tersebut bila diminta. Buka Clarity dan pilih Tambahkan widget, atau tekan lama layar utama HyperOS > Widget > Clarity. Ukuran 2×3 dan 4×4 adalah target, launcher dapat menyesuaikan.

## Penggunaan
Tap lingkaran/status untuk siklus Belum (○) → Ya (✓) → Ragu (!) → Belum. Tap nama checkpoint atau ⓘ untuk membuka dialog contoh. Tap kategori untuk memilih satu dari enam skenario. Reset ↻ menghapus status tetapi bukan kategori. Kedua ukuran widget dan aplikasi berbagi status lokal yang sama. Tidak ada penulisan. Tema mengikuti resource day/night Android saat widget dirender ulang. Status adalah pemeriksaan mandiri, bukan bukti kebenaran otomatis.

## Status pengujian
XML dan struktur source diperiksa secara statis. Belum dikompilasi menjadi APK: lingkungan pembuatan tidak memiliki Android SDK maupun Gradle dan akses unduhan tidak tersedia. Belum diuji di HyperOS/POCO. Dialog contoh membuka activity kecil karena widget Android tidak mendukung tooltip web. Tidak menggunakan Jetpack Glance agar build sederhana dan tanpa dependency UI eksternal.
