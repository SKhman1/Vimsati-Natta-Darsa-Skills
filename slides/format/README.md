# Format slide

Aturan tata letak yang berlaku untuk semua kabinet. Warna dan huruf diambil dari preset kabinet (`presets/<kabinet>/`), bukan dari sini.

## Kanvas

- Ukuran 1920×1080 (16:9), diskalakan utuh ke layar. Tidak ada tata letak khusus HP.
- Margin kiri dan kanan 120 px.
- Header mulai 90 px dari atas. Area isi dari 294 px sampai 144 px dari bawah. Footer 54 px dari bawah.
- Isi tidak boleh keluar dari area isi. Kalau tidak muat, pecah jadi dua slide.

## Header dan footer slide isi

- **Label** (22 px, tebal 600, warna aksen, huruf kapital hanya di awal): nama bagian, misal "Evaluasi", "Program kerja 2".
- **Judul** (60 px, tebal 700): kalimat pendek yang menjelaskan isi slide, maksimal dua baris.
- **Footer**: garis tipis di atas, kiri `<b>[Jenis deck]</b> · [Nama sekbid atau kegiatan]`, kanan `n / total`. Ukuran 20 px, warna redup.
- Sampul, penutup, pembatas bagian dan pernyataan tidak memakai header dan footer.

## Skala huruf (pada kanvas 1920×1080)

| Peran | Ukuran | Tebal |
|---|---|---|
| Judul sampul | 84 px | 700 |
| Judul penutup | 96 px | 700 |
| Judul pembatas bagian | 110 px | 700 |
| Angka besar | 96 sampai 126 px | 700, warna aksen |
| Judul slide | 60 px | 700 |
| Subjudul dalam slide | 36 sampai 42 px | 700 |
| Teks isi | 28 px | 400 |
| Daftar kunci-nilai | 22 px (kunci) dan 24 px (nilai) | 600 dan 400 |
| Label, keterangan | 22 px | 600 |
| Ukuran terkecil yang boleh | 20 px | |

## Komponen bersama

| Komponen | Class | Kegunaan |
|---|---|---|
| Tanda status | `.st` terlaksana, `.st.part` sebagian, `.st.no` belum, `.st.plan` rencana | Status program, selalu dengan teksnya, bukan titik saja |
| Slot foto | `.ph`, tambah `.has` bila ada `<img>` | Foto dokumentasi dengan keterangan di bawah |
| Daftar kunci-nilai | `dl.kv` | Waktu, tempat, anggaran, kendala, solusi |
| Kotak catatan | `.note` | Catatan tambahan di bawah slide |
| Panel aksen dan logo | `.side`, `.logo` | Sampul dan penutup |

## Gaya yang dilarang

Gradasi, bayangan, sudut membulat pada kotak dan foto, emoji, ikon hiasan, tanda pisah panjang (— dan –), angka diawali nol di slide (01, 02), huruf kapital semua dengan jarak lebar, animasi berlebihan, warna di luar token preset, dan gambar latar. Latar seperti panel aksen, garis dan kotak abu selalu dibuat dengan CSS.

Termasuk juga:

- Huruf kapital semua, baik lewat CSS maupun diketik langsung ("CLASS MEETING", "ANTARKELAS").
- Ilustrasi atau ikon yang digambar sendiri dengan CSS atau SVG, ikon font (Font Awesome, Material Icons), dan foto stok atau gambar dari internet.
- Latar gelap atau navy, dan huruf selain huruf preset.
- Class atau CSS baru di luar template, serta framework seperti Tailwind atau Bootstrap.
- Nama sekbid, seksi atau jabatan yang tidak ada di preset atau bahan user.

## Irama deck

- Selang-seling slide padat (tabel, detail program, evaluasi) dengan slide lega (ikhtisar, pernyataan, pembatas).
- Jangan lebih dari tiga slide padat berturut-turut.
- Deck lebih dari 12 slide memakai pembatas bagian.

## Daftar tipe slide

| No | Tipe | File | Class |
|---|---|---|---|
| 1 | Sampul | [01-sampul.md](01-sampul.md) | `.cover` |
| 2 | Ikhtisar | [02-ikhtisar.md](02-ikhtisar.md) | `.ov` |
| 3 | Latar belakang dan linimasa | [03-latar-linimasa.md](03-latar-linimasa.md) | `.ctx` |
| 4 | Tabel (rekap, susunan acara) | [04-tabel.md](04-tabel.md) | `.rk` + `.tbl` |
| 5 | Detail program | [05-detail-program.md](05-detail-program.md) | `.pg`, `.pg.flip` |
| 6 | Evaluasi | [06-evaluasi.md](06-evaluasi.md) | `.ev` |
| 7 | Daftar bernomor | [07-daftar-bernomor.md](07-daftar-bernomor.md) | `.fu` |
| 8 | Galeri dokumentasi | [08-galeri.md](08-galeri.md) | `.dk` + `.gal` |
| 9 | Penutup | [09-penutup.md](09-penutup.md) | `.cl` |
| 10 | Pembatas bagian | [10-pembatas.md](10-pembatas.md) | `.dv` |
| 11 | Pernyataan | [11-pernyataan.md](11-pernyataan.md) | `.qt` |
| 12 | Teks dan poin | [12-teks-poin.md](12-teks-poin.md) | `.tx` |
| 13 | Rencana anggaran | [13-anggaran.md](13-anggaran.md) | `.ag` |

Kerangka HTML setiap tipe ada di `assets/template.html`. Salin dari sana, jangan menulis ulang dari nol.
