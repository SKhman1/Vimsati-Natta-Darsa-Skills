# Tabel

**Class:** `.rk` dengan `table.tbl`

## Kapan dipakai

Rekap realisasi program kerja (program, target waktu, status, keterangan) atau susunan acara pada proposal (`.tbl.compact`, kolom waktu pakai `td.t`).

## Isi

- Baris kepala dengan garis tebal di bawah.
- Kolom pertama nama program (`td.n`, tebal dan besar).
- Kolom status memakai tanda status `.st`.

## Batas

- Tabel rekap maksimal empat baris per slide. Lebih dari itu, lanjutkan di slide berikutnya dengan judul yang sama ditambah "(lanjutan)".
- Susunan acara (`.compact`) maksimal delapan baris per slide.
- Keterangan per sel maksimal tiga baris.

## Catatan

Atur lebar kolom lewat `<colgroup>`. Jam ditulis "07.30 sampai 08.00".

Kerangka HTML: cari `class="slide rk` di `assets/template.html` (anggaran dan susunan acara ada di blok contoh tambahan di akhir file, di dalam komentar).
