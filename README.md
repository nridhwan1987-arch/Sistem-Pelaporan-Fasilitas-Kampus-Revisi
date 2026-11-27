# SiLapor Kampus

Sistem informasi pelaporan dan pemeliharaan fasilitas kampus yang cepat, transparan, dan mudah digunakan. Mahasiswa atau staf masuk dengan NIM/NIP, melaporkan kerusakan fasilitas lewat formulir singkat, lalu memantau tindak lanjutnya memakai nomor tiket.

Proyek akhir mata kuliah Pemrograman Web (Interaksi Manusia dan Komputer).

Dibuat oleh: nridhwan1987-arch

Demo: https://nridhwan1987-arch.github.io/Sistem-Pelaporan-Fasilitas-Kampus-Revisi/

## Fitur

### Untuk pelapor

- **Login pelapor** dengan NIM atau NIP (angka, 6 sampai 20 digit). Formulir laporan hanya tampil setelah login, dan kolom NIM/NIP terisi otomatis serta terkunci.
- **Buat laporan** dalam 4 bagian: identitas pelapor, lokasi kerusakan, kategori fasilitas, dan rincian kerusakan (deskripsi 15 sampai 500 karakter, foto bukti opsional).
- **Validasi formulir**: nama minimal 3 huruf, kontak berupa email atau nomor WhatsApp yang valid, serta pesan galat yang jelas pada setiap kolom.
- **Nomor tiket otomatis** (format `TIKET-2026-090`) muncul di jendela konfirmasi setelah laporan terkirim, lengkap dengan tombol **Salin nomor tiket** dan tombol **Lacak sekarang**.
- **Cek status laporan**: lacak progres penanganan dengan nomor tiket. Hasilnya berisi foto, kategori, lokasi, deskripsi, linimasa progres, dan foto setelah diperbaiki (jika ada).
- **Daftar laporan terbuka** dengan filter tanggal (semua, hari ini, 7 hari, 30 hari), status, dan kategori sebagai bentuk transparansi. Setiap kartu bisa diklik untuk membuka halaman pelacakan.
- **Beranda** dengan alur pelaporan 3 langkah, ringkasan jumlah laporan per status, dan 6 laporan terbaru.
- **Upload foto dengan kontrol penuh**: ada pratinjau, nama dan ukuran file, serta tombol **Hapus foto** jika salah pilih.

### Untuk petugas sarpras (admin)

- Login admin dan dashboard dengan kartu ringkasan (total, menunggu verifikasi, sedang diperbaiki, selesai diperbaiki).
- Tabel laporan dengan pencarian (tiket, nama, atau lokasi) dan filter status serta gedung.
- **Detail** laporan: foto, data pelapor dan kontak, serta linimasa progres.
- **Update** status: pilih status baru, isi catatan tindak lanjut (wajib), dan unggah foto setelah diperbaiki (opsional). Jika status diubah menjadi Selesai tanpa foto, sistem memakai gambar ilustrasi.
- **Hapus** laporan dengan dialog konfirmasi, dan **Reset data contoh** untuk mengembalikan data awal.

### Status laporan

| Status | Langkah di linimasa |
|---|---|
| Menunggu Verifikasi | Laporan diterima |
| Sedang Diperbaiki | Diverifikasi dan diproses petugas |
| Selesai Diperbaiki | Perbaikan selesai |

### Aksesibilitas

- Tombol aksesibilitas melayang di pojok kiri bawah layar (bisa ditutup dengan tombol Esc atau klik di luar panel).
- Ukuran teks **A, A+, A++** dan mode **kontras tinggi**. Pilihan ini disimpan di `localStorage` sehingga tetap berlaku saat halaman dibuka kembali.
- Tautan "Lewati ke konten utama", label ARIA, `aria-live` pada hasil pencarian, dan navigasi keyboard (kartu laporan bisa dibuka dengan Enter).
- Menghormati preferensi `prefers-reduced-motion`.
- Gaya cetak: navigasi, tombol, dan footer disembunyikan saat halaman dicetak.

## Daftar gedung

Formulir dan filter dashboard memakai lokasi berikut:

- Gedung A
- Gedung F
- Gedung G
- Gedung RV
- Perpustakaan
- Lab Komputer

Daftar ini bisa diubah di `script.js` pada konstanta `GEDUNG`. Kalau data contoh juga ikut diubah, naikkan nilai `STORAGE_KEY` (saat ini `silapor-data-v3`, ganti misalnya menjadi `silapor-data-v4`) supaya data lama di browser tergantikan.

## Kategori fasilitas

