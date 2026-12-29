# Tahfiz Tracker

Aplikasi web/PWA sederhana untuk mencatat progres hafalan Juz 30, jadwal, pembagian waktu, dan evaluasi.

## Cara menerbitkan gratis dengan GitHub Pages
1. Buat akun GitHub jika belum punya: https://github.com
2. Buat repository baru, misalnya `tahfiz-tracker`. Pilih **Public** dan jangan tambahkan template README.
3. Ekstrak ZIP ini. Unggah `index.html`, `manifest.json`, `sw.js`, dan `icon.svg` ke halaman utama repository (bukan folder di dalamnya).
4. Buka **Settings → Pages**.
5. Pada **Build and deployment**, pilih **Deploy from a branch**.
6. Pilih branch `main`, folder `/(root)`, lalu tekan **Save**.
7. Tunggu proses publikasi. Alamat situs akan terlihat di bagian Pages, biasanya `https://NAMA-AKUN.github.io/tahfiz-tracker/`.
8. Buka alamat itu melalui Chrome Android. Dari menu Chrome pilih **Tambahkan ke layar utama** atau **Install app** jika tersedia.

## Catatan notifikasi
- Aplikasi meminta izin notifikasi setelah tombolnya ditekan.
- Pengingat pada versi ini diperiksa ketika halaman/PWA sedang terbuka. Browser atau Android dapat menangguhkan aplikasi di latar belakang.
- Notifikasi push yang tetap terjadwal saat aplikasi benar-benar tertutup membutuhkan layanan push/backend tambahan. GitHub Pages hanya hosting statis dan tidak menyediakan server push.
- Progres disimpan di penyimpanan browser perangkat. Gunakan **Unduh cadangan** secara berkala. Menghapus data situs/browser dapat menghapus progres.

## Privasi dan batasan
Tidak ada akun, analitik, atau server database. Data hafalan tersimpan lokal pada browser perangkat ini.
