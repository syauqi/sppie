# Sppie

Sppie is a web app to record school tuition payments (SPP), built with Laravel 8. It was made in 2021 for a vocational school final exam (UJIKOM). The interface is in Indonesian.

![Sppie home page](https://user-images.githubusercontent.com/46257169/173158527-bd0e7039-4a6b-40cc-b2aa-94afe8039bcf.png)

## Status

This repo was archived in December 2026 and is read-only. You can still clone or fork it, but it gets no fixes or updates.

**Do not put this app online.** The role and access checks are weak, most form input is not checked, and Laravel 8 stopped getting security updates in January 2023. Use it on your own computer to learn from.

## What it does

Sppie has three roles, each with its own dashboard:

- Admin: add, edit and delete students, staff and classes. Record payments, and export the tables to Excel, CSV and PDF or print them
- Staff: see all payments and record new ones
- Student: see their own payment history

There are also public pages: home, about, FAQ and contact.

Sppie does not take payments online. An admin or staff member types in each payment by hand.

## Built with

- PHP and Laravel 8.28.0, with Laravel Breeze 1.0.3 for login
- MySQL
- Stisla admin template with Bootstrap 4.3.1, for the dashboards
- Bootstrap 5.0.0-beta2, for the public pages
- DataTables 1.10.20, for the tables and exports

## Run it locally

You need:

- PHP 7.3, 7.4 or 8.0. The locked packages do not install on PHP 8.1 or newer
- The PHP extensions `fileinfo` and `pdo_mysql`
- Composer 2 and MySQL (XAMPP or Laragon is fine)
- An internet connection, because Bootstrap, jQuery and DataTables load from CDNs

You do not need Node.js. The CSS and JavaScript files are already in the repo.

1. Get the code and install the packages.

```bash
git clone https://github.com/syauqi/sppie.git
cd sppie
composer install
```

2. Create the settings file and the app key. In Windows CMD, type `copy` in place of `cp`.

```bash
cp .env.example .env
php artisan key:generate
```

3. Create an empty MySQL database named `sppie`. Then open `.env` and check these lines.

```ini
DB_DATABASE=sppie
DB_USERNAME=root
DB_PASSWORD=
```

4. Open `database/seeders/DatabaseSeeder.php`. It holds one sample account for each role. Change the passwords before the next step, because the dashboards have no page to change them later.

5. Create the tables and add the sample accounts and classes.

```bash
php artisan migrate --seed
```

6. Start the app.

```bash
php artisan serve
```

Open http://127.0.0.1:8000/auth and sign in with a username and password from the seeder. The app sends you to the dashboard for your role.

## Known limits

- Always sign in through `/auth`. The home page is for guests only. If the browser reports too many redirects, open `/auth` again.
- The Dashboard link in the staff and student menus points to the admin page. Use `/staff/dashboard` or `/student/dashboard`.
- Payments cannot be edited, and the delete button for payments does not work.
- Payments are linked to students by name, so the records of two students with the same name get mixed up.
- The detail page for staff is missing, and the payment page for students shows the staff menu.
- The year list in the payment form stops at 2024.
- Some unused pages from another school project are still in `resources/views`.
- The only tests are the default ones from Laravel Breeze.

## Credits

- [Stisla](https://github.com/stisla/stisla) admin template by Muhamad Nauval Azhar (MIT licence)
- Made by Syauqizaidan Khairan Khalaf

The pages show the name, logo and photos of a real school, and logos of government offices. They are sample content for the exam. This is not an official website of that school or those offices.

## Support

If this project helped you, you can support the author on Trakteer.

<a href="https://trakteer.id/syaufy" target="_blank"><img src="https://cdn.trakteer.id/images/embed/trbtn-red-5.png" height="40" alt="Support on Trakteer"></a>

## License

The author's own code is under the [MIT licence](LICENSE).

It does not cover the school and government logos, the photos or the libraries. They keep their own licences. Stisla has its own MIT licence, in `public/stisla`. Replace the logos and photos with your own if you reuse the code.

## Ringkasan (Bahasa Indonesia)

Sppie adalah aplikasi pencatatan pembayaran SPP yang dibuat dengan Laravel 8 untuk UJIKOM SMK tahun 2021. Ada tiga peran: admin, petugas dan siswa. Aplikasi ini hanya mencatat pembayaran, bukan menerima pembayaran online.

**Status:** repo ini diarsipkan pada Desember 2026 dan hanya bisa dibaca. Kamu masih bisa clone atau fork, tetapi tidak ada perbaikan atau pembaruan lagi. Jangan dipasang di server publik, karena pengecekan hak aksesnya lemah dan versi Laravel-nya sudah lama.

**Cara menjalankan:**

1. Siapkan PHP 7.3, 7.4 atau 8.0 (ekstensi `fileinfo`, `pdo_mysql`), Composer 2 dan MySQL.
2. Clone repo ini, lalu jalankan `composer install`.
3. Salin `.env.example` menjadi `.env`, lalu jalankan `php artisan key:generate`.
4. Buat database `sppie`, lalu cek `DB_USERNAME` dan `DB_PASSWORD` di `.env`.
5. Ganti password akun contoh di `database/seeders/DatabaseSeeder.php`.
6. Jalankan `php artisan migrate --seed`, lalu `php artisan serve`.
7. Buka http://127.0.0.1:8000/auth dan masuk dengan username dari seeder.

**Catatan:** nama, logo dan foto sekolah di dalam aplikasi hanya contoh untuk ujian. Ini bukan website resmi sekolah tersebut.
