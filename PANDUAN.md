# SPP Kita — Panduan Pengguna

Aplikasi pencatatan pembayaran sekolah untuk bendahara/operator sekolah, madrasah, TK, dan pesantren.
Berjalan **100% offline** di komputer Anda — tidak perlu internet untuk pemakaian harian.

## Kebutuhan komputer
- Windows 10/11 64-bit, **atau** Ubuntu 22.04+ / Linux Mint / Zorin OS 64-bit, **atau** macOS.
- RAM 4 GB, layar minimal 1366×768.
- Printer biasa (A4/A5) atau printer kasir thermal 58/80 mm (opsional — kuitansi bisa disimpan sebagai PDF).

## Memasang aplikasi
| Komputer | File | Cara pasang |
|---|---|---|
| Windows | `SPPKita-Setup-x.y.z.exe` | Klik dua kali, ikuti petunjuk sampai selesai. |
| Ubuntu/Mint/Zorin | `sppkita_x.y.z_amd64.deb` | Klik dua kali → **Install**. Atau di Terminal: `sudo apt install ./sppkita_x.y.z_amd64.deb` |
| Linux (tanpa install) | `SPPKita-x.y.z-x86_64.AppImage` | Klik kanan → Properties → izinkan "dijalankan sebagai program", lalu klik dua kali. |
| macOS | `SPPKita-x.y.z.dmg` | Buka file, seret **SPP Kita** ke folder **Applications**. |

## Pertama kali dipakai
1. Pilih **Mulai Baru** (atau **Saya sudah punya data** jika pindah dari komputer lain).
2. Isi **Profil Sekolah**, **Tahun Ajaran & Kelas**, **Jenis Tagihan** (mis. SPP), lalu buat **akun Admin + PIN 6 angka**.
3. Aplikasi menampilkan **Kode Pemulihan**. **Cetak atau tulis kode ini dan simpan baik-baik.** Kode ini dipakai untuk mengganti PIN admin jika lupa, tanpa perlu menghubungi penjual.

## Pekerjaan sehari-hari
- **Terima pembayaran** (tekan **F2** di mana saja): ketik nama/NIS siswa → centang tagihan yang dibayar
  (ubah jumlahnya untuk cicilan) → **Simpan & Cetak (F9)**. Kuitansi langsung tercetak.
- **Siswa**: tambah satu per satu atau **Import dari Excel** (unduh templatenya dari aplikasi).
- **Tahun ajaran baru**: buka **Pengaturan → Tahun Ajaran → Tambah**. Daftar kelas tetap sama dan tidak perlu diinput ulang.
  - Aplikasi langsung membuka **Naik Kelas Massal**. Setiap rombel naik utuh ke kelas dengan huruf yang sama
    (7A → 8A, 7C → 8C), dan kelas tertinggi otomatis lulus.
  - Kalau kelas tujuan belum ada (misalnya angkatan ini punya 3 rombel tapi kelas 8 baru ada 2), kelasnya dibuat otomatis.
  - Klik tujuan di setiap baris untuk mengubahnya, termasuk membagi satu rombel ke beberapa kelas.
  - Pembagian bisa dirapikan nanti: di **Data Siswa**, centang siswa lalu klik **Pindah Kelas**.
  - Riwayat kelas setiap siswa per tahun ajaran terlihat di halaman detail siswa.
  - Kelas yang tidak dibuka lagi cukup **dinonaktifkan** di Kelola Kelas.
- **Tagihan**: **Buat Tagihan** setiap bulan (SPP) atau sekali per semester/tahun. Aman diklik ulang — tagihan yang sudah ada tidak dibuat dua kali.
- **Laporan**: penerimaan harian/bulanan, tunggakan per kelas & per siswa. Bisa dicetak dan disimpan ke Excel.
- **Kirim WA**: di laporan tunggakan, tombol **Kirim WA** membuka WhatsApp dengan pesan tagihan yang sudah terisi.
- **Tampilan terlalu besar/kecil?** Buka **Pengaturan → Tampilan**, atau tekan **Ctrl −** / **Ctrl =** di mana saja.
  **Ctrl 0** mengembalikan ke ukuran normal.
- **Beberapa petugas**: buat akun masing-masing di **Pengaturan → Pengguna** (Admin atau Bendahara), dengan PIN sendiri.
  Kuitansi dan Riwayat Aktivitas mencatat siapa yang menerima pembayaran.

## Keamanan data (penting!)
- Aplikasi **membuat backup otomatis** setiap hari dan saat ditutup, di komputer ini.
- Tekan **Backup Sekarang** (pojok kanan atas) dan pilih **flashdisk** atau **Google Drive/OneDrive** minimal seminggu sekali.
  Jika lupa, aplikasi akan mengingatkan dengan pita kuning di Dashboard.
- **Pindah komputer**: menu **Backup & Restore → Pindah ke Komputer Baru** berisi panduan langkah demi langkah.
- Jika data rusak (mis. listrik padam), aplikasi otomatis menawarkan pemulihan dari backup terbaru.
- **Lupa PIN admin**: di layar login klik **Lupa PIN?** lalu masukkan Kode Pemulihan.
  Kalau kertas kode pemulihan hilang, pilih **Kode pemulihan hilang**, lalu kirim **Kode Permintaan** ke penjual lewat
  WhatsApp. Penjual akan membalas dengan **Kode Reset** untuk membuat PIN baru. Penjual tidak bisa melihat data sekolah Anda.
- Data tersimpan di folder berikut dan **tidak terhapus** saat aplikasi di-update atau di-uninstall:
  - Windows: `%LOCALAPPDATA%\SPPKita`
  - Linux: `~/.local/share/sppkita`
  - macOS: `~/Library/Application Support/SPPKita`

## Update aplikasi
Jika ada versi baru, Dashboard menampilkan pemberitahuan. Komputer harus sedang tersambung internet agar pemberitahuan ini muncul.
Klik **Lihat → Unduh Update**, tutup aplikasi, lalu jalankan installer yang baru. **Tidak perlu uninstall.**
Data, lisensi, dan backup tetap aman, dan aplikasi otomatis membuat backup sebelum memperbarui data.

## Lisensi
Aplikasi bisa dicoba **14 hari** dengan maksimal **30 siswa**. Selama masa coba, kuitansi bertanda TRIAL.
Setelah masa coba habis, aplikasi hanya menampilkan halaman lisensi, tapi data tetap aman dan tetap bisa di-backup.

Untuk aktivasi, buka **Pengaturan → Aktivasi Lisensi**, kirim **Kode Perangkat** ke penjual lewat tombol WhatsApp,
lalu tempel kode lisensi yang Anda terima. Satu lisensi berlaku untuk satu komputer. Jika pindah komputer,
kirim Kode Perangkat komputer yang baru ke penjual.

## Bantuan
Menu **Bantuan** di aplikasi berisi pintasan keyboard, tanya jawab, tautan ke panduan ini, dan tombol WhatsApp penjual.
