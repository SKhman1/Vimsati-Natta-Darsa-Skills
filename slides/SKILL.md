---
name: osis-slides
description: Membuat slide presentasi OSIS SMK Diponegoro 1 Jakarta dalam gaya resmi kabinet yang sedang menjabat (saat ini Vimsati Natta Darsa 2026/2027). Pakai skill ini setiap kali anggota OSIS minta dibuatkan PPT, slide, deck atau presentasi untuk LPJ, proposal kegiatan, paparan program kerja, pengumuman, rapat, atau sosialisasi, juga saat minta merapikan PPT lama ke gaya OSIS.
---

# Slide OSIS

Skill ini membuat deck presentasi OSIS sebagai **satu file HTML 16:9** dengan gaya yang sama di semua sekbid. HTML dipakai karena huruf, latar, garis dan foto bisa diatur bebas. Konversi ke PPTX adalah langkah terpisah sesudah HTML disetujui, dan bukan bagian skill ini.

## Langkah 0: cek kemampuan dulu (wajib, sebelum apa pun)

Skill ini hanya untuk AI yang punya **tool call atau mode agentic**, artinya di percakapan ini kamu bisa membuat atau menyimpan file (misalnya `deck.html`) atau menjalankan kode. Jangan menilai dari nama model, karena AI sering tidak tahu dirinya model apa. Cek kemampuanmu sendiri.

Kalau kamu **tidak** bisa membuat file atau menjalankan kode di percakapan ini, berhenti di sini. Jangan membuat slide, jangan memakai fitur slide bawaan, dan jangan menulis HTML panjang di chat. Balas user dengan pesan ini (boleh disesuaikan sedikit, tetap ramah):

> Maaf, di mode ini aku belum bisa bikin slide OSIS dengan benar, karena aku nggak punya alat untuk membuat file atau menjalankan kode. Coba pindah ke AI yang punya mode agentic atau tool call, misalnya ChatGPT, Claude, Kimi, atau Qwen, lalu pakai skill ini di sana.

Kalau kamu bisa, lanjut ke Kontrak keluaran.

## Kontrak keluaran (wajib, baca sebelum membuat slide)

Hasil yang tidak memenuhi enam syarat ini dianggap gagal, sebagus apa pun tampilannya.

1. **Satu file HTML hasil salinan `assets/template.html`.** Bukan fitur slide bawaan AI (Canvas, Slides, "presentation mode", Gamma, dan sejenisnya), bukan Tailwind, bukan Reveal.js, bukan kerangka buatan sendiri.
2. **Seluruh blok `<style>` template disalin utuh.** Yang boleh dihapus hanya `<section>` slide yang tidak dipakai. CSS tidak boleh dihapus, diringkas, atau ditulis ulang. Jangan menambah class atau CSS baru.
3. **Hanya satu sumber luar:** Google Fonts untuk huruf preset (Plus Jakarta Sans). Tidak boleh `<script src>`, CSS luar lain, ikon font (Font Awesome, Material Icons), atau gambar dari internet. Satu-satunya `<script>` adalah skrip navigasi dari template.
4. **Warna dan huruf hanya dari preset.** Latar putih, aksen `#e0701a`, Plus Jakarta Sans (preset VND).
5. **Tidak ada data karangan.** Lihat Prinsip 1.
6. **Identitas OSIS ada.** Sampul memuat nama OSIS dan sekolah dari preset, panel oranye di kanan. Penutup memuat panel oranye di kiri. Setiap slide isi punya footer dan nomor halaman `n / total`.

Kalau kamu lolos Langkah 0 tapi termasuk AI yang cepat atau sering lupa aturan, baca juga [`khusus/gemini-dola.md`](khusus/gemini-dola.md).

## Isi folder

| Folder atau file | Isi | Kapan dibaca |
|---|---|---|
| `presets/<kabinet>/` | Identitas kabinet: nama, warna, huruf, logo, teks sampul | Langkah 1 |
| `recipes/` | Urutan slide untuk LPJ, proposal, presentasi program, pengumuman | Langkah 1 dan 3 |
| `format/` | Aturan tata letak umum (`README.md`) dan satu file per tipe slide | Langkah 3 dan 4 |
| `assets/template.html` | Template kerja berisi semua tipe slide | Langkah 4 |
| `qa/checklist.md` | Daftar periksa P0, P1, P2 | Langkah 5 |
| `khusus/gemini-dola.md` | Aturan ringkas dan tegas untuk AI cepat | Sebelum mulai, bila relevan |

