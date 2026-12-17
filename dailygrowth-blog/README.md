# DailyGrowth — Blog HTML untuk Belajar

Website blog statis bertema lifestyle, psikologi sehari-hari, dan pengembangan diri.

## Isi folder
- `index.html` — struktur halaman dan konten.
- `style.css` — tampilan, warna, tipografi, dan responsive layout.
- `script.js` — filter kategori, pencarian, modal baca artikel, navigasi mobile, tombol kembali ke atas, dan contoh validasi newsletter.

## Menjalankan di komputer
1. Ekstrak folder ZIP.
2. Buka `index.html` di browser.
3. Untuk pengalaman lebih baik, gunakan ekstensi Live Server di VS Code lalu pilih **Open with Live Server**.

## Deploy gratis ke GitHub Pages
1. Buat repository baru di GitHub, misalnya `dailygrowth-blog`.
2. Upload `index.html`, `style.css`, `script.js`, dan `README.md` ke root repository.
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**.
5. Pilih branch `main` dan folder `/ (root)`, lalu klik **Save**.
6. Tunggu proses selesai. Situs akan tersedia pada URL `https://USERNAME.github.io/dailygrowth-blog/`.

## Mengganti konten
- Ubah teks dan susunan halaman pada `index.html`.
- Ubah warna, jarak, ukuran, dan layout pada `style.css`. Variabel warna utama ada di bagian `:root`.
- Ubah isi artikel pada objek `articles` di `script.js`.
- Kartu artikel di homepage juga memiliki judul, ringkasan, kategori, dan kata kunci di `index.html`. Jaga ID artikel (`article-1` sampai `article-5`) agar tautan modal tetap bekerja.

## Sumber gambar online
Gambar ditampilkan langsung dari Unsplash melalui URL `images.unsplash.com`. Situs membutuhkan koneksi internet untuk memuat gambar dan Google Fonts.

| Materi | Sumber gambar |
|---|---|
| Hero / refleksi | https://images.unsplash.com/photo-1470252649378-9c29740c9fa8 |
| Kesendirian | https://images.unsplash.com/photo-1445116572660-236099ec97a0 |
| Konsumerisme | https://images.unsplash.com/photo-1441986300917-64674bd600d8 |
| Memulai perubahan | https://images.unsplash.com/photo-1490730141103-6cac27aaab94 |
| Perbandingan sosial | https://images.unsplash.com/photo-1519681393784-d120267933ba |
| Perhatian / produktivitas | https://images.unsplash.com/photo-1498050108023-c5249f4df085 |
| Tentang | https://images.unsplash.com/photo-1497366754035-f200968a6e72 |

Gambar dan font dimuat dari layanan pihak ketiga. Untuk penggunaan produksi, periksa ketentuan lisensi masing-masing aset dan simpan salinan gambar sendiri bila diperlukan.

## Catatan
Form newsletter hanya simulasi front-end: tidak menyimpan alamat email dan tidak mengirim pesan. Untuk fungsi nyata, hubungkan ke layanan formulir/newsletter atau backend.
