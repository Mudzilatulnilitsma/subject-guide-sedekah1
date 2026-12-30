# Subject Guide Sedekah dalam Islam

Website statis bergaya katalog perpustakaan, terinspirasi tampilan SLiMS (bukan instalasi SLiMS).

## Menjalankan
Buka folder ini di VS Code dan gunakan ekstensi **Live Server** untuk menjalankan `index.html`. Jangan hanya membuka `pages/katalog.html` dengan `file://`, karena katalog mengambil JSON lewat `fetch`. Alternatif: jalankan `python -m http.server 8000` dari folder proyek.

## GitHub Pages
Unggah seluruh isi folder ke repository GitHub. Buka Settings > Pages > Deploy from a branch > main > /(root) > Save.

## Sebelum dikumpulkan
- Cocokkan 12 kandidat kitab dengan daftar materi dosen.
- Isi edisi, penerbit, tahun, dan pensyarah berdasarkan eksemplar yang benar-benar dilihat dalam `data/kitab.json`.
- Lakukan wawancara asli dan isi `pages/pemustaka.html`.
- Kunjungi perpustakaan, dokumentasikan koleksi dan izin foto, lalu isi `pages/koleksi.html`.
- Tambahkan log pencarian mandiri pada `pages/digital.html`.

Tanggal pembaruan awal: 30 Desember 2026.

## Detail kitab dan sumber
Pada menu Katalog Kitab, klik **Detail Kitab & Sumber** untuk membuka panel informasi bibliografi, anotasi, relevansi, kata kunci, dan tautan pencarian. Anda juga dapat menggunakan URL `pages/katalog.html?kitab=5` untuk membuka detail kitab nomor 5.
Tautan portal adalah titik awal pencarian, **bukan** tautan edisi spesifik yang sudah diverifikasi.
