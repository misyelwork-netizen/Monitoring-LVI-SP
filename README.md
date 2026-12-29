# Dashboard Desa Sampel & Monitoring Survei LVI–SP, DAS Tuntang & Babon

Satu file `index.html`. Isinya peta 447 desa (segmen Hulu/Tengah/Hilir), 23 desa terpilih dan 23 cadangan, plus tab **Monitoring survei** yang membaca progres dari Google Sheet.

## 1. Siapkan Google Sheet monitoring
1. Buka Google Sheets, lalu File > Import > Upload file `Template Monitoring Survei LVI SP.csv`.
2. Satu baris untuk satu desa. Kolom `kode` jangan diubah: S01–S23 untuk desa terpilih, C01–C23 untuk cadangan.
3. Isi kolom `tahap` dengan salah satu nilai ini (tulis persis): Belum mulai, Perizinan, Sounding, Survei berjalan, Selesai.
4. `target_lvi` / `target_sp` diisi target KK per desa (di template masih 20). `terkumpul_lvi` / `terkumpul_sp` diisi jumlah responden yang sudah masuk.
5. Tanggal ditulis dengan format YYYY-MM-DD (misalnya 2027-01-10), supaya urutan "Update terbaru" benar.
6. Kalau desa cadangan dipakai, isi tahap dan targetnya di baris C-nya. Di peta, desa itu akan muncul dengan garis putus-putus.

## 2. Sambungkan ke dashboard
1. Di Google Sheet: File > Bagikan > Publikasikan ke web. Pilih tab yang berisi data, format **Nilai yang dipisahkan koma (.csv)**, lalu Publikasikan. Salin link-nya.
2. Buka `index.html`, cari baris `const SHEET_CSV_URL = '';`, lalu tempel link di antara tanda kutip.
3. Setelah itu dashboard otomatis membaca sheet setiap kali dibuka atau saat tombol "Muat ulang data" diklik. Perubahan di sheet butuh sekitar 5 menit untuk muncul, karena begitulah cara kerja publikasi Google.

## 3. Upload ke GitHub Pages
1. Buat repository baru (misalnya `dashboard-monitoring-survei`) di akun criaproject7, atau timpa `index.html` di repo yang lama.
2. Upload `index.html` (README dan CSV opsional).
3. Settings > Pages > Deploy from a branch > `main` / root. Link-nya nanti berbentuk https://criaproject7.github.io/nama-repo/

Catatan: siapa pun yang punya link dashboard bisa melihat isi sheet yang dipublikasikan, jadi jangan simpan nama atau nomor HP responden di sheet ini.