Preset aktif: **`presets/vnd-2026-27/`**. Saat kabinet berganti, buat preset baru dari `presets/_kabinet-baru/`. Format, resep dan template tidak perlu diubah.

## Prinsip

1. **Isi dulu, baru desain. Jangan mengarang.** Angka, tanggal, jam, tempat, batas pendaftaran, link, biaya, nama orang, nomor kontak, nama sekbid dan aturan lomba harus berasal dari bahan user. Yang tidak ada ditulis sebagai penanda, misalnya `[isi: tanggal lomba futsal]`, `[isi: link formulir]`, `[isi: lokasi]`, lalu disebutkan ke user saat menyerahkan. Aturan ini tetap berlaku kalau user bilang "langsung bikin aja" atau "isi bebas". Jangan mengisi contoh yang terlihat nyata (tanggal sungguhan, "Raka 0812...", "s.id/...", "Gratis") karena deck bisa langsung disebar.
2. **Gaya terkunci.** Warna dan huruf hanya dari preset. Tata letak hanya dari tipe di `format/`. Hanya pakai class yang sudah ada di `<style>` template. Jangan menggambar ilustrasi atau ikon sendiri dengan CSS atau SVG, dan jangan memakai foto stok.
3. **Latar dibuat dengan CSS.** Panel warna, garis dan kotak abu ditulis dengan CSS dari template, bukan gambar latar.
4. **Panggung tetap 16:9.** Kanvas 1920×1080 diskalakan utuh ke layar. Isi tidak boleh meluber. Kalau tidak muat, pecah jadi dua slide.
5. **Bahasa Indonesia yang enak dibaca.** Kalimat lengkap dan pendek. "5 September 2026", "September sampai November 2026", tanpa tanda pisah panjang. Hindari istilah Inggris kalau ada padanannya ("pembukaan", bukan "Opening Ceremony"). Gaya santai boleh, tetapi tanpa emoji dan paling banyak satu tanda seru per slide.
6. **Hanya data yang boleh dibagikan.** Lihat bagian Privasi.

## Alur kerja

### Langkah 1: Kenali jenis deck dan preset

- Pilih resep: `recipes/lpj.md`, `recipes/proposal.md`, `recipes/presentasi-program.md`, atau `recipes/pengumuman.md` (pengumuman acara, lomba, class meeting, sosialisasi singkat ke siswa).
- Baca preset kabinet aktif. Kalau user menyebut kabinet lain atau tahun lain, pakai preset yang sesuai.
- Nama sekbid, jabatan dan kabinet hanya dari preset atau bahan user. Jangan membuat nama seksi sendiri (misal "Sie. Olahraga").
- Kalau user mengirim PPTX lama: ambil teks, catatan dan gambarnya dengan `python-pptx`, tunjukkan ringkasan per slide, lalu susun ulang ke tipe slide OSIS. Jangan menyalin tata letak lama.

### Langkah 2: Kumpulkan bahan, tanya sekali saja

Kalau bahan belum lengkap, tanyakan semuanya dalam **satu pesan bernomor**:

1. Jenis deck dan sekbid atau kegiatannya.
2. Periode, tanggal, jam dan tempat.
3. Daftar program, mata acara atau cabang lomba beserta status, waktu, tempat, anggaran (cukup "tanpa dana" atau total rencana), kendala, solusi.
4. Cara daftar: link formulir, batas waktu, ke siapa (jabatan atau tempat).
5. Foto yang mau dipakai, dengan keterangan dan tanggal.
6. Nama, jabatan dan kelas penyusun untuk slide penutup, kalau mau dicantumkan.
7. Akan dipresentasikan langsung atau dikirim untuk dibaca.

Kalau user sudah memberi dokumen lengkap, jangan bertanya lagi. Kalau user tidak mau ditanya, langsung buat deck dengan penanda `[isi: ...]` untuk semua yang kosong. Jangan menebak.

