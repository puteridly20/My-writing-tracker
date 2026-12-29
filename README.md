# My Writing Tracker v1

Versi awal local-first untuk iPhone dan laptop.

## Fitur
- Dashboard, Idea Bank, My Articles, Planner, AI Studio, Analytics
- Data disimpan di browser perangkat menggunakan localStorage pada prototype awal
- Backup JSON dan restore
- Timer fokus 30 menit
- AI Studio menyiapkan prompt dan membuka ChatGPT melalui tautan

## Catatan penting
1. Data tidak otomatis tersinkron antara iPhone dan laptop.
2. Jangan menghapus data situs/browser sebelum membuat backup.
3. Tautan ChatGPT dapat meminta login. Ketersediaan pengisian prompt otomatis bergantung pada browser/aplikasi.
4. AI Studio memakai ChatGPT, bukan API. Tidak ada biaya API dari aplikasi ini.
5. PWA/service worker aktif setelah file di-host melalui HTTPS. Membuka file HTML langsung tidak mengaktifkan instalasi PWA.
6. Versi ini adalah MVP awal. Sebelum penggunaan jangka panjang, disarankan meningkatkan penyimpanan draft menjadi IndexedDB, autosave per perubahan, dan pengujian restore.

## Cara mencoba
Buka index.html di browser untuk uji awal. Untuk memasang sebagai PWA di iPhone, host folder ini di layanan HTTPS, buka URL di Safari, lalu pilih Share > Add to Home Screen.
