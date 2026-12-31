# Changelog

Semua perubahan penting pada situs #31DaysMaySQL. Yang terbaru di atas.

| Tanggal | Commit | Perubahan | ADR |
| --- | --- | --- | --- |
| 2026-12-31 | (commit ini) | Gambar pratinjau tautan di halaman indeks dan ke-31 halaman hari | — |
| 2026-12-19 | (commit ini) | Penyebab utama build tidak jalan dicatat: GitHub App Cloudflare tidak punya akses ke repo; akses diberikan, build otomatis dipulihkan | [0001](docs/adr/0001-situs-statis-di-cloudflare-workers.md) |
| 2026-12-19 | [#2](https://github.com/imam-db/31-days-may-sql/pull/2) | Nama Worker di `wrangler.jsonc` disamakan dengan Worker pemilik domain (`31-days-may-sql`) | [0001](docs/adr/0001-situs-statis-di-cloudflare-workers.md) |
| 2026-12-19 | [#1](https://github.com/imam-db/31-days-may-sql/pull/1) | Day 10 memakai hasil nyata Premier League 1992/93–2023/24, bukan liga rekaan; CSV di `public/data/` | [0003](docs/adr/0003-dataset-nyata-di-public-data.md) |
| 2026-11-22 | (commit ini) | 31 hari divalidasi, diperbaiki, ditulis ulang dan diperkaya; tiap hari kini halaman web + PDF baru dari satu sumber Markdown | [0002](docs/adr/0002-markdown-sebagai-sumber-web-dan-pdf.md) |
| 2026-11-21 | `8fd7fb4` | Situs pertama: halaman indeks 31 hari yang menautkan PDF asli, `wrangler.jsonc` | [0001](docs/adr/0001-situs-statis-di-cloudflare-workers.md) |

## 2026-12-31 — Pratinjau tautan

### Ditambah
- `public/preview.png` (1200 × 630): judul seri dan contoh dari Day 1. Meta `og:url`, `og:image`, dan `twitter:card` di `public/index.html` dan `tools/day-template.html`; baris yang sama disisipkan ke 31 halaman hari tanpa membangun ulang. Isi artikel dan PDF tidak berubah.

## 2026-12-19 — Build otomatis dipulihkan

### Diperbaiki
- Workers Builds tidak pernah berjalan dari push: ketiga build Worker `31-days-may-sql` (2026-11-21) dimulai manual atau retry, dan commit di repo ini tidak pernah mendapat check "Workers Builds" dari GitHub App Cloudflare, sementara repo lain (mis. `vvizh`) mendapatkannya. Penyebabnya, GitHub App "Cloudflare Workers and Pages" tidak punya akses ke repo `31-days-may-sql`. Akses sudah diberikan di pengaturan GitHub; build manual dari `main` lewat API berhasil, dan commit ini adalah uji build dari push.
- Bila situs tidak berubah setelah merge: cek dulu ada tidaknya check "Workers Builds" di commit tersebut di GitHub. Tidak ada check berarti push tidak sampai ke Cloudflare (akses GitHub App), bukan build yang gagal.

## 2026-12-19 — Nama Worker diperbaiki

### Diperbaiki
- `wrangler.jsonc`: `name` diubah dari `31daymaysql` menjadi `31-days-may-sql`, nama Worker yang memegang domain `31daymaysql.vvizh.com`. Nama yang berbeda akan membuat build gagal begitu build berjalan; penyebab build tidak berjalan sama sekali ada di entri di atas. Day 10 (#1) di-deploy manual ke Worker yang benar dengan `wrangler deploy --name 31-days-may-sql`.
- `wrangler deploy` tanpa `--name` sempat membuat Worker baru `31daymaysql` (hanya di workers.dev, tanpa domain); Worker itu sudah dihapus.

## 2026-12-19 — Day 10 dengan data Premier League nyata

### Ditambah
- `public/data/premier-league-results-1992-2024.csv`: 12.406 laga Premier League 1992/93–2023/24, file yang sama dengan tutorial Medium; diunduh dari situs dan GitHub.
- Day 10: pemuatan CSV (`\copy` ke tabel staging, tanggal teks diubah ke `DATE`), cek urutan gameweek vs tanggal, cek jumlah laga dan jumlah klub per musim, tabel `point_deductions` (Everton −8, Forest −4 di 2023/24).
- ADR 0003.

### Diubah
- Day 10 ditulis ulang di atas data nyata: semua contoh memakai klasemen 2023/24 (seri di pekan pembuka untuk `RANK()` vs `ROW_NUMBER()`, Arsenal 5-0 Chelsea untuk laga yang dijadwal ulang, klasemen 14 April 2024 untuk games in hand). Halaman web dan PDF dibuat ulang.
- `tools/check_sql.py`: psql dijalankan dari `public/data/` supaya `\copy` di artikel menemukan file.

### Diketahui
- Musim 2012/13 di CSV berisi 20 laga ganda (gameweek 31–33) dan kehilangan 20 laga, akibat satu halaman hasil terunduh dua kali saat scraping. File tidak diubah; Day 10 menunjukkan cara mendeteksinya.

## 2026-11-22 — Isi divalidasi dan ditulis ulang, halaman web per hari

### Ditambah
- `content/day01.md`–`day31.md`: sumber tunggal tiap hari, diekstrak sekali dari PDF asli lalu disunting.
- `public/day/NN/`: halaman web per hari, dengan tombol unduh PDF di akhir dan navigasi antarhari.
- `tools/`: `pdf2md.py` (impor dari PDF asli, judul dua baris digabung), `check_sql.py` (semua SQL dijalankan dalam satu sesi PostgreSQL 18; setiap output yang ditampilkan harus sama dengan output psql asli), `lint_style.py` (pola tulisan yang terasa mesin, istilah alat internal, rujukan ke versi lama), `build.py` (pandoc → HTML, Chrome → PDF), `build_index.py` (daftar di halaman indeks dari front matter).
- `docs/panduan-gaya.md`, `docs/README.md`, `docs/adr/` (0001, 0002), `CLAUDE.md`.

### Diubah
- Ke-31 PDF di `public/days/` dibuat ulang dari Markdown; isinya sama dengan halaman web.
- Prosa semua hari ditulis ulang tanpa pola khas AI (pembuka basa-basi, potongan kalimat dramatis, penekanan kosong, statistik karangan, "Key Takeaways"); semua hari lolos `lint_style`.
- Pengayaan di semua hari: `EXPLAIN` asli, contoh tandingan, kasus tepi, cara mendeteksi masalah di database nyata, perbedaan antar-database yang pasti.
- Halaman indeks: setiap hari menautkan halaman webnya; judul dan ringkasan dari front matter; kalimat pembuka ditulis ulang; label kategori dihapus.
- Judul yang terpotong di impor dipulihkan (Day 2, 4, 9, 13, 14, 19–21, 23, 25, 30, 31); Day 10 menjadi "Build a Football League Table with SQL" karena datanya liga rekaan.

### Diperbaiki (kesalahan isi di PDF asli, contoh utama)
- Day 2: `COUNT(DISTINCT (a, b))` dengan row constructor tetap menghitung pasangan yang mengandung `NULL`; PDF bilang keduanya membuang baris itu.
- Day 4: trik `DENSE_RANK` untuk `NULL` hanya benar bila `NULL` di urutan terakhir; tabel dukungan database yang keliru dihapus.
- Day 5: `LIMIT/OFFSET` bukan pagination berbasis cursor; `ORDER BY col IS NULL` hanya di MySQL; tabel yang tidak didefinisikan dibuat.
- Day 6: contoh nomor telepon yang tidak mungkin cocok, "perbaikan" `::TEXT` yang salah, waktu karangan.
- Day 9: klaim "double NOT EXISTS biasanya lebih cepat" tanpa dasar; statistik "90% developer".
- Day 10: urutan form lima laga dengan gameweek rusak saat laga ditunda; `ROW_NUMBER` diganti `RANK` untuk klub yang benar-benar seri.
- Day 13: interpolasi persentil yang hanya benar untuk median.
- Day 14: BigQuery punya operator bitwise; `bit_count` ada di PostgreSQL 14+; `INT` punya 31 bit flag yang aman, bukan 32.
- Day 15: PostgreSQL menerima `UNION` di CTE rekursif; deteksi siklus kini benar-benar ditunjukkan (klausa `CYCLE`).
- Day 16: pendekatan `LEAD` melewatkan booking panjang; diganti running max dan dibuktikan.
- Day 17–18: typo regex, `split_part` memotong `rc-1`, angka amortisasi karangan, klaim rekursi tak terbatas "akhirnya berhenti".
- Day 19–21: frame `ROWS` tidak deterministik saat seri, "2N" grouping set (seharusnya 2^N), key JSON yang tidak ada di payload, pesan error dan ukuran indeks yang salah.
- Day 22: `NOT IN` tidak pernah diubah jadi anti-join di PostgreSQL; catatan keliru soal kolom yang diuji setelah `LEFT JOIN`.
- Day 23–25: `email = 12345` adalah error di PostgreSQL, bukan cast diam-diam; subquery berkorelasi tidak di-dekorelasi; `ANALYZE` memang membatalkan rencana prepared statement yang di-cache; waktu karangan dihapus.
- Day 26–27: filter di luar `LATERAL` tanpa `LIMIT` menghasilkan rencana yang sama; predikat indeks parsial wajib fungsi IMMUTABLE; "workaround" MySQL yang tidak membuat indeks lebih kecil.
- Day 28–31: visibility map yang tertinggal tidak mengubah Index Only Scan (hanya `Heap Fetches` naik); `VACUUM` bukan "non-locking"; contoh write skew yang sebenarnya lost update; PostgreSQL tidak menulis ulang `OR` menjadi `UNION` dan tidak menghapus inner join lewat foreign key.