**Kepadatan:** dipresentasikan langsung berarti lebih banyak slide dengan maksimal tiga poin per slide. Dikirim untuk dibaca berarti slide lebih mandiri, boleh tabel dan daftar kunci-nilai.

### Langkah 3: Susun kerangka

Tulis tabel kerangka (No, Tipe slide, Label, Judul, Isi utama) mengikuti resep. Ikuti aturan irama di `format/README.md`. Tunjukkan kerangka ke user bila deck lebih dari 12 slide atau bahannya ambigu. Jumlah slide harus sesuai permintaan user (misal "5 sampai 6 slide" berarti 5 atau 6, tidak ada slide tambahan seperti daftar sumber gambar).

### Langkah 4: Buat HTML

1. Salin `assets/template.html` **utuh**, dari `<!DOCTYPE html>` sampai `</html>`. Ganti blok `1. TOKEN` dengan isi `tokens.css` preset aktif (untuk VND isinya sudah sama).
2. Ganti teks kabinet di sampul dan penutup sesuai `preset.md`.
3. Hapus `<section>` contoh slide yang tidak dipakai, isi slide sesuai kerangka. **Jangan menyentuh blok `<style>` dan `<script>`.** Aturan dasar seperti `.side`, `.slide`, `.hd`, `.ft` dipakai banyak tipe slide sekaligus. Kalau satu terhapus, sampul dan penutup kehilangan panel oranye.
4. Baca file `format/` untuk setiap tipe yang dipakai, terutama bagian Batas.
5. Footer setiap slide isi: `<b>[Jenis deck]</b> · [Sekbid atau kegiatan]` di kiri, `n / total` di kanan. Jenis deck sama di semua slide (misal selalu "Pengumuman", jangan berganti ke "Sosialisasi").
6. Foto di folder `img/` di samping HTML, path relatif, nama `[nomor slide dua digit]-[nama].jpg`. Logo: `img/logo-osis.png`. Foto atau logo yang belum ada dibiarkan sebagai slot kosong `.ph`. Jangan memakai link gambar dari internet.

### Langkah 5: Periksa

Jalankan `qa/checklist.md`. Lihat setiap slide di browser atau sebagai gambar, bukan hanya kodenya. Semua P0 harus lolos.

### Langkah 6: Serahkan

Beri tahu user lokasi file, jumlah slide, dan daftar semua penanda `[isi: ...]` yang tersisa. Cara presentasi: buka di Chrome atau Edge, panah kanan/kiri atau spasi, `F` untuk layar penuh. Ekspor PDF: Ctrl+P, Save as PDF, aktifkan Background graphics (template sudah mengatur satu slide per halaman).

Kalau user minta PPTX, serahkan HTML dulu dan sampaikan bahwa konversi dikerjakan terpisah sesudah HTML disetujui.

## Privasi

Skill dan deck ini dibagikan ke anggota OSIS lain dan sering disebar ke siswa.

- **Jangan cantumkan:** nomor HP, alamat rumah, NIS/NISN, nilai, data kesehatan, masalah pribadi siswa atau guru, saldo atau rincian kas OSIS.
- **Jangan meminta di slide:** NIS, nomor induk, nomor HP pribadi, atau data pribadi lain sebagai syarat daftar. Cukup nama, kelas, dan cabang yang diikuti.
- **Kontak** ditulis sebagai jabatan atau tempat ("Koordinator acara", "Ruang OSIS"), atau akun resmi OSIS bila user memberikannya.
- **Boleh bila user memberikannya:** nama, jabatan dan kelas pengurus, nama program, tanggal, tempat, status, "tanpa dana" atau total rencana anggaran kegiatan yang diajukan.
- Nama di penutup hanya dari bahan user. Kalau tidak ada, pakai `[Nama]`, `[Jabatan]`, `[Kelas]`.
- Foto: foto kegiatan dari user, bukan foto stok dan bukan foto close-up wajah satu orang yang tidak terkait kegiatan.

## Kredit

Alur kerja diadaptasi dari frontend-slides (Zara Zhang, MIT). Lihat `NOTICE.md`.