AC & Pendingin, Proyektor & Audio, Kelistrikan & Lampu, Meja & Kursi, Toilet & Air, Jaringan Wi-Fi, dan Lainnya (dengan isian jenis fasilitas sendiri yang wajib diisi). Daftar ini ada di konstanta `KATEGORI` pada `script.js`.

## Teknologi

- HTML5
- CSS3
- JavaScript (vanilla, tanpa framework)
- Bootstrap 5.3.3 dan Bootstrap Icons 1.11.3 lewat CDN
- Font Inter dari Google Fonts
- `localStorage` untuk data laporan dan preferensi aksesibilitas, `sessionStorage` untuk sesi login admin dan pelapor

Situs ini statis dan tidak memakai server atau database. Semua data tersimpan di browser masing-masing pengguna. Navigasi antarhalaman memakai routing berbasis hash (`#/`, `#/lapor`, `#/lacak/TIKET-2026-080`, `#/galeri`, `#/login`, `#/admin`).

## Struktur proyek

```
sistem-pelaporan-fasilitas-kampus/
├── index.html   # struktur halaman, formulir, dan modal
├── style.css    # gaya khusus di atas Bootstrap
├── script.js    # data, routing, login, formulir, pelacakan, dan dashboard admin
└── README.md
```

Tersedia juga versi gabungan satu file (`index-gabungan.html`) yang memuat isi `style.css` dan `script.js` secara inline. Isinya sama persis dengan file terpisah, sehingga bisa dibuka langsung tanpa file lain (tetap butuh internet untuk CDN).

## Cara menjalankan

### Lokal

1. Unduh atau clone repo ini.
2. Buka `index.html` di browser. Koneksi internet diperlukan untuk memuat Bootstrap dan font dari CDN.

```bash
git clone https://github.com/nridhwan1987-arch/sistem-pelaporan-fasilitas-kampus.git
cd sistem-pelaporan-fasilitas-kampus
```

### Deploy ke GitHub Pages

1. Buka **Settings**, lalu **Pages**.
2. Pada **Build and deployment**, pilih **Deploy from a branch**.
3. Pilih branch `main` dan folder `/ (root)`, lalu **Save**.
4. Tunggu 1 sampai 2 menit, situs akan aktif di `https://<username>.github.io/sistem-pelaporan-fasilitas-kampus/`.

## Akun demo

| Peran | Login | Kata sandi |
|---|---|---|
| Admin (petugas sarpras) | username `admin` | `admin123` |
| Pelapor (mahasiswa atau staf) | NIM/NIP bebas, angka 6 sampai 20 digit (contoh `2210101234`) | `mahasiswa123` |

Akun ini hanya untuk demonstrasi. Proyek ini tidak memakai server, jadi pengecekan login dilakukan di sisi browser dan tidak aman untuk penggunaan nyata. Untuk pelapor, kata sandinya sama untuk semua NIM/NIP.

## Data contoh

Saat pertama kali dibuka, aplikasi memuat 10 laporan contoh (`TIKET-2026-080` sampai `TIKET-2026-089`) dengan beragam status, kategori, dan gedung. Foto pada data contoh berupa gambar ilustrasi SVG yang dibuat otomatis. Laporan baru melanjutkan nomor urut terakhir.

## Catatan dan batasan

- Data tersimpan per browser. Laporan yang dibuat di satu perangkat tidak muncul di perangkat lain.
- Batas penyimpanan `localStorage` sekitar 5 MB. Foto otomatis diperkecil (maksimal lebar 900 px, format JPEG kualitas 75%) sebelum disimpan. Jika penyimpanan penuh, laporan tidak tersimpan dan muncul pesan agar memakai foto yang lebih kecil.
- Format foto yang diterima: JPG atau PNG, maksimal 5 MB. Video belum didukung.
- Tombol **Hapus foto** di formulir hanya membatalkan pilihan sebelum laporan dikirim. Laporan yang sudah terkirim hanya bisa dihapus oleh admin.
- Sesi login pelapor dan admin disimpan di `sessionStorage`, jadi berakhir saat tab atau browser ditutup.
- Menghapus data situs atau cache browser akan mengembalikan data ke data contoh.

## Pengembangan lanjutan

- Backend dan database sungguhan (misalnya Firebase atau Supabase) agar data dapat dibagikan antarpengguna.
- Autentikasi pelapor dan admin yang aman.
- Notifikasi status laporan lewat email atau WhatsApp.
- Dukungan upload video.

## Pembuat

Dirancang dan dikembangkan oleh nridhwan1987-arch sebagai proyek akhir mata kuliah Pemrograman Web.

GitHub: [nridhwan1987-arch](https://github.com/nridhwan1987-arch)

## Lisensi

Proyek ini dibuat untuk keperluan pembelajaran. © 2026 nridhwan1987-arch.
