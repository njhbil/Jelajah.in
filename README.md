# Jelajah.in

Smart travel planner buat keliling Indonesia. Cari destinasi, susun itinerary harian, sama atur budget liburan dalam satu tempat.

Data destinasi masih berupa data contoh di controller (belum dari database), dan itinerary serta budget disimpan di browser lewat localStorage.

## Fitur

- **Beranda** (`/`): pencarian destinasi, kategori (pantai, gunung, budaya, kuliner, danau, kota), destinasi populer, dan pilihan editor
- **Explore** (`/explore`): daftar destinasi dengan filter nama, kategori, provinsi, dan budget tiket; filter ikut tersimpan di URL (contoh `/explore?kategori=Pantai`)
- **Itinerary** (`/itinerary`): susun rencana perjalanan per hari (Day 1, Day 2, dan seterusnya), tambah, ubah, dan hapus aktivitas, tersimpan di browser
- **Dashboard & Budget** (`/dashboard`): ringkasan perjalanan dan kalkulator estimasi budget (transport, hotel, makanan, tiket, aktivitas), tersimpan di browser

## Dibangun dengan

- Laravel 13 (PHP 8.3+) dan Blade
- Tailwind CSS (lewat CDN di `resources/views/layouts/app.blade.php`)
- JavaScript biasa di `public/js/` (satu file per halaman)
- SQLite (bawaan Laravel, untuk session, cache, dan queue)

## Struktur folder

```
app/Http/Controllers/   HomeController, ExploreController, ItineraryController, DashboardController (berisi data contoh)
resources/views/        halaman Blade, layout, navbar, footer, kartu destinasi
public/js/              logika halaman: home.js, explore.js, itinerary.js, dashboard.js
public/css/style.css    gaya tambahan
routes/web.php          daftar rute
tests/Feature/          tes halaman (PHPUnit)
```

## Jalanin project

Butuh PHP 8.3+ dan Composer.

```bash
composer install
cp .env.example .env
php artisan key:generate
touch database/database.sqlite
php artisan migrate
php artisan serve
```

Buka http://127.0.0.1:8000 di browser.

`.env.example` sudah memakai `DB_CONNECTION=sqlite`, jadi tidak perlu setting MySQL. Migrasinya hanya tabel bawaan Laravel (users, cache, jobs), yang dibutuhkan karena session dan cache disimpan di database.

Untuk menjalankan tes:

```bash
php artisan test
```
