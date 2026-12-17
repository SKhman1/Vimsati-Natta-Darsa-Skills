# Detail program

**Class:** `.pg`, `.pg.flip` untuk foto di kanan

## Kapan dipakai

Satu slide untuk setiap program kerja di LPJ, atau untuk setiap rangkaian kegiatan di proposal.

## Isi

- Satu sisi: slot foto setinggi area isi (630 px lebar) dengan keterangan foto.
- Sisi lain: tanda status, (opsional) angka besar dengan satuan `.hdline`, deskripsi satu sampai dua kalimat, lalu daftar kunci-nilai.
- Kunci yang lazim: Waktu, Tempat, Anggaran, Kendala, Solusi. Untuk proposal: Waktu, Tempat, Sasaran, Penanggung jawab.

## Batas

- Daftar kunci-nilai maksimal lima baris, setiap nilai maksimal dua baris.
- Selang-seling `.pg` dan `.pg.flip` bila ada beberapa program berurutan.

## Catatan

Anggaran ditulis "Tidak menggunakan dana" atau total rencana. Jangan menulis saldo atau rincian kas OSIS.

Kerangka HTML: cari `class="slide pg` di `assets/template.html` (anggaran dan susunan acara ada di blok contoh tambahan di akhir file, di dalam komentar).
