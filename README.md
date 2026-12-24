# Sppie

Sppie adalah website untuk mencatat pembayaran SPP, dibuat dengan Laravel 8. Project ini dibuat pada 2021 untuk UJIKOM SMK. Tampilannya memakai bahasa Indonesia.

![Halaman beranda Sppie](https://user-images.githubusercontent.com/46257169/173158527-bd0e7039-4a6b-40cc-b2aa-94afe8039bcf.png)

## Status

Repo ini diarsipkan pada Desember 2026 dan hanya bisa dibaca (read-only). Kamu masih bisa clone atau fork, tapi tidak ada perbaikan atau pembaruan lagi.

**Jangan pasang aplikasi ini di server publik.** Pengecekan role dan hak aksesnya lemah, sebagian besar input form tidak divalidasi, dan Laravel 8 sudah tidak mendapat update keamanan sejak Januari 2023. Pakai di komputer kamu sendiri saja untuk belajar.

## Fitur

Sppie punya tiga role, masing-masing dengan dashboard sendiri:

- Admin: menambah, mengedit, dan menghapus data siswa, petugas, dan kelas. Admin juga bisa mencatat pembayaran, serta mengekspor tabel ke Excel, CSV, dan PDF atau langsung mencetaknya
- Petugas: melihat semua pembayaran dan mencatat pembayaran baru
- Siswa: melihat riwayat pembayaran SPP miliknya sendiri

Ada juga halaman publik: beranda, tentang, FAQ, dan kontak.

Sppie tidak menerima pembayaran online. Setiap pembayaran dicatat manual oleh admin atau petugas.

## Dibuat dengan

- PHP dan Laravel 8.28.0, dengan Laravel Breeze 1.0.3 untuk login
- MySQL
- Template admin Stisla dengan Bootstrap 4.3.1, untuk dashboard
- Bootstrap 5.0.0-beta2, untuk halaman publik
- DataTables 1.10.20, untuk tabel dan ekspor data

## Cara menjalankan di komputer kamu

Yang perlu disiapkan:

- PHP 7.3, 7.4, atau 8.0. Versi package yang dikunci di project ini tidak bisa di-install di PHP 8.1 ke atas
- Ekstensi PHP `fileinfo` dan `pdo_mysql`
- Composer 2 dan MySQL (boleh pakai XAMPP atau Laragon)
- Koneksi internet, karena Bootstrap, jQuery, dan DataTables dimuat dari CDN

Kamu tidak perlu Node.js. File CSS dan JavaScript-nya sudah ada di dalam repo.

1. Clone repo ini, lalu install package-nya.

```bash
git clone https://github.com/syauqi/sppie.git
cd sppie
composer install
```

2. Buat file `.env` dan app key. Kalau kamu pakai CMD di Windows, ganti `cp` dengan `copy`.

```bash
cp .env.example .env
php artisan key:generate
```

3. Buat database MySQL kosong dengan nama `sppie`. Setelah itu buka `.env` dan cek baris berikut.

```ini
DB_DATABASE=sppie
DB_USERNAME=root
DB_PASSWORD=
```

4. Buka `database/seeders/DatabaseSeeder.php`. Di dalamnya ada satu akun contoh untuk setiap role. Ganti password-nya sebelum lanjut ke langkah berikutnya, karena di dashboard tidak ada halaman untuk mengganti password.

5. Buat tabelnya, sekaligus isi akun contoh dan data kelas.

```bash
php artisan migrate --seed
```

6. Jalankan aplikasinya.

```bash
php artisan serve
```

Buka http://127.0.0.1:8000/auth lalu login dengan username dan password dari seeder. Kamu akan langsung diarahkan ke dashboard sesuai role.

## Keterbatasan

- Selalu login lewat `/auth`. Halaman beranda hanya untuk pengunjung yang belum login. Kalau browser menampilkan error terlalu banyak redirect, buka lagi `/auth`.
- Link Dashboard di menu petugas dan siswa mengarah ke halaman admin. Pakai `/staff/dashboard` atau `/student/dashboard`.
- Data pembayaran tidak bisa diedit, dan tombol hapus pembayaran tidak berfungsi.
- Pembayaran dihubungkan ke siswa lewat nama, jadi data dua siswa dengan nama yang sama akan tercampur.
- Halaman detail petugas belum ada, dan halaman pembayaran siswa malah menampilkan menu petugas.
- Pilihan tahun di form pembayaran hanya sampai 2024.
- Masih ada beberapa halaman tidak terpakai dari project sekolah lain di `resources/views`.
- Test yang ada hanya test bawaan Laravel Breeze.

## Kredit

- Template admin [Stisla](https://github.com/stisla/stisla) oleh Muhamad Nauval Azhar (lisensi MIT)
- Dibuat oleh Syauqizaidan Khairan Khalaf

Halaman di aplikasi ini menampilkan nama, logo, dan foto dari sekolah sungguhan, juga logo instansi pemerintah. Semuanya hanya konten contoh untuk ujian. Ini bukan website resmi sekolah atau instansi tersebut.

## Dukungan

Kalau project ini membantu kamu, kamu bisa mendukung saya di Trakteer.

<a href="https://trakteer.id/syaufy" target="_blank"><img src="https://cdn.trakteer.id/images/embed/trbtn-red-5.png" height="40" alt="Trakteer Saya"></a>

## Lisensi

Kode yang saya tulis sendiri memakai [lisensi MIT](LICENSE).

Lisensi itu tidak mencakup logo sekolah dan pemerintah, foto, maupun library yang dipakai. Semuanya tetap mengikuti lisensi masing-masing. Stisla punya lisensi MIT sendiri, ada di `public/stisla`. Kalau kamu mau memakai ulang kodenya, ganti logo dan fotonya dengan milikmu sendiri.
