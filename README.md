# Tugas DB Penilaian

Tugas basis data sistem penilaian/akreditasi perguruan tinggi, berisi dua implementasi:

| Folder | Isi |
| --- | --- |
| `basic/` | Aplikasi Yii2: CRUD akreditasi, elemen, fakultas, indikator, kategori, lembaga, penilaian, perguruan tinggi, dan prodi |
| `form_penilaian.com/` | Versi PHP native: form penilaian, simpan penilaian, dan update status |

## Menjalankan versi Yii2

```bash
cd basic
composer install
# sesuaikan koneksi database di config/db.php
php yii serve
```

Buka alamat lokal yang ditampilkan, lalu masuk ke menu penilaian/akreditasi.

## Menjalankan versi PHP native

Salin `form_penilaian.com/` ke `htdocs` (XAMPP/Laragon), buat database-nya, sesuaikan `koneksi.php`, lalu buka `http://localhost/form_penilaian.com/`.

## Catatan

Folder `basic/vendor/` hasil `composer install` tidak perlu di-commit.
