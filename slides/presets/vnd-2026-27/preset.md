# Preset kabinet: Vimsati Natta Darsa (VND) 2026/2027

Semua yang khusus kabinet tahun ini ada di folder ini. Format slide di `format/` tidak berubah saat kabinet berganti.

## Identitas

| Isi | Nilai |
|---|---|
| Nama kabinet | Vimsati Natta Darsa |
| Singkatan | VND |
| Organisasi | OSIS SMK Diponegoro 1 Jakarta |
| Masa bakti | Tahun ajaran 2026/2027 |
| Jumlah sekbid | 10 |
| Situs OSIS | vnd-smkdipo1.pages.dev |
| Logo | `img/logo-osis.png` (PNG transparan, persegi). File logo disimpan di `presets/vnd-2026-27/logo-osis.png` bila sudah tersedia. |

Teks yang dipakai di slide:
- Sampul, baris organisasi: "OSIS Vimsati Natta Darsa" lalu "SMK Diponegoro 1 Jakarta" di baris kedua.
- Panel oranye sampul: "2026/2027" dengan keterangan "Masa bakti tahun ajaran".

## Warna

Token lengkap ada di `tokens.css`. Ringkasnya:

| Peran | Warna | Dipakai untuk |
|---|---|---|
| Aksen | `#e0701a` | label kecil, angka besar, titik status, panel sampul dan penutup, pembatas bagian |
| Tint aksen | `#fbeadc` | latar sorotan kecil (jarang) |
| Tinta | `#15171c` | judul dan teks utama |
| Teks isi | `#3d4047` | paragraf |
| Redup | `#676a71` | keterangan, footer |
| Garis | `#e2e0db` | pemisah baris |
| Panel | `#f3f2ef` | kotak catatan, slot foto kosong |
| Latar | `#ffffff` | semua slide isi |

Catatan: oranye situs OSIS adalah `#ff9f43`. Di slide dipakai `#e0701a` (oranye yang lebih tua dari deck Sekbid 9) karena `#ff9f43` terlalu terang untuk teks di atas putih. Pakai `#ff9f43` hanya bila diminta untuk bidang warna besar tanpa teks kecil di atasnya.

## Huruf

- **Plus Jakarta Sans**, ketebalan 400, 500, 600, 700, 800, dari Google Fonts.
- Satu keluarga huruf untuk judul dan isi. Jangan menambah huruf kedua.

## Acuan

Deck LPJ Triwulan I Sekbid 9 (10 slide) adalah contoh nyata gaya ini: sampul dengan panel oranye di kanan, ikhtisar dengan tiga angka, linimasa, tabel rekap, satu slide per program kerja, evaluasi, tindak lanjut, galeri, penutup dengan panel oranye di kiri. Di PPT aslinya latar slide ditempel sebagai gambar karena keterbatasan PPTX. Di HTML semuanya dibangun dengan CSS.
