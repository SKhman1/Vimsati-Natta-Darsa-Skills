---
name: osis-slides
description: Membuat slide presentasi OSIS SMK Diponegoro 1 Jakarta dalam gaya resmi kabinet yang sedang menjabat (saat ini Vimsati Natta Darsa 2026/2027). Pakai skill ini setiap kali anggota OSIS minta dibuatkan PPT, slide, deck atau presentasi untuk LPJ, proposal kegiatan, paparan program kerja, rapat, atau sosialisasi, juga saat minta merapikan PPT lama ke gaya OSIS.
---

# Slide OSIS

Skill ini membuat deck presentasi OSIS sebagai **satu file HTML 16:9** dengan gaya yang sama di semua sekbid. HTML dipakai karena huruf, latar, garis dan foto bisa diatur bebas. Konversi ke PPTX adalah langkah terpisah sesudah HTML disetujui, dan bukan bagian skill ini.

## Isi folder

| Folder atau file | Isi | Kapan dibaca |
|---|---|---|
| `presets/<kabinet>/` | Identitas kabinet: nama, warna, huruf, logo, teks sampul | Langkah 1 |
| `recipes/` | Urutan slide untuk LPJ, proposal, presentasi program | Langkah 1 dan 3 |
| `format/` | Aturan tata letak umum (`README.md`) dan satu file per tipe slide | Langkah 3 dan 4 |
| `assets/template.html` | Template kerja berisi semua tipe slide | Langkah 4 |
| `qa/checklist.md` | Daftar periksa P0, P1, P2 | Langkah 5 |

Preset aktif: **`presets/vnd-2026-27/`**. Saat kabinet berganti, buat preset baru dari `presets/_kabinet-baru/`. Format, resep dan template tidak perlu diubah.

## Prinsip

1. **Isi dulu, baru desain.** Angka, tanggal, nama program, status dan nama orang harus sama persis dengan bahan user. Jangan mengarang data, foto, atau capaian. Yang kosong ditandai `[isi: ...]` dan disebutkan ke user.
2. **Gaya terkunci.** Warna dan huruf hanya dari preset. Tata letak hanya dari tipe di `format/`. Hanya pakai class yang sudah ada di `<style>` template.
3. **Latar dibuat dengan CSS.** Panel warna, garis dan kotak abu ditulis dengan CSS, bukan gambar latar.
4. **Panggung tetap 16:9.** Kanvas 1920×1080 diskalakan utuh ke layar. Isi tidak boleh meluber. Kalau tidak muat, pecah jadi dua slide.
5. **Bahasa Indonesia formal yang enak dibaca.** Kalimat lengkap dan pendek. "5 September 2026", "September sampai November 2026", tanpa tanda pisah panjang.
6. **Hanya data yang boleh dibagikan.** Lihat bagian Privasi.

## Alur kerja

### Langkah 1: Kenali jenis deck dan preset

- Pilih resep: `recipes/lpj.md`, `recipes/proposal.md`, atau `recipes/presentasi-program.md`.
- Baca preset kabinet aktif. Kalau user menyebut kabinet lain atau tahun lain, pakai preset yang sesuai.
- Kalau user mengirim PPTX lama: ambil teks, catatan dan gambarnya dengan `python-pptx`, tunjukkan ringkasan per slide, lalu susun ulang ke tipe slide OSIS. Jangan menyalin tata letak lama.

### Langkah 2: Kumpulkan bahan, tanya sekali saja

Kalau bahan belum lengkap, tanyakan semuanya dalam **satu pesan bernomor**:

1. Jenis deck dan sekbid atau kegiatannya.
2. Periode atau tanggal.
3. Daftar program atau mata acara beserta status, waktu, tempat, anggaran (cukup "tanpa dana" atau total rencana), kendala, solusi.
4. Foto yang mau dipakai, dengan keterangan dan tanggal.
5. Nama, jabatan dan kelas penyusun untuk slide penutup, kalau mau dicantumkan.
6. Akan dipresentasikan langsung atau dikirim untuk dibaca.

Kalau user sudah memberi dokumen lengkap, jangan bertanya lagi.

**Kepadatan:** dipresentasikan langsung berarti lebih banyak slide dengan maksimal tiga poin per slide. Dikirim untuk dibaca berarti slide lebih mandiri, boleh tabel dan daftar kunci-nilai.

### Langkah 3: Susun kerangka

Tulis tabel kerangka (No, Tipe slide, Label, Judul, Isi utama) mengikuti resep. Ikuti aturan irama di `format/README.md`. Tunjukkan kerangka ke user bila deck lebih dari 12 slide atau bahannya ambigu.

### Langkah 4: Buat HTML

1. Salin `assets/template.html`. Ganti blok `1. TOKEN` dengan isi `tokens.css` preset aktif (untuk VND isinya sudah sama).
2. Ganti teks kabinet di sampul dan penutup sesuai `preset.md`.
3. Hapus contoh slide yang tidak dipakai, isi slide sesuai kerangka. Baca file `format/` untuk setiap tipe yang dipakai, terutama bagian Batas.
4. Footer setiap slide isi: `<b>[Jenis deck]</b> · [Sekbid atau kegiatan]` di kiri, `n / total` di kanan.
5. Foto di folder `img/` di samping HTML, path relatif, nama `[nomor slide dua digit]-[nama].jpg`. Logo: `img/logo-osis.png`. Foto atau logo yang belum ada dibiarkan sebagai slot kosong.

### Langkah 5: Periksa

Jalankan `qa/checklist.md`. Lihat setiap slide di browser atau sebagai gambar, bukan hanya kodenya. Semua P0 harus lolos.

### Langkah 6: Serahkan

Beri tahu user lokasi file, jumlah slide, dan penanda `[isi: ...]` yang tersisa. Cara presentasi: buka di Chrome atau Edge, panah kanan/kiri atau spasi, `F` untuk layar penuh. Ekspor PDF: Ctrl+P, Save as PDF, aktifkan Background graphics (template sudah mengatur satu slide per halaman).

Kalau user minta PPTX, serahkan HTML dulu dan sampaikan bahwa konversi dikerjakan terpisah sesudah HTML disetujui.

## Privasi

Skill dan deck ini dibagikan ke anggota OSIS lain.

- **Jangan cantumkan:** nomor HP, alamat rumah, NIS/NISN, nilai, data kesehatan, masalah pribadi siswa atau guru, saldo atau rincian kas OSIS.
- **Boleh bila user memberikannya:** nama, jabatan dan kelas pengurus, nama program, tanggal, tempat, status, "tanpa dana" atau total rencana anggaran kegiatan yang diajukan.
- Nama di penutup hanya dari bahan user. Kalau tidak ada, pakai `[Nama]`, `[Jabatan]`, `[Kelas]`.
- Foto: foto kegiatan, bukan foto close-up wajah satu orang yang tidak terkait kegiatan.

## Kredit

Alur kerja diadaptasi dari frontend-slides (Zara Zhang, MIT). Lihat `NOTICE.md`.
