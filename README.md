# Laman PdP Individu Guru — Android wrapper

Projek ini membungkus fail HTML asal sebagai aplikasi Android menggunakan WebView. Kandungan HTML dan imej terbenam diletakkan secara setempat di `app/src/main/assets/index.html`. Pautan Google Drive dibuka menggunakan aplikasi/pelayar Android.

## Membina APK

APK belum dibina dalam persekitaran ini kerana Android SDK, Android build-tools dan Gradle tidak tersedia. Projek ini disediakan untuk binaan automatik melalui GitHub Actions.

1. Cipta repositori GitHub baharu dan muat naik semua kandungan folder ini.
2. Buka tab **Actions** pada repositori.
3. Pilih workflow **Build Android APK** dan tekan **Run workflow** (atau push ke branch `main`).
4. Apabila selesai, buka run tersebut dan muat turun artifact **Laman-PdP-Cikgu-Adlen-APK**.
5. Ekstrak ZIP artifact. Fail `app-debug.apk` ialah APK debug yang telah ditandatangani secara automatik oleh Android Gradle Plugin dan boleh dipasang pada Android.

## Nota tandatangan

APK debug sesuai untuk pemasangan/pengujian dan perkongsian terhad. Untuk penerbitan rasmi atau kemas kini jangka panjang, bina `release` APK menggunakan keystore peribadi yang disimpan sebagai GitHub Secrets. Jangan kongsi fail keystore atau kata laluannya.

## Tetapan aplikasi

- Nama: Laman PdP Cikgu Adlen
- Package: `my.edu.smka.sharifahrodziah.pdpadlen`
- Minimum Android: Android 6.0 (API 23)
- Web content: WebView setempat, tidak memerlukan hosting untuk halaman utama
