# 0003. Dataset nyata disimpan di `public/data/` dan dimuat dengan `\copy`

- Status: Diterima
- Tanggal: 2026-12-19

## Konteks

Day 10 (klasemen liga) memakai liga rekaan: enam klub fiktif, sepuluh gameweek, satu laga tunda, dimasukkan dengan `INSERT` di dalam artikel. Alasannya supaya setiap query bisa dijalankan apa adanya. Akibatnya artikel terlihat memakai data dummy, padahal tutorial asal di Medium ("From Match Results to Standings", 2024) memakai hasil nyata Premier League 1992/93–2023/24 (12.406 laga, 1,2 MB CSV).

`tools/check_sql.py` menjalankan semua SQL di database baru, jadi data harus bisa dimuat dari dalam artikel.

## Keputusan

- Dataset yang dipakai artikel disimpan di repo, di `public/data/`. File itu ikut di GitHub dan disajikan situs (`31daymaysql.vvizh.com/data/...`), jadi pembaca mengunduh file yang sama dengan yang dicek.
- Artikel memuatnya dengan `\copy tabel FROM 'nama-file.csv' ...;` ke tabel staging bertipe teks, lalu menyalin ke tabel bertipe.
- `check_sql.py` menjalankan psql dengan direktori kerja `public/data/`, sehingga `\copy` di artikel menemukan file tanpa path.
- File disimpan sama persis dengan sumber aslinya. Kesalahan di dalamnya tidak diperbaiki diam-diam; bila ada, artikel menunjukkannya (Day 10: 20 laga 2012/13 tercatat dua kali dan 20 laga hilang).

## Pilihan lain yang ditimbang

- **Tetap liga rekaan.** Semua kasus (seri, laga tunda) bisa diatur, tetapi terasa dummy dan tidak menunjukkan masalah data nyata.
- **Potongan data nyata sebagai `INSERT` di artikel.** Bisa dijalankan tanpa unduhan, tetapi satu musim saja sudah 380 baris di dalam teks.
- **Tautan ke Google Drive (seperti di Medium).** Tidak ikut versi repo, bisa berubah atau hilang, dan tidak bisa dicek otomatis.
- **Memperbaiki 2012/13 dari sumber lain (football-data.co.uk).** Skor bisa diambil, tetapi jam kick-off dan penonton tidak ada, jadi baris pengganti akan berisi isian karangan. Ditunda sampai ada sumber yang lengkap.

## Akibat

- Ukuran repo bertambah 1,2 MB per dataset; file di atas 25 MiB tidak bisa disajikan Workers dan harus disimpan di tempat lain.
- Artikel yang memakai dataset bergantung pada file di `public/data/`; mengganti isi file berarti menjalankan ulang `check_sql.py` untuk artikel itu.
- Pembaca harus menjalankan `\copy` dari folder tempat CSV disimpan; artikel menyebutnya.
